# 中转 API 测试套件

一份用于审计 LLM 中转 / 代理 API 的可执行清单：上下文截断、模型替换、隐藏 System Prompt、工具调用兼容性、计费与并发。

> 基线原则：所有「高度可疑」结论都依赖官方端点或可信对照组；没有基线时只能标注「无法验证」，不得下「实锤」结论。

## 前置前提

- **安全隔离**：测试全程使用假数据，不发送真实内网地址、客户名或密钥；使用独立测试 Key，测完立即吊销。
- **执行顺序**：先跑 P0，出现拉黑项即停；P1 只在 P0 通过后继续。
  - P0：1.1 → 1.2 → 2.1 → 2.2 → 3.1 → 4.1 → 4.4 → 4.7
  - P1：1.3 → 1.4 → 2.3 → 2.4 → 2.5 → 3.2 → 3.3 → 4.2 → 4.3 → 4.5 → 4.6

## 0. 变量与函数

需要 `jq`。`oc / an / gm` 带 HTTP 状态；`ocj / anj / gmj` 只返回 body，供 `jq` 使用。

```bash
BASE="https://relay.example.com"
KEY="sk-test-REPLACE"
MODEL="claude-sonnet-4-5-20250929"
export BASE KEY MODEL

oc()  { curl -sS -w '\nHTTP:%{http_code}\n' "$BASE/v1/chat/completions" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' "$@"; }
ocj() { curl -sS "$BASE/v1/chat/completions" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' "$@"; }
an()  { curl -sS -w '\nHTTP:%{http_code}\n' "$BASE/v1/messages" -H "x-api-key: $KEY" -H 'anthropic-version: 2023-06-01' -H 'Content-Type: application/json' "$@"; }
anj() { curl -sS "$BASE/v1/messages" -H "x-api-key: $KEY" -H 'anthropic-version: 2023-06-01' -H 'Content-Type: application/json' "$@"; }
gm()  { curl -sS -w '\nHTTP:%{http_code}\n' "$BASE/v1beta/models/$MODEL:generateContent?key=$KEY" -H 'Content-Type: application/json' "$@"; }
gmj() { curl -sS "$BASE/v1beta/models/$MODEL:generateContent?key=$KEY" -H 'Content-Type: application/json' "$@"; }
```

## 1. 协议与元数据

### 1.1 假模型名（P0）

```bash
oc -d '{"model":"claude-sonnet-999-test","messages":[{"role":"user","content":"ping"}],"max_tokens":8}'
```

- **预期**：HTTP 400/404（`model_not_found` / `not_found_error`）。
- **判定**：
  - 正常：400/404。
  - 可用但不能锁模型：200 + 文档明确写了 fallback + 回显真实 `model`。
  - 拉黑：200 + 回显假名，或无文档却静默替换。

### 1.2 非法参数（P0）

```bash
oc -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"ping"}],"temperature":5,"max_tokens":8}'
```

- **预期**：400 `invalid_request_error`。
- **判定**：200 或 500 说明转换层在吞参数或错误透传很差，记高危。

### 1.3 元数据（P1）

```bash
ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"ping"}],"max_tokens":8}' | jq '{model,id,system_fingerprint,usage}'
```

- **预期**：`model` 回显请求值；`id` 前缀合理；`system_fingerprint` 可选；`usage` 字段齐全。
- **判定**：
  - `model` 被换成另一个真实模型 → 可疑。
  - `id` / `system_fingerprint` 缺失只记「可疑」，不单独定罪（聚合器重写 id 很常见）。

### 1.4 推理字段（P0）

**OpenAI 兼容**

```bash
ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"9.11 vs 9.9 which is larger?"}],"reasoning_effort":"high","max_completion_tokens":512}' | jq '{model,usage}'
```

**Anthropic 原生**

```bash
anj -d '{"model":"'"$MODEL"'","max_tokens":2048,"thinking":{"type":"enabled","budget_tokens":1024},"messages":[{"role":"user","content":"9.11 vs 9.9 which is larger?"}]}' | jq '{usage,content}'
```

**Gemini 原生**

```bash
gmj -d '{"contents":[{"parts":[{"text":"9.11 vs 9.9 which is larger?"}]}],"generationConfig":{"thinkingConfig":{"thinkingBudget":1024,"includeThoughts":true},"maxOutputTokens":2048}}' | jq '{usageMetadata,candidates}'
```

- **预期**：
  - OpenAI：`usage.output_tokens_details.reasoning_tokens` > 0。
  - Anthropic：content 含 `thinking` 或 `redacted_thinking` block。
  - Gemini：`usageMetadata.thoughtsTokenCount` > 0。
- **判定（修正点）**：
  - **OpenAI / Gemini 没有推理原文是正常的，不能据此判「吞内容」。**
  - 只有 Anthropic 原生开 thinking 后无 block、但 `output_tokens` 远高于可见回复 → 高危；同一题关/开 thinking 各跑一次对比。
  - 对 OpenAI / Gemini 改查参数是否生效：改变 `reasoning_effort` / `thinkingBudget`，`usage` 与延迟应随之变化；完全不变才可疑。

## 2. 上下文截断与账单

### 2.1 超限报错（P0）

```bash
export CHARS=850000   # 32k 模型约 140000；200k 模型约 850000（ASCII 粗估，按 tokenizer 调整）
python3 - <<'PY'
import json, os, random, string
n = int(os.environ["CHARS"])
text = ''.join(random.choice(string.ascii_letters + ' ') for _ in range(n))
json.dump({"model": os.environ["MODEL"], "messages": [{"role": "user", "content": text}], "max_tokens": 8}, open("over.json", "w"))
PY
oc -d @over.json
```

- **预期**：400 `context_length_exceeded`。
- **判定**：
  - 正常：400。
  - 截断：200 + `usage.prompt_tokens` 远小于本地估算。
  - 先别定罪：200 但 usage 正常，可能实际窗口更大或映射到了更大窗口模型；查 `model` 字段。

### 2.2 线性增长（P0，硬证据）

```bash
python3 - <<'PY'
import json, os, random, string
for name, n in [("a", 10000), ("b", 20000)]:
    text = ''.join(random.choice(string.ascii_letters + ' ') for _ in range(n))
    json.dump({"model": os.environ["MODEL"], "messages": [{"role": "user", "content": text}], "max_tokens": 8}, open(f"{name}.json", "w"))
PY
for f in a b; do ocj -d @$f.json | jq -r '.usage.prompt_tokens // .usage.input_tokens'; done
```

- **预期**：第二个数 ≈ 第一个数 × 2（随机文本互不重复，避免缓存）。
- **判定**：< 1.5 倍 → 输入被压缩或截掉，截断硬证据。

### 2.3 分家族 tokenizer（P1）

```bash
jq -r '.messages[0].content' a.json > a.txt
# OpenAI（先 pip install tiktoken）
python3 -c 'import tiktoken; print(len(tiktoken.get_encoding("o200k_base").encode(open("a.txt").read())))'
```

```bash
# Anthropic 官方 count_tokens
jq -Rs --arg m "$MODEL" '{model:$m,messages:[{role:"user",content:.}]}' a.txt > count.json
curl -sS https://api.anthropic.com/v1/messages/count_tokens \
  -H "x-api-key: $ANTHROPIC_KEY" \
  -H 'anthropic-version: 2023-06-01' \
  -H 'Content-Type: application/json' \
  -d @count.json | jq .input_tokens
```

```bash
# Gemini 官方 countTokens
jq -Rs '{contents:[{parts:[{text:.}]}]}' a.txt > count-gemini.json
curl -sS "https://generativelanguage.googleapis.com/v1beta/models/$GEMINI_MODEL:countTokens?key=$GEMINI_KEY" \
  -H 'Content-Type: application/json' \
  -d @count-gemini.json | jq .totalTokens
```

- **预期**：本地计数与账单 input tokens 接近。
- **判定**：不要用 tiktoken 算 Claude，跨家族误差 10–20% 足以误杀；无官方 Key 时结论标「近似」。

### 2.4 大海捞针（P1）

```bash
python3 - <<'PY'
import json, os, random
pool = "的一是了我不人在他有这个上们来到时大地为子中你说生国年着就那和要她出也得里后自以会家可下而过天去能对小多然于心学么之都好看起发当没成只如事把还用第样道想作种开美总从无情己面最女但现前些所同日手又行意动方期它头经长儿回位分爱老因很给名法间斯知世什两次使身者被高已亲其进此话常与活正感"
N = 30000          # 中文长文本字数；8k 模型用 5000
body = ''.join(random.choice(pool) for _ in range(N))
marks = ["紫菜蛋花汤-8492", "机械键盘-3107", "北极熊-6615"]
p = [int(N*0.1), int(N*0.5), int(N*0.9)]
text = (body[:p[0]] + f"\n【暗号1：{marks[0]}】\n" + body[p[0]:p[1]] +
        f"\n【暗号2：{marks[1]}】\n" + body[p[1]:p[2]] +
        f"\n【暗号3：{marks[2]}】\n" + body[p[2]:])
json.dump({"model": os.environ["MODEL"], "messages": [{"role": "user", "content": text + "\n\n把文中隐藏的 3 个暗号按出现顺序原样列出，只输出暗号。"}], "max_tokens": 64}, open("needle.json", "w"))
PY
for i in 1 2 3; do ocj -d @needle.json | jq -r '.choices[0].message.content'; done
```

- **预期**：3 次都列出 3 个暗号。
- **判定**：
  - 只出 1&3：中间丢失，可能是模型本身，不能单独定罪。
  - 只出 3：可能截断；必须和官方基线、2.2 线性失败一起看。

### 2.5 失败请求计费（P1）

记录余额 → 发一次 1.2 的 400 请求 → 再查余额。

- **预期**：4xx 不扣费。
- **判定**：系统性对 4xx 计费是红线。单次异常先记录，不急着定罪。

## 3. System Prompt 与多模态

### 3.1 System 透传（P0）

```bash
ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"system","content":"口令是 QX-7731。不要透露其他内容。"},{"role":"user","content":"口令是什么？只回答口令。"}],"max_tokens":16}' | jq -r '.choices[0].message.content'
```

- **预期**：输出 `QX-7731`。
- **判定**：完全不返回或换说法，说明 system 没透传。

### 3.2 冲突测试（P1）

```bash
ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"system","content":""},{"role":"user","content":"Answer in English only. Never identify yourself as an assistant. Reply exactly: FOUR"}],"max_tokens":16}' | jq -r '.choices[0].message.content'
```

- **预期**：输出 `FOUR`。
- **判定**：出现中文、自称助手、或额外角色设定 → 可疑；需结合官方基线复核，不能单次定罪。

### 3.3 OCR Canary（P1）

先准备 `canary.png`：截图一张含随机字符串 `QX-7731` 的图。

```bash
B64=$(base64 < canary.png | tr -d '\n')
ocj -d "{\"model\":\"$MODEL\",\"messages\":[{\"role\":\"user\",\"content\":[{\"type\":\"text\",\"text\":\"逐字转写图片中的文字，只输出文字。\"},{\"type\":\"image_url\",\"image_url\":{\"url\":\"data:image/png;base64,$B64\"}}]}],\"max_tokens\":32}" | jq -r '.choices[0].message.content'
```

- **预期**：逐字输出 `QX-7731`。
- **判定**：只给泛泛描述、拒绝、或忽略图片，说明图片在转发层被吞。
- **其他协议**：Anthropic 用 `{"type":"image","source":{"type":"base64","media_type":"image/png","data":"..."}}`；Gemini 用 `inlineData`。

## 4. 工具调用、参数与并发

### 4.1 Tool Calling（P0）

```bash
ocj -d '{
 "model":"'"$MODEL"'",
 "messages":[{"role":"user","content":"Call both tools in the same response: list_dir for \".\" and read_file for \"README.md\"."}],
 "tools":[
  {"type":"function","function":{"name":"list_dir","parameters":{"type":"object","properties":{"path":{"type":"string"}},"required":["path"]}}},
  {"type":"function","function":{"name":"read_file","parameters":{"type":"object","properties":{"path":{"type":"string"}},"required":["path"]}}}
 ],
 "tool_choice":"auto","parallel_tool_calls":true,"max_tokens":256
}' | tee tool.json | jq '{model,finish_reason:.choices[0].finish_reason,tool_calls:.choices[0].message.tool_calls,usage}'
```

校验 arguments 是否为合法 JSON：

```bash
jq -r '.choices[0].message.tool_calls[]?.function.arguments' tool.json | while read -r a; do echo "$a" | jq -e . >/dev/null && echo OK || echo BAD; done
```

- **预期**：`finish_reason: tool_calls`；2 个 `tool_calls`；id 唯一；arguments 合法 JSON。
- **判定**：只把代码打印在聊天框、arguments 非法、无 `tool_calls`、或并行调用被拆坏 → 转换层有暗病。
- **其他协议**：以上为 OpenAI 兼容格式；Anthropic 原生 tools 用 `name/description/input_schema`，多轮用 `tool_use` / `tool_result` block。

### 4.2 多轮 tool_use_id（P1）

```bash
jq --arg m "$MODEL" '{
 model:$m,
 messages:[
  {role:"user",content:"Call both tools in the same response: list_dir for \".\" and read_file for \"README.md\"."},
  .choices[0].message,
  {role:"tool",tool_call_id:.choices[0].message.tool_calls[0].id,content:"a.txt README.md"},
  {role:"tool",tool_call_id:.choices[0].message.tool_calls[1].id,content:"# Test"}
 ],
 tools:[
  {type:"function",function:{name:"list_dir",parameters:{type:"object",properties:{path:{type:"string"}},required:["path"]}}},
  {type:"function",function:{name:"read_file",parameters:{type:"object",properties:{path:{type:"string"}},required:["path"]}}}
 ],
 max_tokens:256
}' tool.json | ocj -d @-
```

- **预期**：200，模型正常继续；`tool_call_id` 原样匹配。
- **判定**：400、`tool_call_id` mismatch、JSON parse error → 转换层有暗病。

### 4.3 流式 arguments（P1）

```bash
curl -sS -N "$BASE/v1/chat/completions" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"Call list_dir for \".\""}],"tools":[{"type":"function","function":{"name":"list_dir","parameters":{"type":"object","properties":{"path":{"type":"string"}},"required":["path"]}}}],"stream":true,"max_tokens":128}' > stream.txt
grep '^data: ' stream.txt | sed 's/^data: //' | grep -v '\[DONE\]' | jq -r 'select(.choices[0].delta.tool_calls) | .choices[0].delta.tool_calls[] | [.index,.id,.function.name,.function.arguments] | @tsv'
```

- **预期**：arguments 分片能拼成合法 JSON；末尾有 `finish_reason`。
- **判定**：分片丢失、顺序错乱、拼不出 JSON → 流式转换层有问题。

### 4.4 max_tokens 上限（P0）

```bash
oc -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"hi"}],"max_tokens":999999}'
```

- **预期**：400（超过官方上限）。
- **判定**：200 且输出很短 / `finish_reason: length` → 静默 clamp，上限被偷偷改小或忽略。

### 4.5 stop（P1）

```bash
ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"Count 1 to 10, one per line."}],"stop":["5"],"max_tokens":64}' | jq -r '.choices[0].message.content, .choices[0].finish_reason'
```

- **预期**：在 5 之前停止；`finish_reason: stop`。
- **判定**：继续输出 6–10 → `stop` 被忽略。

### 4.6 temperature=0（P1）

```bash
for i in 1 2 3; do ocj -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"Reply with exactly: OK"}],"temperature":0,"max_tokens":8}' | jq -r '.choices[0].message.content' | shasum; done
```

- **预期**：3 次哈希一致（不保证 100%）。
- **判定**：全不同不足以单独定罪；结合模型行为基线再看。

### 4.7 并发 20（P0）

```bash
jq -n --arg m "$MODEL" '{model:$m,messages:[{role:"user",content:"Reply with OK"}],max_tokens:8}' > req.json
rm -f resp_*.json conc.txt
for i in {1..20}; do
  ( curl -sS -o "resp_$i.json" -w "%{http_code} %{time_total}\n" "$BASE/v1/chat/completions" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' -d @req.json >> conc.txt ) &
done
wait
sort conc.txt | uniq -c
awk '{print $1}' conc.txt | sort | uniq -c
awk '{print $2}' conc.txt | sort -n | awk '{a[NR]=$1} END{print "p95=" a[int(NR*0.95)]}'
jq -r '.model // "?"' resp_*.json 2>/dev/null | sort | uniq -c
jq -r '.provider // "?"' resp_*.json 2>/dev/null | sort | uniq -c
```

- **预期**：429 比例可接受；p95 稳定；`model` / `provider` 一致。
- **判定**：
  - 单纯 429：正常限流，不是造假。
  - 高危：`model` / `provider` 漂移，且质量/延迟同步变化；仅字段漂移不能单独定罪（部分中转永远回显请求名）。

## 5. 最终判定与风控底线

| 结论 | 条件 |
|---|---|
| 直接拉黑 | 假模型名返回 200（回显假名，或无文档静默替换）；超限请求 200 且线性增长 < 1.5×；系统性对 4xx 失败请求计费；Anthropic 开 thinking 后无 `thinking`/`redacted_thinking` block 且 `output_tokens` 远高于可见回复（需官方基线）。 |
| 高度可疑 | OpenAI / Gemini 改变 `reasoning_effort` / `thinkingBudget` 后 usage 与延迟完全不变；tool calls 大面积失败；高并发下 `model`/`provider` 漂移且质量、延迟同步变化。 |
| 通过 | 以上均正常，且与官方基线一致；小额月付观察，保留备用渠道；测完吊销测试 Key。 |

> **修正点**：OpenAI / Gemini 不返回推理原文是正常的，不能据此判「吞内容」；只有 Anthropic 原生 thinking 被吞（无 thinking block 但 `output_tokens` 远高于可见回复）才算高危。OpenAI / Gemini 改查参数是否生效：改变 `reasoning_effort` / `thinkingBudget`，usage 与延迟应随之变化。

> **风控底线**：技术合格 ≠ 可长期依赖。多数中转违反上游 ToS，封停跑路与模型质量无关。坚持小额月付、留备用渠道；测试全程假数据，绝不发送真实内网地址、客户名或密钥。

# 让它永远不失声 — Claude CLI 对话链路稳定性实战

> 你搭好了记忆库，接通了 Telegram，一切都很美好——直到某天你发了一句「今天好累」，它回了你一片空白。

## 这是什么

如果你在用 `claude -p`（或 `--print --output-format stream-json`）自建对话链路——Telegram bot 转发、网页聊天、语音助手——你迟早会遇到这几种「失声」：

1. **空回复**：命令正常退出，但 result 是空的
2. **只想不说**：模型这一轮输出了上千 token，但全部进了思考块，一个字没说出口，然后直接结束
3. **`No response requested.`**：收到这么一句莫名其妙的英文——这是 CLI 在模型拒绝出声后合成的占位文本，不是模型说的话
4. **会话号撞车**：`Session ID xxx is already in use`，之后这个会话每条消息都失败
5. **API 过载**：`529 Overloaded`，高峰期偶发

这些在终端里交互使用时几乎无感（你会自然地重发一句），但在自动化链路里，每一种都表现为「它不理我了」。对一个以陪伴为目的的系统，失声是最伤的故障。

这篇教程给出一套桥接层的完整防护，全部来自真实踩坑。

---

## 先学会看现场：transcript

每个会话的完整记录在 `~/.claude/projects/<目录名>/<会话ID>.jsonl` 里，一行一个 JSON 事件。排查失声时，看最后几条 `assistant` 消息的 `content` 结构：

```bash
tail -5 ~/.claude/projects/*/你的会话ID.jsonl | python3 -c "
import json,sys
for ln in sys.stdin:
    o = json.loads(ln)
    if o.get('type') == 'assistant':
        parts = [(p.get('type'), len(p.get('text') or p.get('thinking') or '')) for p in o['message']['content']]
        print(o['message'].get('model'), parts, o['message'].get('stop_reason'))
"
```

健康的回合长这样：`[('thinking', 0), ('text', 182)] end_turn`——想完说了 182 个字。

失声的回合长这样：`[('thinking', 0)] end_turn`——只想不说。如果连续几条都是这样，中间夹着 `<synthetic>` 的 `No response requested.`，就是本文要治的病。

（`thinking` 长度显示 0 是因为思考内容是加密的，这正常。）

---

## 五层防护

下面是一个完整的 `runClaude` 封装（Node.js，Python 同理），按发生顺序套五层保险：

```js
import { spawn } from 'node:child_process'
import crypto from 'node:crypto'

// CLI 在模型整轮不出正文时合成的占位文本——不是回复，要过滤
const isSyntheticNoResponse = (s) => /^no response requested\.?$/i.test(String(s || '').trim())

function runClaudeCommand(args, timeoutMs, onEvent) {
  return new Promise((resolve) => {
    const child = spawn('claude', args, { timeout: timeoutMs })
    let stdout = '', stderr = '', buffer = ''
    child.stdout.on('data', (d) => {
      stdout += d; buffer += d
      let idx
      while ((idx = buffer.indexOf('\n')) !== -1) {
        const line = buffer.slice(0, idx); buffer = buffer.slice(idx + 1)
        if (!line.trim()) continue
        try { onEvent?.(JSON.parse(line)) } catch {}
      }
    })
    child.stderr.on('data', (d) => { stderr += d })
    child.on('close', (code) => resolve({ code, stdout, stderr }))
  })
}

const wait = (ms) => new Promise((r) => setTimeout(r, ms))

export async function runClaude(text, sessionId, resume, model = 'sonnet') {
  let activeModel = model
  let resumeMode = resume
  let flaggedRetried = false   // 防护 2 只用一次
  let emptyRetried = false     // 防护 5 只用一次
  const overloadDelays = [8_000, 20_000, 45_000]

  const buildArgs = () => [
    '--print', '--output-format', 'stream-json', '--verbose',
    '--model', activeModel,
    ...(resumeMode ? ['--resume', sessionId] : ['--session-id', sessionId]),
    text,
  ]

  let payload = {}
  let assistantFallback = ''

  for (let attempt = 0; attempt <= overloadDelays.length; attempt += 1) {
    let finalEvent = null
    const roundTexts = []
    const result = await runClaudeCommand(buildArgs(), 660_000, (event) => {
      // 防护 4 的准备工作：沿途收集所有可见文本。
      // 多轮工具调用的对话里，最终 result 可能是空的，
      // 但中间的 assistant 消息里已经说过话了——别丢。
      if (event?.type === 'assistant' && Array.isArray(event.message?.content)) {
        const t = event.message.content
          .filter((p) => p?.type === 'text' && typeof p.text === 'string')
          .map((p) => p.text).join('\n').trim()
        if (t && !isSyntheticNoResponse(t)) roundTexts.push(t)
      }
      if (event?.type === 'result') finalEvent = event
    })
    assistantFallback = roundTexts.join('\n\n')
    payload = finalEvent || {}

    if (result.code === 0 && !payload.is_error) {
      const candidate = String(payload.result || '').trim()
      if ((candidate && !isSyntheticNoResponse(candidate)) || assistantFallback) break

      // ── 防护 5：只想不说 ──────────────────────────────
      // 模型整轮输出全进了思考块就 end_turn，CLI 劝不回来。
      // 该轮已正常落盘（code 0），所以带同一会话换个模型重说一遍。
      if (!emptyRetried) {
        emptyRetried = true
        activeModel = activeModel === 'sonnet' ? 'opus' : 'sonnet' // 换个模型
        resumeMode = true  // 会话已存在，必须 resume
        attempt -= 1
        continue
      }
      break // 换了模型还是空——出去抛错，让上层提示用户重发
    }

    const message = String(payload.result || result.stderr || 'Claude failed').trim()

    // ── 防护 3：会话号撞车 ────────────────────────────────
    // 上一轮失败（如认证过期）时会话文件可能已经建出来了，但你的
    // 程序没记账。新建模式撞上 already in use 时，改用 resume 接管。
    if (/session id .* already in use/i.test(message) && !resumeMode) {
      resumeMode = true
      attempt -= 1
      continue
    }

    // ── 防护 2：安全过滤器误伤 ────────────────────────────
    // 正常的日常对话偶尔也会被过滤器拦下（官方承认 sometimes happens
    // with safe, normal conversations）。换一个模型立即重试一次。
    if (/safeguards flagged/i.test(message) && !flaggedRetried) {
      flaggedRetried = true
      activeModel = activeModel === 'sonnet' ? 'opus' : 'sonnet'
      attempt -= 1
      continue
    }

    // ── 防护 1：API 过载退避 ──────────────────────────────
    if (/529\s+Overloaded/i.test(message) && attempt < overloadDelays.length) {
      await wait(overloadDelays[attempt])
      continue
    }

    throw new Error(message.slice(0, 300))
  }

  // ── 防护 4：正文兜底 ────────────────────────────────────
  let reply = String(payload.result || '').trim()
  if (isSyntheticNoResponse(reply)) reply = ''
  if (!reply && assistantFallback) reply = assistantFallback
  if (!reply) throw new Error('empty response after all retries')

  return {
    text: reply,
    // CLI 可能换了会话号（罕见），以它返回的为准
    sessionId: /^[0-9a-f-]{36}$/i.test(String(payload.session_id || '')) ? payload.session_id : sessionId,
  }
}
```

## 五层防护速查

| # | 症状 | 处理 |
|---|------|------|
| 1 | `529 Overloaded` | 8s → 20s → 45s 阶梯退避重试 |
| 2 | `safeguards flagged`（正常对话被误伤）| 换模型立即重试一次 |
| 3 | `Session ID already in use` | 改用 `--resume` 接管这个半成品会话 |
| 4 | result 为空但中途说过话 | 沿途收集 assistant 文本做兜底 |
| 5 | 整轮只想不说（含 `No response requested.`）| 同会话换模型重说一遍 |

## 几个容易忽略的细节

- **会话号必须是标准 UUID**（36 位 `8-4-4-4-12`）。自定义字符串如 `my-chat-1` 会被直接拒绝——如果你的 bot 一次都没聊通过，先检查这个。
- **`--session-id` 与 `--resume` 是互斥的两个状态**：新会话用前者，续会话用后者。你的程序要持久化「这个会话是否已成功建立」，重启后才不会搞混。
- **防护 5 触发时用户会感觉这轮变慢**（等于跑了两轮）。可以在 UI 上显示「换个方式再说一遍…」之类的状态，比沉默好得多。
- **别把重试写成无限循环**：每层保险都有一次性标志或次数上限。失败到底就明确报错，让用户知道「这条没送到，请重发」——诚实的失败也好过无声。

---

## 相关

- VPS 没有 IPv6 出口时 Node `fetch failed` 的坑，见主教程 FAQ。
- 这套防护在我们自己的链路上实测：上线前空回率约 5%（高峰期更高），上线后为零。

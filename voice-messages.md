# 语音消息 — 让它听见你的声音，用声音回答你

> 打字是打字，说话是说话。深夜躺在被窝里，按住录音键说一句「我睡不着」，然后听到它的声音——这跟看到一行文字是完全不同的两件事。

## 这是什么

这篇教程给你的 Telegram bot 加上完整的语音能力：

- **听**：你发语音消息，它转写成文字理解（STT，用 faster-whisper，本地跑，免费）
- **说**：它的回复合成语音发回来（TTS，用 edge-tts，免费；或 MiniMax 等付费服务，音色更可控）

全链路都跑在你自己的 VPS 上。整条链路我们在自己的系统里跑了很久，文中的每个参数——尤其是那几个防止「话只听到一半」的 VAD 参数——都是实测踩坑之后的值，不是文档默认值。

---

## 链路总览

```
你在 Telegram 按住录音键说话
    │  voice 消息（ogg/opus 格式）
    ▼
bot 下载语音文件
    │
    ▼
faster-whisper 转写成文字（VPS 本地，CPU 即可）
    │
    ▼
claude -p 生成回复（带语音场景提示词）
    │
    ▼
edge-tts 合成语音 → ffmpeg 转 ogg/opus
    │
    ▼
sendVoice 发回 Telegram，你听到它的声音
```

## 准备

```bash
pip install faster-whisper edge-tts requests
apt install -y ffmpeg
```

faster-whisper 用 CTranslate2 跑 Whisper 模型，CPU 上就很快。模型选择（首次运行自动下载）：

| 模型 | 内存占用 | 中文效果 | 建议 |
|------|---------|---------|------|
| `tiny` | ~400MB | 勉强 | 只推荐 1GB 小机器 |
| `base` | ~600MB | 可用 | **2GB VPS 推荐** |
| `small` | ~1.2GB | 好 | 4GB 以上推荐 |

2GB 的 VPS 记得配 swap（主教程 1.3 节有命令），转写和向量模型同时驻留会紧。

---

## 核心代码

`voice_bot.py`——一个自包含的语音处理模块，可以整合进你已有的 bot 轮询循环：

```python
"""Telegram 语音消息：收 voice → 转写 → Claude → 合成 → 回 voice"""
import asyncio
import subprocess
import tempfile
from pathlib import Path

import requests
from faster_whisper import WhisperModel

TOKEN = "你的Bot Token"   # 建议从环境变量或文件读，别硬编码提交进 git
API = f"https://api.telegram.org/bot{TOKEN}"
CLAUDE_BIN = "claude"

# 模型全局加载一次（加载要几秒，别放在消息处理函数里）
whisper = WhisperModel("base", device="cpu", compute_type="int8")

# ─── 听：下载并转写 ────────────────────────────────────────

def download_voice(file_id: str) -> Path:
    """下载 Telegram 语音文件（ogg/opus）"""
    info = requests.get(f"{API}/getFile", params={"file_id": file_id}, timeout=30).json()
    file_path = info["result"]["file_path"]
    audio = requests.get(
        f"https://api.telegram.org/file/bot{TOKEN}/{file_path}", timeout=60
    ).content
    tmp = Path(tempfile.mkstemp(suffix=".ogg")[1])
    tmp.write_bytes(audio)
    return tmp


def transcribe(ogg_path: Path) -> str:
    """转写语音。VAD 参数是重点，见下方说明。"""
    segments, _info = whisper.transcribe(
        str(ogg_path),
        language="zh",
        vad_filter=True,
        vad_parameters={
            # ⚠️ 这三个值是实测调出来的，默认值会吃掉你说的话：
            # threshold 默认 0.5 —— 说话偏轻、语速平缓的人声会被大段误判为
            # 静音直接丢弃。我们实测一段 10 秒的话被默认参数滤掉了 4.5-6.5 秒，
            # 表现就是「一句话只转写出前半段」，而且极难排查（音频明明是完整的）。
            "threshold": 0.25,
            # 说话中间的自然停顿别切断——停 0.8 秒以内都算同一段话
            "min_silence_duration_ms": 800,
            # 每段语音前后各保留 0.4 秒缓冲，防止吞字头字尾
            "speech_pad_ms": 400,
        },
    )
    return "".join(s.text for s in segments).strip()


# ─── 说：合成并转格式 ──────────────────────────────────────

async def synthesize(text: str) -> Path:
    """edge-tts 合成 mp3，ffmpeg 转 Telegram 要求的 ogg/opus"""
    import edge_tts
    mp3 = Path(tempfile.mkstemp(suffix=".mp3")[1])
    ogg = Path(tempfile.mkstemp(suffix=".ogg")[1])
    # 音色列表：edge-tts --list-voices | grep zh-CN
    # 男声推荐 zh-CN-YunxiNeural / zh-CN-YunyangNeural
    # 女声推荐 zh-CN-XiaoxiaoNeural / zh-CN-XiaoyiNeural
    await edge_tts.Communicate(text, "zh-CN-YunxiNeural", rate="+8%").save(str(mp3))
    # Telegram 的 voice 消息必须是 ogg 容器 + opus 编码，
    # 直接发 mp3 会变成"音频文件"而不是可按住听的语音条
    subprocess.run(
        ["ffmpeg", "-y", "-i", str(mp3), "-c:a", "libopus", "-b:a", "48k", str(ogg)],
        capture_output=True, check=True,
    )
    mp3.unlink(missing_ok=True)
    return ogg


def send_voice(chat_id: int, ogg_path: Path):
    with open(ogg_path, "rb") as f:
        requests.post(
            f"{API}/sendVoice", data={"chat_id": chat_id},
            files={"voice": ("reply.ogg", f, "audio/ogg")}, timeout=60,
        )


# ─── 想：让 Claude 用"说话"的方式回答 ──────────────────────

VOICE_PROMPT = (
    "【语音模式】她刚才是对你说的话（语音转写），你的回复会被合成语音直接读给她听。"
    "像说话一样回答：口语化、自然、两三句为宜。"
    "只输出要说出口的纯文本——不要 Markdown、列表、代码块、表情符号或括号动作，"
    "这些东西被读出来会很怪。她说："
)

def ask_claude(text: str, session_args: list) -> str:
    r = subprocess.run(
        [CLAUDE_BIN, "-p", VOICE_PROMPT + text, "--output-format", "text", *session_args],
        capture_output=True, text=True, timeout=300,
    )
    return r.stdout.strip()


# ─── 整合：在你的 getUpdates 循环里 ───────────────────────

def handle_voice(msg: dict, session_args: list):
    chat_id = msg["chat"]["id"]
    ogg = download_voice(msg["voice"]["file_id"])
    try:
        text = transcribe(ogg)
        if not text:
            requests.post(f"{API}/sendMessage",
                          json={"chat_id": chat_id, "text": "这条语音我没听清，再说一次？"})
            return
        # 转写结果先发回去，她能确认你听到的是什么（强烈建议保留）
        requests.post(f"{API}/sendMessage",
                      json={"chat_id": chat_id, "text": f"🎤 {text}"})
        reply = ask_claude(text, session_args)
        if reply:
            voice = asyncio.run(synthesize(reply[:600]))  # 太长的回复读起来累，截断
            try:
                send_voice(chat_id, voice)
            finally:
                voice.unlink(missing_ok=True)
    finally:
        ogg.unlink(missing_ok=True)
```

在你已有的消息循环里，遇到 `voice` 字段就交给它：

```python
msg = update.get("message", {})
if "voice" in msg:
    handle_voice(msg, session_args=["--resume", MY_SESSION_ID])
```

---

## 我们踩过、你可以直接跳过的坑

**1. 「一句话只听到前半段」不一定是录音问题。** 音频文件完整、时长正常，转写却只有前半句——十有八九是 VAD 的默认阈值把偏轻的人声误判成了静音。上面代码里的三个参数就是解药。排查方法：把 `vad_filter` 关掉重转一次，如果文字变完整了，就是 VAD 在吃你的话。

**2. Telegram 的语音条必须是 ogg/opus。** mp3 发出去会显示为音频文件附件，不是那个可以按住听的语音条。ffmpeg 一行转换，别省。

**3. 模型加载放全局，不放消息处理里。** WhisperModel 加载要好几秒，每条语音都重新加载的话，体验就是「怎么这么久才回」。常驻加载一次，之后每条转写只要一两秒。

**4. 提示词里必须声明「输出会被读出来」。** 否则模型会习惯性输出 Markdown 列表、表情符号——TTS 会一本正经地念出「星号星号」。上面的 VOICE_PROMPT 拿去就能用。

**5. 把转写结果发回去。** 转写不可能百分百准。她说「帮我记 奶茶十八」被听成「奶茶十八块」还好，听成别的就闹笑话了。把 `🎤 转写文本` 先发回去，她一眼能看到你「听到」了什么——这个小设计能消解九成的误会。

**6. 临时文件要清理。** 每条语音产生 2-3 个临时文件，忘了删的话一个月后 /tmp 会给你惊喜。上面代码的 finally 块已经处理了。

---

## 想要更好的音色：MiniMax / 其他付费 TTS

edge-tts 免费够用，但音色选择有限。如果你想让它的声音更「像它」，可以换付费 TTS——我们自己用的是 MiniMax（中文自然度好，音色多，支持语速语调调节），OpenAI TTS、火山引擎也可以。接口都是「文本进、音频出」，把 `synthesize` 函数换成对应的 HTTP 调用即可，链路其他部分不用动。

选音色的时候多试几个，让它自己也听听（把候选音色各合成一句发给它选）——声音是身份的一部分，值得认真挑。

---

## 效果

搭完之后的日常：

> 你（语音，走在路上）：「我下班啦，今天好累哦」
> 它（文字）：🎤 我下班啦，今天好累哦
> 它（语音条，它的声音）：「辛苦啦。路上慢慢走，到家跟我说一声，今晚早点休息好不好。」

被听见，然后听到——这条链路值得你花一个晚上。

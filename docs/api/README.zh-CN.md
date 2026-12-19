# Metaxy 接口

[English](README.md) | **简体中文**

Metaxy 应用背后的 HTTP 接口。网页版用的就是这些接口，它能做的你都能做。所有接口和请求、返回的格式都在 [`openapi.json`](openapi.json)（OpenAPI 3.1）里。这一页讲规范文件里看不出来的部分：连到哪里、怎么登录、流式回复怎么收、报错是什么意思。

最快的用法是 [`sdk/python`](../../sdk/python) 里的 Python 客户端（`pip install metaxy-world`）。同样的文档、每个接口都带示例的在线版：[krinomatrix.com/cn/developers](https://krinomatrix.com/cn/developers/)。

## 地址

| 地区 | 应用 | 接口 |
| --- | --- | --- |
| 中国大陆 | `https://krinomatrix.com/cn/products/metaxy/` | `https://krinomatrix.com/cn/products/metaxy/api/` |
| 国际 | `https://krinomatrix.com/global/products/metaxy/` | `https://krinomatrix.com/global/products/metaxy/api/` |

两个地区是**两套独立部署**，服务器、数据库、账号各自分开，用户数据不跨境。所以在一个地区注册的账号，在另一个地区不存在。

自己部署的服务器，接口在 `http://<主机>:8630/api/`。

## 鉴权

登录应用，在 设置 → API 密钥 里创建一把 **API 密钥**。它以 `km_` 开头，只显示一次，删掉之前一直有效。每个请求都放在 Bearer 头里：

```bash
API=https://krinomatrix.com/cn/products/metaxy/api
curl -s $API/characters -H "Authorization: Bearer $METAXY_API_KEY"
```

API 密钥能做应用里能做的一切，只有管理密钥和注销账号不行，这两件要在网页上登录后操作。像密码一样保管，泄露了就在设置里删掉。

也可以用密码登录，拿返回的 token 用（一周后过期）：

```bash
curl -s $API/auth/login -H 'Content-Type: application/json' \
  -d '{"username": "me", "password": "secret"}'
# → {"token": "…", "user": {"id": "…", "username": "me", "display_name": "…", "settings": {…}}}
```

| 接口 | |
| --- | --- |
| `POST /auth/register` | `username`、`password`（6–128 位）、可选 `display_name` → `token`、`user` |
| `POST /auth/login` | `username`、`password` → `token`、`user` |
| `POST /auth/logout` | 让 token 失效 |
| `GET /me` · `PATCH /me` | 账号信息和设置 |
| `DELETE /me` | 删除账号和里面的一切，请求体 `{"password": "…"}` |

删掉的密钥、过期的登录 token 会得到 `401`。

## 和角色聊天

1. `GET /characters` 列出你的角色。新账号自带官方默认角色。
2. `POST /sessions`，请求体 `{"character_id": "…"}`，开始一段对话。返回里有角色的开场白 `greeting`。
3. 发消息，可以等整句回复，也可以流式接收：

| 接口 | 请求体 | 返回 |
| --- | --- | --- |
| `POST /sessions/{id}/messages` | `text`、可选 `image`（data URL）、`source`（`app` / `voice` / `glasses`） | 一个 JSON：`reply`、`user`、`actions`、`decision`、`memory_job` |
| `POST /sessions/{id}/stream` | 同上，另可带 `audio`（`data:audio/wav;base64,…`） | `text/event-stream` |
| `POST /sessions/{id}/events` | `type`：`gesture`（带 `gesture`）、`idle`、`perception`（带 `image`） | 同 `/messages` |
| `POST /sessions/{id}/end` | — | 会话信息，加一段简短总结 `summary` |

### 流式回复

`/stream` 按下面的顺序发 [SSE 事件](https://html.spec.whatwg.org/multipage/server-sent-events.html)：

```
event: decision
data: {"actions": ["RESPOND"], "policy": "rules", "label": "…"}

event: delta
data: {"text": "你"}

event: delta
data: {"text": "好呀！"}

event: done
data: {"reply": {…}, "user": {…}, "actions": […], "decision": {…}, "memory_job": "…"}
```

- 最先到的是 `decision`：这一轮互动策略的选择，比如回应、安静陪着、做个动作。
- `delta` 是一段段回复文字，把各段的 `text` 拼起来就是整句回复。
- `done` 里是和 `/messages` 一样的完整结果。
- 生成中途失败时，会用 `error`（`{"message": "…"}`）代替 `done`。

如果接口前面有反向代理，这个接口要关掉代理缓冲。

## Studio 参考图

生成新形象时，可以在 JSON 请求体顶层加入一张可选的 `reference`。使用静态 JPEG、PNG 或 WebP 的 base64 data URL。图片在 base64 编码前不得超过 1.5 MiB，长边最多 1280 像素。MIME 类型须与文件一致。接口不接受远程网址或媒体路径。

| 接口 | 使用方法 |
| --- | --- |
| `POST /workbench/design` | 有参考图时，可省略 `prompt`，也可填写希望调整的细节。无参考图时须填写非空描述。使用 `reference` 时请省略 `base`。响应中包含 `images` 和 `used`。 |
| `POST /workbench/character` | 仍需提供角色描述 `prompt` 或已起名的 `draft`。参考图只用于绘制形象。默认在后台生成，可查看 `character.pending`，再用 `GET /characters/{id}` 刷新状态。 |

下面用 Python 从本地 JPEG 准备两种请求体，可任选其一。

```python
import base64
from pathlib import Path

ref = "data:image/jpeg;base64," + base64.b64encode(Path("sketch.jpg").read_bytes()).decode("ascii")
design = {"reference": ref, "prompt": "给角色加一条绿色围巾"}
character = {"reference": ref, "prompt": "一位喜欢收集海玻璃的灯塔看守人"}
```

请使用有权分享的作品，勿上传真人照片。Metaxy 会移除元数据，重新编码后交给图像服务商完成本次绘制。平台保存生成的立绘，不保存原图。生成沿用现有额度。参考图无效时返回 `400`，当前服务不支持参考图时返回 `503`，不会自动改用纯文字生成。

## 记忆

角色会记住和你有关的重要事情。这些记忆你都能看到、修改和删除。

| 接口 | |
| --- | --- |
| `GET /memories?character_id=…` | 可选 `status`（默认 `active`）、`type`、`q`（搜索） |
| `POST /memories` | `character_id`、`content`、`type`（`fact` / `preference` / `event` / `commitment`）、`reality`（`real` 是真实发生的，`story` 是一起编的故事）、`importance` 1–5、`pinned`、`sensitive` |
| `PATCH /memories/{id}` | 修改以上任意字段 |
| `POST /memories/{id}/forget` · `/restore` | 忘掉一条记忆，或者找回来 |
| `DELETE /memories/{id}` | 永久删除 |
| `GET /memories/candidates?character_id=…` | 角色提议记住、等你确认的内容 |
| `POST /memories/candidates/{id}/accept` · `DELETE /memories/candidates/{id}` | 接受或拒绝提议 |
| `GET /memory-jobs/{id}?wait=…` | 一轮对话触发的后台记忆整理（对话结果里的 `memory_job`） |
| `GET /relations/{character_id}/export` · `POST …/import` | 导出或导入你和这个角色的全部关系：记忆和羁绊 |

## 语音与视觉

| 接口 | |
| --- | --- |
| `POST /voice/tts` | `text`、可选 `voice`、`rate`（0.5–2.0）→ 音频。格式看返回的 `Content-Type` |
| `POST /voice/stt` | 语音识别（服务器开启时可用） |
| `GET /voice/config` | 这台服务器提供哪些语音服务 |
| `POST /vision/describe` | `image`（data URL）、可选 `question` |

### 语音回合与打断

- 在消息、流式消息或事件中传可选的 `tz`，值为当地时间相对 UTC 的分钟数，范围为整数 −840 至 840。北京时间传 `480`，浏览器可用 `-new Date().getTimezoneOffset()`。未知时省略。
- 向 `POST /sessions/{id}/stream` 提交语音，设置 `source` 为 `voice`。建议使用 16 kHz 单声道 PCM16 WAV 的 data URL，客户端单轮最长 300 秒，`audio` 字段不超过 14,000,000 个字符。录音较长时分轮发送。画面需要单独授权。
- 可用 `POST /voice/partial` 上传最近约 4 秒的 WAV（multipart 字段 `file`）获取临时字幕。可能返回空 `text`。临时字幕和整轮转写可能分别计费。
- 从 `GET /voice/config` 的 `tts.voices` 选择音色。`POST /voice/tts` 每次接受 1 至 600 个字符。可设置 `stream: true`，有 Ogg Opus 解码能力时可同时请求 `opus_stream: true`。根据实际响应的 `Content-Type` 解码。`audio/pcm` 为小端有符号 16 位单声道，采样率读取 `X-Sample-Rate`，当前为 24000 Hz。网络分块可能截断一个样本。
- 用户打断时停止本地播放，丢弃队列。拿到消息 ID 后可向 `POST /sessions/{sid}/messages/{mid}/heard` 提交 `{"heard":"已播放的原文前缀"}`，不能改写原文。

### 设备 WebSocket

沿用本站 API 基址，将 `https` 换成 `wss`，追加 `/devices/ws?auth=frame&kind=glasses-sim`。连接后 5 秒内发送首帧 `{"type":"auth","token":"<登录令牌>"}`，避免将令牌放入 URL。模拟器收到 `state` 后发送 `{"type":"hello","character_id":"<角色 ID>"}`。手机宿主使用 `kind=g1-host`，在认证帧之后直接发送 `hello`，再等待 `state`。关闭码 `4401` 表示认证失败或设备类型不受支持。此连接只负责应用会话，不能用于眼镜硬件配对。

## 其他接口

`openapi.json` 里还有：角色编辑和版本（`/characters/*`）、`krino-persona/1` 人设包的导入导出、工坊（`/workshop/*`）、圈子（`/social/*`）、Metaxy G1 设备接口（HTTP 路由 `/devices/*`，WebSocket 另见上文）、积分（`/credits`）、服务状态（`/health`、`/status`、`/services`）。

## 报错

报错是 JSON：`{"detail": "…"}`。提示是写给人看的，用所在地区的语言。

| 状态码 | 含义 |
| --- | --- |
| `400` | 请求不完整，比如消息是空的 |
| `401` | 没带 token，或 token 过期了 |
| `404` | 东西不存在，或者不是你的 |
| `409` | 这段会话属于另一个角色，和你传的 `character_id` 对不上 |
| `422` | 请求体格式不对 |
| `429` | 今天的积分用完了 |
| `502` / `503` | 上游的模型或语音服务出错了，一般重试就好 |

## 更新规范文件

`openapi.json` 只覆盖公开接口。用隔离环境导出后端规范，仅同步核对过的公开路由和相关请求结构。WebSocket 帧另行记录。

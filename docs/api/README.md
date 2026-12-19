# Metaxy API

**English** | [简体中文](README.zh-CN.md)

The HTTP API behind the Metaxy app. The web app uses the same endpoints, so anything it does you can do too. Every endpoint, with its request and response schema, is in [`openapi.json`](openapi.json) (OpenAPI 3.1). This page covers what the schema can't: where to connect, how to sign in, how streaming works, and what errors mean.

The quickest way in is the Python client in [`sdk/python`](../../sdk/python) (`pip install metaxy-world`). The same docs, with an example for every endpoint, are online at [krinomatrix.com/global/developers](https://krinomatrix.com/global/developers/).

## Base URLs

| Region | App | API |
| --- | --- | --- |
| Mainland China | `https://krinomatrix.com/cn/products/metaxy/` | `https://krinomatrix.com/cn/products/metaxy/api/` |
| International | `https://krinomatrix.com/global/products/metaxy/` | `https://krinomatrix.com/global/products/metaxy/api/` |

The two regions are **separate deployments** with their own servers, databases and accounts. User data never crosses between them, so an account made in one region does not exist in the other.

A server you run yourself serves the API at `http://<host>:8630/api/`.

## Authentication

Sign in to the app and create an **API key** under Settings → API keys. It starts with `km_`, is shown only once and stays valid until you delete it. Send it as a Bearer header on every request:

```bash
API=https://krinomatrix.com/global/products/metaxy/api
curl -s $API/characters -H "Authorization: Bearer $METAXY_API_KEY"
```

An API key can do everything the app does except manage keys and delete the account; those need a signed-in browser. Keep it like a password, and delete it in Settings if it leaks.

You can also log in with a password and use the token it returns (it expires after a week):

```bash
curl -s $API/auth/login -H 'Content-Type: application/json' \
  -d '{"username": "me", "password": "secret"}'
# → {"token": "…", "user": {"id": "…", "username": "me", "display_name": "…", "settings": {…}}}
```

| Endpoint | |
| --- | --- |
| `POST /auth/register` | `username`, `password` (6–128 characters), optional `display_name` → `token`, `user` |
| `POST /auth/login` | `username`, `password` → `token`, `user` |
| `POST /auth/logout` | Revokes the token |
| `GET /me` · `PATCH /me` | Your account and settings |
| `DELETE /me` | Deletes the account and everything in it. Body: `{"password": "…"}` |

A deleted key or an expired login token gets `401`.

## Talking to a character

1. `GET /characters` lists your characters. A new account already has the official default character.
2. `POST /sessions` with `{"character_id": "…"}` starts a conversation. The response includes the character's `greeting`.
3. Send turns, either all at once or streamed:

| Endpoint | Body | Response |
| --- | --- | --- |
| `POST /sessions/{id}/messages` | `text`, optional `image` (data URL), `source` (`app` / `voice` / `glasses`) | One JSON object: `reply`, `user`, `actions`, `decision`, `memory_job` |
| `POST /sessions/{id}/stream` | Same, plus optional `audio` (`data:audio/wav;base64,…`) | `text/event-stream` |
| `POST /sessions/{id}/events` | `type`: `gesture` (with `gesture`), `idle`, or `perception` (with `image`) | Same as `/messages` |
| `POST /sessions/{id}/end` | — | The session plus a short `summary` |

### Streaming

`/stream` sends [server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) in this order:

```
event: decision
data: {"actions": ["RESPOND"], "policy": "rules", "label": "…"}

event: delta
data: {"text": "Hi"}

event: delta
data: {"text": " there!"}

event: done
data: {"reply": {…}, "user": {…}, "actions": […], "decision": {…}, "memory_job": "…"}
```

- `decision` comes first. It says what the interaction policy chose for this turn, such as replying, staying quiet, or making a gesture.
- `delta` events carry the reply in pieces. Join their `text` fields to get the whole reply.
- `done` carries the same object `/messages` returns.
- `error` (`{"message": "…"}`) can replace `done` if generation fails partway through.

A reverse proxy in front of the API must turn off response buffering for this endpoint.

## Studio reference images

To guide a new portrait, send one optional `reference` at the top level of the JSON body. Use a static JPEG, PNG or WebP as a base64 data URL, up to 1.5 MiB **before** base64 encoding and 1280 pixels on the longest side. The MIME type must match the file. Remote URLs and media paths are rejected.

| Endpoint | How to use the reference |
| --- | --- |
| `POST /workbench/design` | With a reference, you can omit `prompt` or describe changes. Without one, supply a nonblank `prompt`. Omit `base` when using `reference`. The response includes `images` and `used`. |
| `POST /workbench/character` | Supply a character description in `prompt` or a named `draft`. The reference guides the portrait only. Generation runs in the background by default. Check `character.pending` and refresh with `GET /characters/{id}`. |

For example, prepare either request body from a local JPEG in Python.

```python
import base64
from pathlib import Path

ref = "data:image/jpeg;base64," + base64.b64encode(Path("sketch.jpg").read_bytes()).decode("ascii")
design = {"reference": ref, "prompt": "Give the character a green scarf"}
character = {"reference": ref, "prompt": "A lighthouse keeper who collects sea glass"}
```

Use artwork you have permission to share. Do not upload photos of real people. Metaxy removes metadata and sends a re-encoded copy to the image provider for this request. It saves the generated portrait and discards the input. Generation uses your usual quota. Invalid references return `400`. A service that lacks reference support returns `503` without retrying as a text-only request.

## Memory

A character remembers what matters about you. You can see, correct and remove all of it.

| Endpoint | |
| --- | --- |
| `GET /memories?character_id=…` | Optional `status` (`active` by default), `type`, `q` (search) |
| `POST /memories` | `character_id`, `content`, `type` (`fact` / `preference` / `event` / `commitment`), `reality` (`real` for things that happened, `story` for shared fiction), `importance` 1–5, `pinned`, `sensitive` |
| `PATCH /memories/{id}` | Change any of those fields |
| `POST /memories/{id}/forget` · `/restore` | Forget a memory and bring it back |
| `DELETE /memories/{id}` | Delete permanently |
| `GET /memories/candidates?character_id=…` | Things the character proposes to remember, waiting for you to confirm |
| `POST /memories/candidates/{id}/accept` · `DELETE /memories/candidates/{id}` | Accept or reject a proposal |
| `GET /memory-jobs/{id}?wait=…` | The background memory update a turn started (`memory_job` in the turn result) |
| `GET /relations/{character_id}/export` · `POST …/import` | Move a character's whole relationship with you: memories and bond |

## Voice and vision

| Endpoint | |
| --- | --- |
| `POST /voice/tts` | `text`, optional `voice`, `rate` (0.5–2.0) → audio bytes. Check the `Content-Type` to see the format |
| `POST /voice/stt` | Speech recognition, for servers that have it enabled |
| `GET /voice/config` | Which speech services this server offers |
| `POST /vision/describe` | `image` (data URL), optional `question` |

### Voice turns and interruption

- Messages, streaming messages and events accept an optional `tz` integer in minutes east of UTC, from −840 to 840. Use `480` for Beijing, or `-new Date().getTimezoneOffset()` in a browser. Omit it when unknown.
- For `POST /sessions/{id}/stream` set `source` to `voice` and send a WAV data URL in `audio`. Use 16 kHz mono PCM16. Limit each turn to 300 seconds and the field to 14,000,000 characters. Split longer recordings into turns. Obtain separate consent for camera images.
- For provisional captions send about four recent seconds of WAV to `POST /voice/partial` as multipart field `file`. The returned `text` can be empty. Partial and final transcription can incur separate charges.
- Choose a voice from `tts.voices` in `GET /voice/config`. Send 1–600 characters per `POST /voice/tts`. Request `stream: true` and optionally `opus_stream: true` if you can decode Ogg Opus. Decode the actual `Content-Type`. For `audio/pcm` read signed little-endian 16-bit mono samples at `X-Sample-Rate` (currently 24000 Hz). A network chunk can split a sample.
- On interruption, stop playback and discard queued audio. Once you have the message ID, send `{"heard":"exact prefix played"}` to `POST /sessions/{sid}/messages/{mid}/heard`. Preserve the original wording.

### Device WebSocket

Use the site API base with `wss` in place of `https` and append `/devices/ws?auth=frame&kind=glasses-sim`. Within five seconds send `{"type":"auth","token":"<login token>"}` as the first frame. Keep tokens out of URLs. The simulator receives `state` before sending `{"type":"hello","character_id":"<character ID>"}`. A phone host uses `kind=g1-host` and sends `hello` immediately after authentication, before waiting for `state`. Close code `4401` indicates failed authentication or an unsupported device type. Hardware pairing is separate from this application session.

## Everything else

`openapi.json` also covers the character editor and versions (`/characters/*`), character import and export as `krino-persona/1` packages, the workshop (`/workshop/*`), the social circle (`/social/*`), the Metaxy G1 device bridge (HTTP routes under `/devices/*`, with the WebSocket documented separately above), credits (`/credits`) and service status (`/health`, `/status`, `/services`).

## Errors

Errors are JSON in the form `{"detail": "…"}`. The message is written for people and is in the region's language.

| Status | Meaning |
| --- | --- |
| `400` | The request is incomplete, for example an empty message |
| `401` | Missing or expired token |
| `404` | The thing doesn't exist, or it isn't yours |
| `409` | The session belongs to a different character than the one you named |
| `422` | The body doesn't match the schema |
| `429` | Today's credits are used up |
| `502` / `503` | A model or voice service upstream failed. Retrying usually works |

## Regenerating the schema

`openapi.json` covers the public API. Export the backend schema in an isolated environment and sync only reviewed public routes and related request schemas. WebSocket frames are documented separately.

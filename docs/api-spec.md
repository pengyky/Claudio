# Claudio API Spec

## Overview

Claudio 的 API 分为两类：

1. HTTP API
2. WebSocket Stream API

默认约定：
- Base URL: `http://localhost:8080`
- Content-Type: `application/json`

## HTTP APIs

## POST `/api/chat`

发送一条用户消息，让 Claudio 返回本轮响应结果。

### Request
```json
{
  "message": "来点适合下雨天早晨的歌",
  "mode": "chat"
}
```

### Response
```json
{
  "ok": true,
  "action": {
    "say": "今天这种天气，适合从温一点的节奏开始。",
    "play": {
      "query": "rainy morning indie"
    },
    "reason": "结合天气和早晨场景做轻量开场",
    "segue": "先从一首不太打扰人的歌开始。"
  },
  "requestId": "req_001"
}
```

## GET `/api/now`

获取当前播放和当前播报状态。

## GET `/api/next`

获取 Claudio 当前建议的下一首歌曲。

## GET `/api/taste`

读取用户偏好摘要。

## GET `/api/plan/today`

获取今天的节律计划和已触发广播节点。

## POST `/api/play`

请求立即播放一首歌。

### Request
```json
{
  "query": "宇多田光 first love"
}
```

或：

```json
{
  "trackId": "789"
}
```

## POST `/api/skip`

请求切歌。

## POST `/api/speak`

单独触发一段播报，不一定伴随播放动作。

## POST `/api/scheduler/trigger`

手动触发一个计划节点，便于开发和调试。

## Response Envelope

建议统一格式：

```ts
type ApiResponse<T> = {
  ok: boolean
  data?: T
  error?: {
    code: string
    message: string
  }
}
```

## Error Codes

建议约定：
- `BAD_REQUEST`
- `NOT_FOUND`
- `INTEGRATION_ERROR`
- `MODEL_ERROR`
- `PLAYER_ERROR`
- `TTS_ERROR`
- `STATE_ERROR`
- `INTERNAL_ERROR`

## WebSocket API

## `WS /stream`

用于推送实时状态更新。

### Event Format
```ts
type StreamEvent =
  | {
      type: "chat.delta"
      requestId: string
      text: string
    }
  | {
      type: "chat.done"
      requestId: string
    }
  | {
      type: "speech.ready"
      audioUrl: string
      text: string
    }
  | {
      type: "track.changed"
      trackId: string
      title: string
      artist: string
    }
  | {
      type: "track.queued"
      trackId: string
      title: string
    }
  | {
      type: "scheduler.triggered"
      event: string
      at: string
    }
  | {
      type: "state.updated"
      key: string
    }
  | {
      type: "error"
      code: string
      message: string
    }
```

## Internal Action Contract

```ts
type ClaudioAction = {
  say?: string
  play?: {
    query?: string
    trackId?: string
  }
  reason?: string
  segue?: string
}
```

## MVP Scope

MVP 必需接口：
- `POST /api/chat`
- `GET /api/now`
- `POST /api/play`
- `POST /api/skip`
- `WS /stream`

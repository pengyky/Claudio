# Claudio Data Model

## Overview

本文档定义 Claudio 系统中所有核心数据结构的 TypeScript 类型、状态存储设计和持久化策略。

> 架构设计参考：`Design sketch/结构.png`

---

## Core Entities

### Message

```ts
type MessageRole = "user" | "assistant" | "system"

type Message = {
  id: string
  role: MessageRole
  content: string
  action?: ClaudioAction
  createdAt: string  // ISO 8601
  requestId: string
  ttsAudioUrl?: string
}
```

### Play Record

```ts
type PlayRecord = {
  id: string
  trackId: string
  title: string
  artist: string
  album?: string
  coverUrl?: string
  source: "search" | "playlist" | "recommendation" | "manual"
  playedAt: string
  duration?: number        // 实际播放时长（秒）
  completed: boolean       // 是否完整播放
  skippedAt?: string       // 切歌时间
}
```

### Track

```ts
type Track = {
  id: string
  title: string
  artist: string
  album: string
  coverUrl: string
  url: string              // 播放直链
  duration: number         // 总时长（秒）
  source: "netease"
  cachedAt: string         // 直链缓存时间
}
```

### User Preferences

```ts
type UserPrefs = {
  // Scheduler
  schedulerEnabled: boolean
  quietHoursStart: string  // "23:30"
  quietHoursEnd: string    // "07:00"
  broadcastFrequency: "low" | "normal" | "high"

  // Energy levels per time slot
  morningEnergy: "low" | "medium"
  workdayEnergy: "low" | "medium"
  eveningEnergy: "medium" | "high"

  // Output
  defaultDevice?: string
  ttsVoice: string
  language: "zh-CN" | "en-US"
}
```

### Daily Plan

```ts
type PlanItem = {
  id: string
  time: string             // "07:00"
  label: string            // "早安开场"
  kind: "fixed_time" | "interval_check" | "calendar_hook" | "state_aware"
  status: "pending" | "done" | "skipped" | "failed"
  completedAt?: string
}

type DailyPlan = {
  date: string             // "2026-07-02"
  items: PlanItem[]
}
```

### Session

```ts
type Session = {
  id: string
  startedAt: string
  lastActiveAt: string
  mode: "idle" | "chatting" | "playing" | "broadcasting"
  currentRequestId?: string
}
```

### Now Playing

```ts
type NowPlaying = {
  track: Track | null
  startedAt: string | null
  position: number          // 当前播放进度（秒）
  isPlaying: boolean
  queue: Track[]
  queueIndex: number
}
```

---

## State Store Schema

```ts
type ClaudioState = {
  messages: Message[]
  plays: PlayRecord[]
  prefs: UserPrefs
  plan: DailyPlan
  session: Session
  nowPlaying: NowPlaying

  // Scheduler metadata
  lastTriggeredAt: string | null
  lastTriggerType: string | null
  lastBroadcastAt: string | null
  cooldownUntil: string | null
  completedPlanItems: string[]
  skippedPlanItems: string[]

  // Memory injection
  recentUserIntent: string | null
  recentTracks: string[]      // 最近 5 首 trackId
  lastFeedback: string | null
  currentMode: "chat" | "broadcast" | "idle"
}
```

---

## Persistence Strategy

### Storage Layers

| 数据 | 存储方式 | 位置 | 说明 |
|------|---------|------|------|
| `messages` | JSON file | `data/messages.json` | 追加写，保留最近 500 条 |
| `plays` | JSON file | `data/plays.json` | 追加写，保留最近 1000 条 |
| `prefs` | JSON file | `data/prefs.json` | 覆盖写 |
| `plan` | JSON file | `data/plan.json` | 每日覆盖写 |
| `session` | In-memory | — | 重启后重建 |
| `nowPlaying` | In-memory | — | 重启后清空 |
| Track cache | File | `cache/tracks/` | 按 trackId 缓存直链 |
| TTS cache | File | `cache/tts/` | 按文本 hash 缓存音频 |

### 写入策略

```
messages:       append-only, 每 10 条或每 60 秒批量刷盘
plays:          append-only, 每 5 条或每 30 秒批量刷盘
prefs:          write-through, 每次变更立即刷盘
plan:           write-through, 每天首次生成 + 每次完成更新
```

---

## API Contracts

### ClaudioAction（模型输出结构）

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

### API Response Envelope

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

### Stream Events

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
      coverUrl?: string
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

### Scheduler Event

```ts
type SchedulerEvent = {
  id: string
  kind: "fixed_time" | "interval_check" | "calendar_hook" | "state_aware"
  label: string
  at: string
  timeSlot: "morning" | "workday" | "evening" | "late-night"
  reason: string
}
```

---

## Environment Context

```ts
type EnvironmentContext = {
  now: string               // ISO 8601
  timeSlot: "morning" | "workday" | "evening" | "late-night"
  dayOfWeek: string
  weather?: {
    condition: string
    temperature: number
    feelsLike: number
    humidity: number
  }
  calendar?: Array<{
    time: string
    title: string
    duration: number        // 分钟
  }>
  nowPlaying: {
    trackId: string | null
    title: string | null
    artist: string | null
  } | null
}
```

---

## Context Assembly Input

```ts
type ContextAssemblyInput = {
  systemPrompt: string
  styleRules: string
  outputContract: string
  userKnowledge: {
    taste: string
    routines: string
    playlists: Playlist[]
    moodRules: string
  }
  environment: EnvironmentContext
  memory: {
    recentTracks: string[]
    recentUserIntent: string | null
    lastFeedback: string | null
  }
  turn: {
    type: "user_chat" | "scheduled_broadcast" | "manual_trigger"
    userMessage?: string
    schedulerEvent?: SchedulerEvent
  }
}
```

---

## State Transitions

### Session Mode

```
idle ──→ chatting    (用户发起对话)
idle ──→ broadcasting (scheduler 触发)
chatting ──→ playing  (模型返回 play action)
chatting ──→ idle     (对话结束，无后续动作)
broadcasting ──→ playing (播报结束，开始放歌)
broadcasting ──→ idle    (播报结束，无播放)
playing ──→ idle     (歌曲结束或用户暂停)
```

### NowPlaying

```
null ──→ { track, isPlaying: true }   (开始播放)
{ track, isPlaying: true } ──→ { track, isPlaying: false }  (暂停)
{ track, ... } ──→ { track, isPlaying: true }   (恢复)
{ track, ... } ──→ { nextTrack, isPlaying: true }  (切歌/自然结束)
{ track, ... } ──→ null   (队列清空，停止)
```

---

## Related Documents

- [架构说明](./architecture.md) — 系统层级和数据流
- [前端规格](./frontend-spec.md) — UI 状态映射
- [接口规范](./api-spec.md) — API 数据结构
- [结构图](../Design%20sketch/结构.png) — 架构参考

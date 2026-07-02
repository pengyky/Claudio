# Claudio Architecture

## Overview

Claudio 是一个本地运行的个人 AI 电台系统。

它通过 `Claude` 负责理解与决策，通过音乐、语音、天气、日历和设备投放等外部能力完成执行，并通过一个 `PWA / Web App` 向用户提供播放器式交互体验。

## High-Level Architecture

```text
User
  ↓
Web App / PWA
  ↓
Local Node.js Server
  ↓
Core Orchestrator
  ├─ Claude
  ├─ NeteaseCloudMusicApi
  ├─ Fish Audio
  ├─ Feishu Calendar
  ├─ Weather API
  └─ UPnP
  ↓
State Store / Cache / Stream Events
```

## Design Principles

### 1. Local-first
- 本地 Node.js 服务承载核心逻辑
- 便于播放器控制、缓存和家庭设备接入

### 2. Orchestration-first
- 核心不是单次 prompt
- 而是“上下文收集 -> 模型决策 -> 动作执行 -> 状态更新”

### 3. Persona-driven
- 输出要像个人 AI 电台，而不是普通助手

### 4. Stateful by default
- 系统默认有记忆
- 需要持续保存对话、播放历史、偏好和计划

## System Layers

### Presentation Layer
前端是播放器式 `Web App / PWA`，负责展示和交互。

### Application Layer
本地 `Node.js` 服务提供 HTTP 和 WebSocket，并承接所有请求。

### Core Domain Layer
核心模块建议包括：
- `Intent Router`
- `Context Builder`
- `Claude Adapter`
- `Scheduler`
- `TTS Pipeline`
- `Player Service`
- `Orchestrator`

### Integration Layer
第三方接入层建议独立封装：
- Claude
- NeteaseCloudMusicApi
- Fish Audio
- Feishu API
- Weather API
- UPnP

## User Knowledge Model

核心用户语料：
- `taste.md`
- `routines.md`
- `playlists.json`
- `mood-rules.md`

这些文件共同定义：
- 用户长期偏好
- 时间节律
- 可用歌单
- 不同场景下的风格规则

## Context Assembly Model

每次触发建议按 6 类信息组装上下文：

1. System Prompt
2. User Knowledge
3. Environment Context
4. Memory Context
5. User Input / Tool Results
6. Execution Trace

## Execution Flows

### Chat-driven Flow

```text
User Input
  → Route Intent
  → Build Context
  → Call Claude
  → Parse Action
  → Execute Say/Play
  → Update State
  → Stream Result
```

### Scheduled Broadcast Flow

```text
Scheduled Event
  → Collect Time/Weather/Calendar
  → Build Context
  → Call Claude
  → Generate Broadcast + Music Choice
  → TTS
  → Playback
  → Update Plan/State
  → Stream Result
```

### Music Playback Flow

```text
Play Intent
  → Resolve Track
  → Fetch URL
  → Update Queue
  → Start Playback
  → Persist Play Record
  → Push Now Playing Event
```

## State Management

建议至少维护以下状态：
- `messages`
- `plays`
- `prefs`
- `plan`
- `session`
- `nowPlaying`

## Event Stream Model

建议 WebSocket 推送统一事件格式：

```ts
type StreamEvent =
  | { type: "chat.delta"; text: string }
  | { type: "speech.ready"; audioUrl: string }
  | { type: "track.changed"; trackId: string; title: string }
  | { type: "scheduler.triggered"; name: string }
  | { type: "state.updated"; key: string }
  | { type: "error"; message: string }
```

## MVP Boundary

MVP 阶段建议只覆盖：
- 单用户
- 单机运行
- 本地播放器
- Claude 文本编排
- 网易云搜歌与播放
- Fish Audio 语音播报
- 状态记录
- 基础 WebSocket 推送

## Summary

Claudio 的架构本质上是：
- 前端提供播放器式交互
- 本地 Node.js 服务承担应用中枢
- 核心编排层负责理解、决策和执行
- 第三方能力层提供音乐、语音、环境与投放支持
- 状态层保证系统具备连续性和记忆性

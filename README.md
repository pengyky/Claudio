# Claudio

Claudio 是一个本地运行的个人 AI 电台系统。它以播放器为交互入口，以本地 `Node.js` 服务为控制中枢，以 `Claude` 为决策核心，并接入音乐、语音、天气、日历和设备投放等能力，生成带有连续感的个性化听歌体验。

## 项目目标

Claudio 要解决的不是“如何播放一首歌”，而是“如何在特定时间、特定情境下，为特定用户编排一段自然的听歌体验”。

核心目标包括：

- 基于长期偏好和实时环境生成个性化播报
- 根据场景选择、切换和衔接音乐
- 通过本地服务统一编排模型、工具和状态
- 以播放器式前端承载完整交互体验

## 核心能力

- `AI 播报`
  生成开场、过渡、推荐理由和收束文案。

- `个性化选歌`
  基于用户口味、作息、歌单和历史播放记录生成推荐。

- `音乐播放`
  通过音乐 API 搜歌、获取直链、查询歌词和候选结果。

- `语音合成`
  通过 TTS 将播报文本转成可播放音频。

- `环境感知`
  利用时间、天气和日历信息提升播报与选歌的相关性。

- `主动触发`
  通过调度器在合适时间自动触发一轮播报和播放。

- `实时状态同步`
  通过 WebSocket 向前端推送当前播报、当前歌曲和执行状态。

## 系统形态

Claudio 由两部分组成：

1. `Web App / PWA`
   作为播放器和交互入口，负责展示和接收用户输入。

2. `Local Node.js Server`
   作为本地控制中枢，负责编排上下文、调用模型、调度任务和执行播放。

## 架构概览

### 前端层

- `Player`
- `Profile`
- `Settings`
- `Chat / Stream UI`
- `Service Worker Cache`

### 核心业务层

- `Intent Router`
- `Context Builder`
- `Claude Adapter`
- `Scheduler`
- `TTS Pipeline`
- `Player Service`
- `State Store`

### 集成层

- `Claude`
- `NeteaseCloudMusicApi`
- `Fish Audio`
- `Feishu API`
- `OpenWeather`
- `UPnP`

## 用户数据

Claudio 使用一组长期存在的用户语料作为个性化基础：

- `taste.md`
- `routines.md`
- `playlists.json`
- `mood-rules.md`

这些文件共同定义用户的音乐偏好、时间节律、可用歌单和场景规则。

## 一次请求的典型流程

1. 用户在前端发起请求，或调度器主动触发一轮任务。
2. 后端收集系统提示词、用户语料、环境信息和状态摘要。
3. `Intent Router` 判断当前任务类型。
4. `Context Builder` 组装本轮 prompt。
5. `Claude Adapter` 输出结构化动作。
6. `TTS Pipeline` 和 `Player Service` 执行动作。
7. `State Store` 更新状态，`WebSocket` 推送结果。

## 接口草案

### HTTP

- `POST /api/chat`
- `GET /api/now`
- `GET /api/next`
- `GET /api/taste`
- `GET /api/plan/today`
- `POST /api/play`
- `POST /api/skip`
- `POST /api/speak`

### WebSocket

- `WS /stream`

## 建议目录结构

```text
claudio/
├─ apps/
│  ├─ web/
│  └─ server/
├─ packages/
│  ├─ core/
│  ├─ integrations/
│  ├─ prompts/
│  ├─ state/
│  ├─ shared/
│  └─ user-data/
├─ public/
├─ cache/
├─ data/
└─ docs/
```

## MVP 范围

建议按以下顺序推进：

1. 前端播放器与本地服务联通
2. `Claude` 对话和基础 prompt 编排
3. 音乐搜索与播放
4. TTS 播报
5. 状态存储与播放历史
6. WebSocket 状态推送
7. 调度器主动触发
8. 天气、日历和设备投放接入

## 文档索引

### 架构与设计
- [架构说明](./docs/architecture.md) — 系统整体架构与设计原则
- [设计稿](./Design%20sketch/Claudio.png) — UI 视觉设计稿
- [结构图](./Design%20sketch/结构.png) — 系统架构图

### 开发文档
- [开发指南](./docs/development.md) — 环境搭建、工程结构与开发工作流
- [集成配置](./docs/integration-setup.md) — Claude、网易云、Fish Audio、飞书、天气等外部服务配置
- [前端规格](./docs/frontend-spec.md) — UI/UX 设计规范、组件树、交互状态与 PWA 策略
- [数据模型](./docs/data-model.md) — 核心数据结构、状态存储与持久化策略

### 功能设计
- [接口规范](./docs/api-spec.md) — HTTP 与 WebSocket API 设计
- [Prompt 设计](./docs/prompt-design.md) — 分层 Prompt 组装策略
- [调度规则](./docs/scheduler-rules.md) — 主动触发与节律调度

### 项目管理
- [MVP 计划](./docs/mvp-plan.md) — MVP 范围、阶段与成功标准
- [术语表](./docs/glossary.md) — 项目统一术语定义

## 项目愿景

Claudio 的目标不是成为一个“会放歌的页面”，而是成为一个真正理解用户节奏、能主动编排氛围、具有连续体验感的个人 AI 电台。

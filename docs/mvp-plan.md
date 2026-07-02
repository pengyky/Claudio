# Claudio MVP Plan

## Goal

在 MVP 阶段，Claudio 需要证明一件事：

“一个本地运行的 AI 电台系统，能够结合用户偏好和简单上下文，稳定地产生播报、推荐歌曲并完成播放。”

## MVP Success Criteria

满足以下条件即可视为 MVP 成功：

1. 用户可以在本地打开播放器页面
2. 用户可以输入一句话请求 Claudio 播报或放歌
3. Claudio 可以返回结构化动作
4. 系统可以完成搜歌和播放
5. 系统可以把播报文本转成语音
6. 前端可以实时看到当前状态变化
7. 系统可以记录基础播放历史和消息历史

## Scope

### In Scope
- 单用户
- 本地 Node.js 服务
- Web App / PWA 基础壳
- Claude 文本生成
- NeteaseCloudMusicApi 搜歌与播放
- Fish Audio TTS
- 基础状态存储
- WebSocket 实时状态同步
- 一个最小 scheduler 能力

### Out of Scope
- 多用户系统
- 账号体系
- 云端同步
- 复杂推荐算法
- 多设备复杂联动
- 高级视觉动效
- 长期记忆训练机制

## Phase Breakdown

### Phase 1: Skeleton
- 工程骨架
- `apps/web`
- `apps/server`
- `packages/*`
- 基础环境变量管理
- 本地启动脚本

### Phase 2: Basic Chat Turn
- `POST /api/chat`
- prompt 加载
- 用户语料加载
- Claude 调用封装
- `ClaudioAction` 输出解析

### Phase 3: Music Playback
- 网易云搜索封装
- 歌曲 URL 获取
- 播放器控制逻辑
- `POST /api/play`
- `POST /api/skip`

### Phase 4: Speech Pipeline
- `Fish Audio` 接入
- 文本转语音
- TTS 缓存
- `POST /api/speak`

### Phase 5: State and Stream
- `messages` 持久化
- `plays` 持久化
- `prefs` 基础存储
- `WS /stream`

### Phase 6: Scheduler MVP
- 定时任务注册
- 至少一个固定时段事件
- `POST /api/scheduler/trigger`

## Recommended Build Order

1. 工程结构和服务启动
2. `/api/chat`
3. Claude 动作协议
4. 音乐搜索与播放
5. TTS
6. 状态存储
7. WebSocket
8. scheduler
9. 天气 / 日历 / UPnP

## Risks

### 1. 模型输出不稳定
- 强制结构化 schema
- 后端做解析和兜底

### 2. 音乐直链不稳定
- 做本地缓存
- 搜索失败时 fallback 到歌单池

### 3. TTS 延迟过高
- 对固定开场文案预生成
- 做文本 hash 缓存

### 4. 状态设计过早复杂化
- MVP 只保留 `messages / plays / prefs / nowPlaying`

## Definition of Done

MVP 完成时，用户应能在本地做到：

1. 打开 Claudio 播放器
2. 输入“来点适合今晚的歌”
3. Claudio 返回一段播报
4. 系统把这段播报转成语音
5. 系统开始播放对应歌曲
6. 前端看到当前播放状态和播报状态
7. 历史记录被保留下来

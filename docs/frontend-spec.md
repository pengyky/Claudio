# Claudio Frontend Specification

## Overview

本文档定义 Claudio 前端播放器的 UI/UX 设计规范，包括页面结构、组件树、交互状态和 PWA 策略。

> 视觉设计稿参考：`Design sketch/Claudio.png`

---

## Design Philosophy

Claudio 前端的设计目标是：

1. **播放器优先** — 不是仪表盘，不是工具箱，而是一个以播放为核心的音乐播放界面
2. **低打扰** — 界面不应喧宾夺主，信息密度适中，色调柔和
3. **状态可见** — 用户随时能感知当前播放、当前播报和系统状态
4. **渐进式** — 核心功能无需安装即可使用，PWA 增强离线体验

---

## Page Architecture

```
App
├─ Player Page (主页面)
│  ├─ NowPlayingBar
│  ├─ BroadcastPanel
│  ├─ ChatPanel
│  └─ QueueDrawer
│
├─ Profile Page
│  ├─ TasteSummary
│  ├─ PlayHistory
│  └─ RoutineView
│
└─ Settings Page
   ├─ Preferences
   ├─ Integrations
   └─ SchedulerConfig
```

---

## Pages

### 1. Player Page（主页面）

播放器主页面，是用户进入后的默认视图。

**布局方案**（桌面端）：
- 左侧：封面 / 可视化区域（约占 40%）
- 右侧：Chat / Stream 交互区（约占 60%）
- 底部：NowPlayingBar（固定悬浮）

**布局方案**（移动端）：
- 单列垂直滚动
- 封面区 → 播报区 → 控制栏
- NowPlayingBar 始终固定底部

### 2. Profile Page

展示用户偏好摘要、播放历史和节律概览。

### 3. Settings Page

管理偏好设置、集成配置和调度器开关。

---

## Component Tree

### NowPlayingBar

```
NowPlayingBar
├─ AlbumCover
├─ TrackInfo
│  ├─ Title
│  ├─ Artist
│  └─ SourceLabel
├─ ProgressBar
├─ PlaybackControls
│  ├─ PrevButton
│  ├─ PlayPauseButton
│  ├─ NextButton
│  └─ VolumeSlider
└─ DeviceCastButton
```

**状态：**
- `idle` — 无歌曲播放
- `playing` — 正在播放
- `paused` — 已暂停
- `loading` — 加载中（显示骨架屏或旋转指示器）
- `error` — 播放失败

### BroadcastPanel

```
BroadcastPanel
├─ BroadcastText
├─ AudioWaveform（TTS 播放中动画）
├─ ReasonText
└─ SegueText
```

**状态：**
- `idle` — 无播报
- `speaking` — 正在播报（显示音频波形动画）
- `done` — 播报完成

### ChatPanel

```
ChatPanel
├─ MessageList
│  ├─ BroadcastMessage
│  ├─ TrackMessage
│  └─ UserMessage
├─ ChatInput
│  ├─ TextInput
│  ├─ SendButton
│  └─ QuickActions
└─ StreamingIndicator
```

**QuickActions 预设：**
- "来点适合现在听的歌"
- "换一种风格"
- "说说这首歌"

### QueueDrawer

```
QueueDrawer
├─ CurrentTrack
├─ UpNextList
│  └─ QueueItem[]
└─ QueueActions
   ├─ ClearAll
   └─ Shuffle
```

---

## Interaction Patterns

### 1. 手动请求 -> 响应

```
用户输入 → 显示 "thinking" 状态
       → 流式返回 say 文本（逐字显示）
       → TTS 音频就绪 → 播放语音
       → 歌曲加载 → NowPlayingBar 更新
       → 状态同步完成
```

### 2. 主动播报

```
系统触发 → BroadcastPanel 显示播报文本
       → TTS 自动播放
       → 播报结束 → 开始放歌（如有）
       → 前端不做打断式弹窗，仅做平滑过渡
```

### 3. 切歌

```
用户点击 Next → skip API
            → 当前歌曲 fade out
            → 下一首加载
            → fade in
            → NowPlayingBar 更新
```

### 4. WebSocket 实时同步

```
WS /stream 事件到达
  → chat.delta  → ChatPanel 追加文本
  → speech.ready → BroadcastPanel 播放音频
  → track.changed → NowPlayingBar 更新歌曲信息
  → scheduler.triggered → 显示主动播报提示
  → state.updated → 相关组件增量更新
```

---

## Visual Design Tokens

### Color Palette

```
--cl-bg-primary:       #0d0d0d    // 主背景（暗色）
--cl-bg-secondary:     #1a1a1a    // 次级背景
--cl-bg-elevated:      #262626    // 悬浮面板
--cl-text-primary:     #f0f0f0    // 主文字
--cl-text-secondary:   #a0a0a0    // 次级文字
--cl-text-muted:       #666666    // 弱化文字
--cl-accent:           #1ed760    // 强调色（播放中 / 活动状态）
--cl-accent-dim:       #169c46    // 强调色暗色
--cl-border:           #333333    // 分割线
--cl-error:            #e74c3c    // 错误状态
--cl-waveform:         #1ed760    // 音频波形色
```

### Typography

```
--cl-font-sans:  'Inter', -apple-system, BlinkMacSystemFont, sans-serif
--cl-font-mono:  'JetBrains Mono', 'Fira Code', monospace

// Scale
--cl-text-xs:     0.75rem
--cl-text-sm:     0.875rem
--cl-text-base:   1rem
--cl-text-lg:     1.125rem
--cl-text-xl:     1.25rem
--cl-text-2xl:    1.5rem
--cl-text-3xl:    2rem
```

### Spacing

```
--cl-space-1:  4px
--cl-space-2:  8px
--cl-space-3:  12px
--cl-space-4:  16px
--cl-space-5:  20px
--cl-space-6:  24px
--cl-space-8:  32px
--cl-space-10: 40px
--cl-space-12: 48px
```

### Border Radius

```
--cl-radius-sm:   6px
--cl-radius-md:   10px
--cl-radius-lg:   16px
--cl-radius-full: 9999px
```

---

## Responsive Breakpoints

```
--cl-breakpoint-sm:  640px   // 竖屏手机
--cl-breakpoint-md:  768px   // 横屏手机 / 小平板
--cl-breakpoint-lg:  1024px  // 平板横屏 / 小桌面
--cl-breakpoint-xl:  1280px  // 桌面
```

### 断点行为

| 断点 | Player Page 布局 | ChatPanel | QueueDrawer |
|------|-----------------|-----------|-------------|
| < 640px | 单列垂直 | 全宽 | 底部 Sheet |
| 640-1024px | 双列 | 右侧 50% | 右侧抽屉 |
| > 1024px | 双列 + 侧栏 | 右侧 60% | 右侧抽屉 |

---

## PWA Strategy

### Service Worker 缓存策略

```
Cache Name          Strategy        Content
─────────────────────────────────────────────
claudio-shell       Cache First     应用壳（HTML/JS/CSS）
claudio-images      Cache First     封面图、静态资源
claudio-audio       Network First   TTS 音频缓存
claudio-api         Network Only    API 响应（不缓存）
```

### Manifest

```json
{
  "name": "Claudio",
  "short_name": "Claudio",
  "description": "Personal AI Radio",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0d0d0d",
  "theme_color": "#0d0d0d",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192" },
    { "src": "/icons/icon-512.png", "sizes": "512x512" }
  ]
}
```

---

## Accessibility

- 所有交互元素支持键盘操作（Tab / Enter / Space / Arrow keys）
- 播放控制按钮有明确的 `aria-label`
- 播报文本区域标记为 `aria-live="polite"`
- 色彩对比度满足 WCAG AA 标准
- 支持 `prefers-reduced-motion` 关闭动画

---

## State Transitions

### 加载状态

- 首次加载：全屏骨架屏（封面区 + 文字区 + 控制栏占位）
- API 请求中：对应区域显示 pulse 动画
- 歌曲加载中：NowPlayingBar 进度条显示不确定模式

### 空状态

- 无播放历史：Profile 页显示引导文案
- 无歌单数据：提示创建或导入
- 无天气/日历数据：优雅降级，不显示错误

### 错误状态

- API 错误：Toast 通知，不阻断当前操作
- 播放失败：NowPlayingBar 显示错误图标 + 重试按钮
- WebSocket 断连：显示重连提示，自动重试

---

## Animation Guidelines

- 页面切换：淡入淡出，duration 200ms
- 列表项进入：staggered fadeInUp，每项延迟 50ms
- 播报文本：逐字显示（模拟打字），速度约 30ms/字
- 歌曲切换：封面轻微缩放 + 交叉淡入淡出
- 音频波形：CSS animation，正弦波动
- 主动播报：从底部滑入，不打断当前操作

---

## Related Documents

- [架构说明](./architecture.md) — 系统整体架构
- [数据模型](./data-model.md) — 前端状态结构
- [设计稿](../Design%20sketch/Claudio.png) — 视觉参考

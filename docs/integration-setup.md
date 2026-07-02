# Claudio Integration Setup

## Overview

本文档描述 Claudio 所有外部集成的申请、配置和本地调试方法。

Claudio 依赖以下外部服务（按重要性排序）：

1. **Claude API** — 大模型决策核心
2. **NeteaseCloudMusicApi** — 音乐搜索与播放
3. **Fish Audio** — TTS 语音合成
4. **飞书开放平台** — 日历读取
5. **OpenWeather** — 天气信息
6. **UPnP** — 设备投放

---

## 1. Claude API

### 申请

1. 访问 https://console.anthropic.com
2. 注册并创建 API Key
3. 确保账户有可用额度

### 配置

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxx
ANTHROPIC_MODEL=claude-sonnet-4-6        # 推荐模型
ANTHROPIC_MAX_TOKENS=4096
```

### 验证

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-sonnet-4-6","max_tokens":256,"messages":[{"role":"user","content":"Hello"}]}'
```

### 代码封装

Claude 调用通过 `packages/integrations/src/claude/` 下的 adapter 完成：

```ts
// packages/integrations/src/claude/adapter.ts
type ClaudeCallParams = {
  systemPrompt: string
  messages: Message[]
  maxTokens?: number
  temperature?: number
}

async function callClaude(params: ClaudeCallParams): Promise<ClaudioAction>
```

### 注意事项

- 使用结构化输出（tool use）保证 action 格式稳定
- 建议开启 prompt caching 降低延迟和费用
- 网络环境需要能够访问 `api.anthropic.com`

---

## 2. NeteaseCloudMusicApi

### 部署

网易云音乐 API 使用开源项目 `NeteaseCloudMusicApi` 本地部署：

```bash
git clone https://github.com/Binaryify/NeteaseCloudMusicApi.git
cd NeteaseCloudMusicApi
npm install
npm start
```

默认运行在 `http://localhost:3000`。

### 配置

```bash
# .env
NETEASE_API_BASE=http://localhost:3000
```

### 核心接口

```ts
// packages/integrations/src/netease/
searchSong(keyword: string, limit?: number): Promise<SearchResult[]>
getSongUrl(trackId: string): Promise<string>
getSongDetail(trackId: string): Promise<TrackDetail>
getLyric(trackId: string): Promise<string>
```

### 注意事项

- 音乐直链有时效性（通常约 30 分钟），需要缓存和刷新机制
- 部分歌曲可能无版权，需要 fallback 到用户歌单
- 频繁请求可能触发风控，建议加入请求间隔

---

## 3. Fish Audio

### 申请

1. 访问 https://fish.audio
2. 注册账号
3. 在控制台获取 API Key

### 配置

```bash
# .env
FISH_AUDIO_API_KEY=xxxxx
FISH_AUDIO_VOICE_ID=xxx          # 选择的音色 ID
FISH_AUDIO_BASE_URL=https://api.fish.audio
```

### 核心接口

```ts
// packages/integrations/src/fish-audio/
textToSpeech(text: string, voiceId?: string): Promise<AudioResult>
getVoices(): Promise<Voice[]>
```

### TTS Pipeline

```
输入文本 → 检查缓存（hash 匹配）
        → 缓存命中：直接返回音频 URL
        → 缓存未命中：
            → 调用 Fish Audio API
            → 等待合成完成
            → 保存到 cache/tts/
            → 返回音频 URL
```

### 推荐音色

选择自然、克制的中文音色，避免过于夸张或机械感。

### 注意事项

- TTS 延迟通常在 1-5 秒，对长文本建议分段
- 对高频固定文案（早安开场等）建议预生成
- 缓存以文本 hash 为 key，相同文本不重复生成

---

## 4. 飞书开放平台

### 申请

1. 访问 https://open.feishu.cn
2. 创建企业自建应用
3. 开通以下权限：
   - `calendar:calendar:read` — 读取日历
   - `calendar:calendar.event:read` — 读取日程
4. 发布应用并获取凭证

### 配置

```bash
# .env
FEISHU_APP_ID=cli_xxxxxxxx
FEISHU_APP_SECRET=xxxxxxxx
```

### 核心接口

```ts
// packages/integrations/src/feishu/
getTodayEvents(): Promise<CalendarEvent[]>
getEventDetail(eventId: string): Promise<CalendarEvent>
```

### 返回格式

```ts
type CalendarEvent = {
  id: string
  title: string
  startTime: string
  endTime: string
  location?: string
  description?: string
}
```

### 注意事项

- Token 有效期 2 小时，需要自动刷新
- 日历读取失败不应阻断主流程（作为可选上下文）
- 仅读取，不做写入操作

---

## 5. OpenWeather

### 申请

1. 访问 https://openweathermap.org
2. 注册并获取 API Key（免费版足够 MVP 使用）

### 配置

```bash
# .env
OPENWEATHER_API_KEY=xxxxx
OPENWEATHER_LAT=39.9042        # 默认纬度（北京）
OPENWEATHER_LON=116.4074       # 默认经度（北京）
OPENWEATHER_UNITS=metric
```

### 核心接口

```ts
// packages/integrations/src/weather/
getCurrentWeather(lat?: number, lon?: number): Promise<WeatherData>
getForecast(lat?: number, lon?: number): Promise<Forecast>
```

### 返回格式

```ts
type WeatherData = {
  condition: string       // "light rain"
  description: string     // "小雨"
  temperature: number     // 27
  feelsLike: number       // 28
  humidity: number        // 75
  icon: string            // "10d"
}
```

### 注意事项

- 免费版 API 有调用频率限制（60次/分钟）
- 建议每 15-30 分钟缓存一次天气数据
- 天气获取失败时优雅降级，不影响播报和播放

---

## 6. UPnP（设备投放）

### 概述

UPnP 用于将音频推送到局域网内的音响设备。

### 依赖

项目使用 `node-ssdp` + `upnp-mediarenderer-client` 实现：

```bash
pnpm --filter @claudio/integrations add node-ssdp upnp-mediarenderer-client
```

### 核心接口

```ts
// packages/integrations/src/upnp/
discoverDevices(): Promise<UPnPDevice[]>
castToDevice(deviceId: string, audioUrl: string): Promise<void>
stopCast(): Promise<void>
```

### 配置

```bash
# .env
UPNP_ENABLED=false              # MVP 阶段默认关闭
```

### 注意事项

- MVP 阶段设备投放为可选项，非必需
- 需要设备和服务器在同一局域网
- 不同品牌设备 UPnP 兼容性有差异

---

## Integration Health Check

### 检查脚本

```bash
# 检查所有集成状态
curl http://localhost:8080/api/health

# 返回示例
{
  "ok": true,
  "integrations": {
    "claude": "ok",
    "netease": "ok",
    "fishAudio": "ok",
    "feishu": "ok",
    "weather": "ok",
    "upnp": "disabled"
  }
}
```

### 降级策略

| 服务 | 不可用时行为 |
|------|------------|
| Claude | **阻断** — 系统无法运行 |
| Netease | 无法搜索和播放新歌，fallback 到已缓存歌单 |
| Fish Audio | 仅保留文本播报，不生成语音 |
| 飞书 | 忽略日历上下文，仅用时间段判断 |
| Weather | 忽略天气上下文，仅用时间段判断 |
| UPnP | 不影响，本地播放正常 |

---

## Environment Variables Checklist

```bash
# === 必需 ===
ANTHROPIC_API_KEY=              # Claude API Key（必须）
PORT=8080                       # 服务端口

# === TTS ===
FISH_AUDIO_API_KEY=             # Fish Audio Key
FISH_AUDIO_VOICE_ID=            # 音色 ID

# === 音乐 ===
NETEASE_API_BASE=http://localhost:3000

# === 环境感知（可选） ===
FEISHU_APP_ID=                  # 飞书 App ID
FEISHU_APP_SECRET=              # 飞书 App Secret
OPENWEATHER_API_KEY=            # OpenWeather Key
OPENWEATHER_LAT=39.9042
OPENWEATHER_LON=116.4074

# === 设备 ===
UPNP_ENABLED=false

# === 调试 ===
DEBUG=claudio:*
```

---

## Related Documents

- [开发指南](./development.md) — 本地启动流程
- [架构说明](./architecture.md) — 各集成在系统中的位置
- [接口规范](./api-spec.md) — API 设计

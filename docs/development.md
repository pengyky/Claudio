# Claudio Development Guide

## Overview

本文档描述 Claudio 项目的开发环境搭建、工程结构、启动流程和日常开发工作流。

---

## Prerequisites

### 运行环境

- **Node.js** >= 20.x（推荐使用 `fnm` 或 `nvm` 管理版本）
- **pnpm** >= 9.x（项目使用 pnpm workspace 管理 monorepo）
- **Git** 用于版本管理

### 外部服务账号

以下服务需要提前申请 API Key 或账号：

| 服务 | 用途 | 获取地址 |
|------|------|----------|
| Claude API | 大模型决策 | https://console.anthropic.com |
| NeteaseCloudMusicApi | 音乐搜索与播放 | 本地部署，无需 Key |
| Fish Audio | TTS 语音合成 | https://fish.audio |
| 飞书开放平台 | 日历读取 | https://open.feishu.cn |
| OpenWeather | 天气信息 | https://openweathermap.org |

> 详细配置见 [integration-setup.md](./integration-setup.md)

---

## Project Structure

```
claudio/
├─ apps/
│  ├─ web/                # 前端 PWA 播放器
│  │  ├─ src/
│  │  │  ├─ components/   # UI 组件
│  │  │  ├─ hooks/        # React Hooks
│  │  │  ├─ pages/        # 页面路由
│  │  │  ├─ services/     # API 调用与 WebSocket
│  │  │  ├─ stores/       # 前端状态管理
│  │  │  └─ styles/       # 样式文件
│  │  ├─ public/          # 静态资源
│  │  └─ package.json
│  │
│  └─ server/             # 本地 Node.js 服务
│     ├─ src/
│     │  ├─ routes/       # HTTP 路由
│     │  ├─ ws/           # WebSocket 处理
│     │  ├─ orchestrator/ # 核心编排器
│     │  ├─ scheduler/    # 定时调度
│     │  └─ middleware/   # 中间件
│     └─ package.json
│
├─ packages/
│  ├─ core/               # 核心业务逻辑
│  │  ├─ src/
│  │  │  ├─ intent-router.ts
│  │  │  ├─ context-builder.ts
│  │  │  ├─ claude-adapter.ts
│  │  │  └─ action-parser.ts
│  │  └─ package.json
│  │
│  ├─ integrations/       # 第三方服务封装
│  │  ├─ src/
│  │  │  ├─ claude/
│  │  │  ├─ netease/
│  │  │  ├─ fish-audio/
│  │  │  ├─ feishu/
│  │  │  ├─ weather/
│  │  │  └─ upnp/
│  │  └─ package.json
│  │
│  ├─ prompts/            # Prompt 模板与片段
│  │  ├─ dj-persona.md
│  │  ├─ style-rules.md
│  │  ├─ transition-rules.md
│  │  ├─ output-contract.md
│  │  ├─ time-slots/
│  │  └─ fallback/
│  │
│  ├─ state/              # 状态管理
│  │  ├─ src/
│  │  │  ├─ store.ts
│  │  │  ├─ messages.ts
│  │  │  ├─ plays.ts
│  │  │  ├─ prefs.ts
│  │  │  └─ plan.ts
│  │  └─ package.json
│  │
│  ├─ shared/             # 共享类型与工具
│  │  ├─ src/
│  │  │  ├─ types/
│  │  │  └─ utils/
│  │  └─ package.json
│  │
│  └─ user-data/          # 用户语料模板
│     ├─ taste.md
│     ├─ routines.md
│     ├─ playlists.json
│     └─ mood-rules.md
│
├─ public/                # 构建产物
├─ cache/                 # 运行时缓存（TTS、音乐直链等）
├─ data/                  # 持久化数据
├─ docs/                  # 项目文档
├─ Design sketch/         # 设计稿与架构图
├─ package.json           # 根 workspace 配置
├─ pnpm-workspace.yaml
└─ .env.example           # 环境变量模板
```

---

## Quick Start

### 1. 克隆并安装依赖

```bash
git clone <repo-url> claudio
cd claudio
pnpm install
```

### 2. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env`，填入必要的 API Key：

```bash
# Claude API
ANTHROPIC_API_KEY=sk-ant-xxx

# Fish Audio
FISH_AUDIO_API_KEY=xxx

# 飞书
FEISHU_APP_ID=xxx
FEISHU_APP_SECRET=xxx

# OpenWeather
OPENWEATHER_API_KEY=xxx

# Server
PORT=8080
HOST=localhost
```

### 3. 准备用户语料

在 `packages/user-data/` 下编辑以下文件，填入个人偏好：

- `taste.md` — 音乐口味
- `routines.md` — 作息时间
- `playlists.json` — 常用歌单
- `mood-rules.md` — 场景规则

### 4. 启动开发环境

```bash
# 同时启动前端和后端
pnpm dev

# 或分别启动
pnpm --filter @claudio/server dev
pnpm --filter @claudio/web dev
```

### 5. 打开播放器

```
http://localhost:5173
```

---

## Development Workflow

### 分支策略

- `main` — 稳定分支，保持可运行
- `feature/<name>` — 功能分支
- `fix/<name>` — 修复分支

### 代码规范

- TypeScript strict mode
- ESLint + Prettier 统一格式
- 提交前运行 `pnpm lint && pnpm typecheck`

### Package 脚本

| 命令 | 说明 |
|------|------|
| `pnpm dev` | 启动全部开发服务 |
| `pnpm build` | 构建全部包 |
| `pnpm lint` | 代码检查 |
| `pnpm typecheck` | 类型检查 |
| `pnpm test` | 运行测试 |

### 调试

- 后端日志通过 `DEBUG=claudio:*` 环境变量控制
- Claude API 调用日志：`DEBUG=claudio:claude`
- Scheduler 日志：`DEBUG=claudio:scheduler`
- WebSocket 通过浏览器 DevTools → Network → WS 面板查看

### 调试接口

```bash
# 手动触发调度节点
curl -X POST http://localhost:8080/api/scheduler/trigger

# 查看当前状态
curl http://localhost:8080/api/now

# 查看今日计划
curl http://localhost:8080/api/plan/today
```

---

## Testing

### 单元测试

```bash
pnpm test
```

### 手动测试 Checklist

MVP 阶段建议按以下顺序手动验证：

- [ ] 前端页面正常加载
- [ ] `POST /api/chat` 返回结构化动作
- [ ] 音乐搜索返回结果
- [ ] 音乐直链可播放
- [ ] TTS 返回音频 URL
- [ ] WebSocket 连接正常
- [ ] 状态持久化正常
- [ ] Scheduler 定时触发正常

---

## Troubleshooting

### Claude API 返回 401

检查 `.env` 中 `ANTHROPIC_API_KEY` 是否正确，是否已过期。

### 音乐播放失败

1. 确认 NeteaseCloudMusicApi 服务已启动
2. 检查音乐直链是否过期（需要重新获取）
3. 查看 `cache/` 目录是否有缓存冲突

### TTS 超时

1. 检查 Fish Audio API Key
2. 对固定文案开启预生成缓存
3. 查看 TTS 服务是否有限流

### WebSocket 断连

1. 检查前端是否正确处理重连
2. 确认服务端 WebSocket 路由未被中间件拦截

---

## Related Documents

- [架构说明](./architecture.md)
- [接口规范](./api-spec.md)
- [MVP 计划](./mvp-plan.md)
- [集成配置](./integration-setup.md)
- [数据模型](./data-model.md)

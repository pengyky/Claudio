# Claudio 项目评估

> 评估日期：2026-07-03
> 评估人：Claude Code

---

## 一、项目定位

Claudio 是一个**本地运行的个人 AI 电台系统**，以播放器为交互入口、本地 Node.js 服务为控制中枢、Claude 为决策核心，接入音乐、语音、天气、日历和设备投放等能力，生成带有连续感的个性化听歌体验。

**核心命题**：不是"如何播放一首歌"，而是"如何在特定时间、特定情境下，为特定用户编排一段自然的听歌体验"。

---

## 二、项目当前状态

| 项目 | 内容 |
|------|------|
| 所处阶段 | **设计文档完成，代码尚未实现** |
| 许可证 | MIT (pengyky) |
| 代码量 | 0（仅文档） |
| Git | 单分支 `main`，3 个初始提交，无历史开发记录 |

**已完成的文档（10 份）：**

| 文档 | 覆盖内容 |
|------|----------|
| `README.md` | 项目介绍、核心能力、架构概览、接口草案、目录结构 |
| `docs/architecture.md` | 4 层架构、设计原则、3 种执行流、状态管理、事件流模型 |
| `docs/data-model.md` | 全部 TypeScript 类型定义、状态存储 Schema、持久化策略、状态转换图 |
| `docs/api-spec.md` | 9 个 HTTP 端点、WebSocket 事件格式、Action 契约、响应信封 |
| `docs/frontend-spec.md` | 页面架构、组件树、交互模式、Design Tokens、响应式断点、PWA 策略、动画规范 |
| `docs/prompt-design.md` | 6 层 prompt 分層组装、Persona/Style/Contract/Knowledge/Environment/Turn |
| `docs/scheduler-rules.md` | 4 类触发类型、优先级、默认规则、Guardrails、Claude 边界、失败处理 |
| `docs/development.md` | 环境要求、目录结构、Quick Start、工作流、调试、Troubleshooting |
| `docs/integration-setup.md` | 6 个外部服务的申请/配置/注意事项、降级策略、环境变量清单 |
| `docs/glossary.md` | 统一术语定义（31 个术语） |
| `docs/mvp-plan.md` | 6 个阶段、In/Out of Scope、成功标准、风险、DoD |

**设计稿（2 份）：**

| 文件 | 内容 |
|------|------|
| `Design sketch/Claudio.png` | UI 视觉设计稿 |
| `Design sketch/结构.png` | 系统架构图 |

---

## 三、复杂度评估（按模块）

| 模块 | 复杂度 | 估算工作量 | 理由 |
|------|--------|-----------|------|
| 工程骨架 (monorepo) | ⭐ 低 | 1-2 h | 标准 pnpm workspace，一次性搭建 |
| Claude 集成 + Prompt 工程 | ⭐⭐⭐ 中高 | 3-5 h | 核心难点：分層 prompt 组装、结构化输出稳定性、降级策略 |
| 音乐搜索与播放 | ⭐⭐ 中 | 2-3 h | 依赖 NetaeseCloudMusicApi 第三方服务，直链过期需处理 |
| TTS 管线 | ⭐ 低 | 1-2 h | Fish Audio API 调用 + 缓存，逻辑直白 |
| 前端 PWA 播放器 | ⭐⭐ 中 | 3-4 h | 音频播放、WebSocket 实时流、PWA 缓存策略 |
| Scheduler | ⭐⭐ 中 | 1-2 h | 逻辑不深但需处理节律/冷却/交互锁等 guardrails |
| 状态管理与持久化 | ⭐ 低 | 1-2 h | JSON 文件读写 + 批处理 flush |
| 天气/日历/UPnP | ⭐ 低 | 各 0.5-1 h | 可选集成，API 封装即可 |

**综合判定：中等等级复杂度**

```
工程骨架     ██░░░░░░░░  20%
核心编排     ████████░░  80%  ← 真正复杂度所在
集成层       ██████░░░░  60%
前端         █████░░░░░  50%
调度器       █████░░░░░  50%
```

### 复杂度来源（按重要性排序）

1. **Prompt 工程与模型输出稳定性** — 最难的部分，需要反复调优才能让 Claude 稳定输出规范的结构化 Action
2. **多外部服务编排** — 每个服务都可能出问题（限流/超时/过期/降级），需要系统级容错设计
3. **体验细节** — 播报→音乐→TTS 之间的衔接节奏、冷却时间的体感、主动 vs 被动模式的切换

### 对比参照

相比 [Astro Sylas](https://github.com/pengyky/astro-sylas)（静态站点生成），Claudio：
- **业务逻辑更复杂**（多服务编排 vs 页面渲染）
- **前端更简单**（单页面应用 vs 多页站点）
- **运行态要求更高**（需要常驻服务 vs 纯静态部署）

---

## 四、MVP 路径

### MVP 成功标准

1. ✅ 用户在本地打开播放器页面
2. ✅ 用户可以输入一句话请求播报或放歌
3. ✅ Claudio 返回结构化动作
4. ✅ 系统完成搜歌和播放
5. ✅ 播报文本转成语音
6. ✅ 前端实时看到状态变化
7. ✅ 系统记录播放历史和消息历史

### 建议推进顺序

```
Phase 1: 工程骨架         →  1-2 h    基础
Phase 2: 基础聊天         →  3-5 h    ← 关键验证点
Phase 3: 音乐播放         →  2-3 h    ← 关键验证点
Phase 4: TTS 管线         →  1-2 h
Phase 5: 状态与流         →  2-3 h
Phase 6: Scheduler        →  1-2 h
────────────────────────────────
合计                      → 10-17 h （2-3 个开发日）
```

### 建议验证路径

```
写 user-data → 封装 Claude API → 验证 Action 输出 → 接网易云 → 接 TTS → 再建前端
```

先跑通核心链路（Prompt → Action → 音乐 → 语音），再搭建前端壳，避免返工。

---

## 五、代码之外的必要条件

### 5.1 外部服务账号

| 服务 | 用途 | 必需性 | 获取方式 | 费用 |
|------|------|--------|----------|------|
| **Claude API Key** | 大模型决策核心 | ✅ **必需** | console.anthropic.com 注册 | 💰 按量付费 |
| **Fish Audio API Key** | TTS 语音合成 | ✅ 推荐 | fish.audio 注册 | 💰 有免费额度 |
| **NeteaseCloudMusicApi** | 音乐搜索/播放 | ✅ **必需** | GitHub 开源项目本地部署 | 🆓 免费 |
| **OpenWeather API Key** | 天气感知 | ❌ 可选 | openweathermap.org 注册 | 🆓 免费版够用 |
| **飞书开放平台** | 日历感知 | ❌ 可选 | 需创建企业自建应用 | 🆓 免费 |

> **最低启动门槛**：Claude API Key + NeteaseCloudMusicApi 本地部署

### 5.2 用户语料文件（需本人填写）

这些文件决定 Claudio 的个性化程度，无法自动生成：

| 文件 | 内容 | 预计耗时 |
|------|------|---------|
| `packages/user-data/taste.md` | 音乐口味：喜欢的风格、歌手、年代、避雷的类型 | 20-30 min |
| `packages/user-data/routines.md` | 作息节律：几点起床/工作/休息/睡觉 | 10 min |
| `packages/user-data/playlists.json` | 常用歌单列表及链接 | 15 min |
| `packages/user-data/mood-rules.md` | 场景→风格映射：下雨天想听什么、工作时听什么 | 15 min |

### 5.3 本地环境

| 依赖 | 版本要求 | 用途 |
|------|---------|------|
| Node.js | >= 20.x | 本地服务运行时 |
| pnpm | >= 9.x | monorepo 构建 |
| 网络可达 | api.anthropic.com + api.fish.audio | 外部服务调用 |
| NeteaseCloudMusicApi | 最新版 | 本地部署的音乐 API 服务 |
| 音箱/耳机 | — | 听歌 |

### 5.4 时间

- **MVP 总耗时**：约 10-17 小时（2-3 个开发日）
- **核心链路验证**：约 3-5 小时即可完成 Prompt → Action 链路验证
- **完整可演示版本**：约 1 周（每天 2-3 小时）

---

## 六、风险与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 模型输出不稳定 | 前端解析失败 | 强制结构化输出（tool use）、后端做解析和兜底 |
| 音乐直链不稳定 | 播放中断 | 本地缓存直链、失败时 fallback 到歌单池 |
| TTS 延迟过高 | 用户体验差 | 固定文案预生成、文本 hash 缓存 |
| 状态设计过早复杂化 | 维护负担 | MVP 只保留 messages / plays / prefs / nowPlaying |
| 网易云 API 被风控 | 搜索播放不可用 | 加入请求间隔、准备本地音乐文件作为 fallback |

---

## 七、总结

Claudio 是一个**文档完备、设计成熟但待实现**的个人 AI 电台项目。

- **复杂度中等**，主要难度在 Prompt 工程和多服务编排
- **代码工作量约 10-17 小时**达到 MVP，适合分 2-3 个开发日完成
- **代码之外最关键的准备工作**是：Claude API Key + 网易云音乐 API 本地部署 + 用户语料文件（需亲自填写）
- 建议**先跑通核心链路（Prompt → Action → 音乐）**，再搭建前端壳

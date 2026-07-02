# Claudio Scheduler Rules

## Overview

Scheduler 是 Claudio 主动性的来源。

它负责在没有用户显式输入的情况下，根据时间、节律和环境自动触发一轮 Claudio turn，让系统从“能响应”进化为“会主动陪伴”。

---

## Design Goals

scheduler 设计应满足以下目标：

1. 触发有节律，不扰民
2. 主动播报应该短而准
3. 结合时间、天气和日历
4. 避免与当前播放冲突
5. 允许用户显式开关和调节频率

---

## Scheduler Responsibilities

scheduler 负责：
- 注册固定时段任务
- 执行整点或周期检查
- 响应日历事件钩子
- 生成计划性广播任务
- 把触发事件交给 orchestrator
- 记录触发结果和执行状态

scheduler 不负责：
- 直接写播报文案
- 直接做音乐推荐
- 直接控制前端展示

这些动作应由 orchestrator 和 Claude 完成。

---

## Trigger Types

建议把触发分成 4 类。

### 1. Fixed Time Trigger
固定时点触发，例如：
- `07:00` 早安开场
- `09:00` 工作模式切换
- `22:30` 晚间收束

### 2. Interval Check Trigger
周期性检查，例如：
- 每小时检查一次是否需要提醒或换气氛

### 3. Calendar Hook Trigger
基于日历事件触发，例如：
- 重要会议前 15 分钟
- 下班前 30 分钟

### 4. State-aware Trigger
基于当前状态触发，例如：
- 很久没有播放内容
- 当前歌曲结束后队列为空
- 设备从空闲切到活动状态

---

## Trigger Priorities

当多个触发同时出现时，建议按优先级处理：

1. 用户显式请求
2. 高优先级日历事件
3. 固定时段触发
4. 状态感知触发
5. 周期检查触发

原则：
- 用户输入永远压过主动触发
- 主动触发不要抢占正在进行的交互

---

## Default Time Slots

建议默认定义以下时段：

### Morning
- `06:30 - 09:00`
- 适合轻量开场、低刺激内容

### Workday
- `09:00 - 18:00`
- 适合更短播报、低打扰切换

### Evening
- `18:00 - 23:00`
- 允许更明显的情绪过渡和放松感

### Late Night
- `23:00 - 02:00`
- 播报更少、氛围更稳

这些时间段不应硬编码死，应允许用户配置覆盖。

---

## Suggested Default Rules

以下是适合 MVP 的默认规则。

### Rule 1: Morning Open
- 时间：`07:00`
- 条件：
  - 主动播报开关开启
  - 当前未在通话或高干扰模式
- 行为：
  - 生成一段早安播报
  - 选择一首适合清晨的歌

### Rule 2: Workday Start
- 时间：`09:00`
- 条件：
  - 当天不是休息模式
  - 日历中存在工作相关安排，或 routines 表示进入工作时段
- 行为：
  - 切换到更稳定、更低打扰的内容风格

### Rule 3: Hourly Soft Check
- 时间：每小时一次
- 条件：
  - 当前 45 分钟内没有主动播报
  - 当前没有用户正在交互
- 行为：
  - 只判断是否需要动作
  - 大多数情况下不播报
  - 仅在合适时轻量插入一句或一首歌

### Rule 4: Evening Wind-down
- 时间：`21:30` 或 `22:00`
- 条件：
  - 当前仍处于活跃播放状态
- 行为：
  - 转入更松、更柔和的风格

---

## Trigger Guardrails

为了避免打扰，scheduler 必须具备以下约束。

### Cooldown
同类主动播报之间要有冷却时间。

建议：
- 强播报类事件：至少间隔 60 分钟
- 轻提示类事件：至少间隔 20 分钟

### Quiet Hours
安静时段默认减少主动触发。

建议：
- `23:30 - 07:00`
- 除非用户明确开启夜间模式，否则只保留极少量事件

### Interaction Lock
如果用户正在输入、正在聊天流中，或刚刚手动控制播放，主动事件应暂缓。

建议窗口：
- 用户手动操作后 10 到 15 分钟内不触发主动播报

### Playback Guard
如果当前歌曲刚开始，避免立即插入新的主动播报。

建议：
- 歌曲开始后前 60 到 90 秒不打断

---

## Trigger Context

scheduler 触发时应生成统一的事件上下文，再交给 orchestrator。

建议结构：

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

这能保证 scheduler 只负责“为什么触发”，不负责“怎么说怎么播”。

---

## Evaluation Logic

建议 scheduler 每次执行按以下顺序判断：

1. 是否全局开启主动模式
2. 当前是否处于 quiet hours
3. 当前是否仍在 cooldown 中
4. 当前是否有用户交互锁
5. 当前是否已在播放关键内容
6. 是否满足该规则的额外条件
7. 满足后再生成 scheduler event

---

## Suggested Persistence

建议在状态层记录以下 scheduler 信息：

- `lastTriggeredAt`
- `lastTriggerType`
- `lastBroadcastAt`
- `cooldownUntil`
- `todayPlan`
- `completedPlanItems`
- `skippedPlanItems`

这样可以避免重启后丢失节律状态。

---

## Example Daily Plan

建议把 scheduler 的结果落成一份当天计划，例如：

```json
{
  "date": "2026-07-02",
  "items": [
    {
      "id": "morning_open",
      "time": "07:00",
      "label": "早安开场",
      "status": "done"
    },
    {
      "id": "workday_start",
      "time": "09:00",
      "label": "工作模式切换",
      "status": "pending"
    }
  ]
}
```

这个结构既能给前端展示，也能作为调试依据。

---

## Scheduler and Claude Boundary

需要明确边界：

### scheduler 负责
- 决定何时触发
- 决定触发类型
- 注入触发原因和时间段

### Claude 负责
- 决定说什么
- 决定播什么
- 决定如何衔接

### player / tts 负责
- 真正执行播放和语音输出

这个边界很重要，否则 scheduler 会变成第二套业务引擎。

---

## Debugging Hooks

建议提供调试能力：

- `POST /api/scheduler/trigger`
- `GET /api/plan/today`
- `GET /api/scheduler/status`

建议状态接口至少返回：
- 当前是否启用
- 当前 cooldown
- 下一个触发点
- 最近一次触发记录

---

## Failure Handling

### Claude 失败
- 标记该次任务失败
- 不要反复立即重试
- 延后到下一次自然触发

### TTS 失败
- 可以只保留文本播报

### Music Resolve 失败
- 尝试 fallback 到歌单
- 若仍失败，则只播报不放歌

### Calendar / Weather 失败
- 忽略该上下文继续执行

---

## User Controls

建议给用户暴露以下控制项：

- 开启 / 关闭主动播报
- 设置 quiet hours
- 设置早晨 / 工作 / 晚间能量级别
- 设置主动播报频率
- 设置默认输出设备

这些设置应写入 `prefs`，由 scheduler 每次执行时读取。

---

## MVP Recommendation

MVP 阶段不要做太复杂的 scheduler。

建议只实现：
- `07:00` 早安开场
- `09:00` 工作模式切换
- 每小时 soft check
- 手动调试触发接口

先验证：
- 主动触发链路能跑通
- 不会明显打扰用户
- 触发后的播报和播放足够自然

---

## Summary

Claudio 的 scheduler 不应被设计成一个复杂的自动化平台，而应是一个克制的、节律驱动的触发器。

它的职责很清晰：
- 在合适的时候发起 turn
- 提供触发原因和时间上下文
- 把“说什么、播什么”交给核心编排和模型

只要这个边界守住，scheduler 就能持续演进而不失控。

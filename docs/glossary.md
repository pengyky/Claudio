# Claudio Glossary

## Overview

本文档统一 Claudio 项目中的核心术语，避免在产品、前端、后端、模型和文档中出现同词异义或多词同义的问题。

## Product Terms

## Claudio
项目名称，指整个个人 AI 电台系统。

## AI Radio
对 Claudio 的产品抽象描述，强调它不是普通播放器，而是具备情境理解、个性化播报和自动选歌能力的系统。

## AI DJ
Claudio 的人格化角色定义，指它在体验层面表现出的“像 DJ 一样播报和串联内容”的能力。

## Player
播放器界面，通常指前端主页面中与歌曲播放、当前播报、切歌、队列和歌词相关的交互区域。

## Broadcast
播报，指 Claudio 输出给用户的一段口语化内容。

## Segment
节目片段，通常包含一段播报、一首歌和一段衔接说明。

## Session
会话，指 Claudio 与用户在一段连续时间里的交互上下文。

## Turn
回合，指系统处理一次输入或一次触发事件的完整执行周期。

## Core System Terms

## Local Server
本地 `Node.js` 服务，是 Claudio 的应用中枢。

## Orchestrator
编排器，负责把一个 turn 串起来：
1. 接收触发
2. 判断意图
3. 组装上下文
4. 调用模型
5. 解析动作
6. 执行动作
7. 更新状态
8. 推送结果

## Intent Router
意图路由器，负责判断当前请求属于聊天、放歌、切歌、推荐或定时播报等哪一类。

## Context Builder
上下文构造器，负责把当前 turn 所需的信息组装为模型可消费的上下文。

## Scheduler
调度器，负责按时间或事件主动触发 Claudio。

## Player Service
播放服务，负责搜歌、取直链、队列管理、播放控制和切歌。

## TTS Pipeline
语音合成管线，负责把 Claudio 的播报文本变成可播放的音频内容。

## Integration
第三方接入模块，例如 Claude、网易云、Fish Audio、Feishu、Weather API、UPnP。

## AI / Model Terms

## Claude
项目中的大模型能力来源，负责理解上下文、生成播报内容和输出结构化动作。

## Persona
人格设定，指 Claudio 的说话风格、表达方式和情绪调性。

## Prompt
提示词，给模型的指令文本。

## System Prompt
系统提示词，用于定义 Claudio 的身份、目标、表达方式和输出边界。

## Action
模型输出的结构化执行结果。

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

## Say
播报动作，表示 Claudio 需要说一段话。

## Play
播放动作，表示 Claudio 需要播放一首歌。

## Reason
推荐理由，表示 Claudio 为什么选择这首歌或这段内容。

## Segue
衔接语，指播报和歌曲之间、歌曲和歌曲之间的过渡内容。

## Data Terms

## User Knowledge
用户知识，指 Claudio 对用户的长期已知信息集合。

## Taste
口味，描述用户长期稳定的音乐偏好，通常落在 `taste.md`。

## Routines
作息，描述用户一天中的时间节律和典型场景，通常落在 `routines.md`。

## Mood Rules
情绪规则，定义在不同情绪、天气或场景下的内容策略，通常落在 `mood-rules.md`。

## Playlist
歌单，指项目内保存的一组可直接引用的歌曲集合，通常落在 `playlists.json`。

## Memory
记忆，指 Claudio 在多个 turn 之间保留的状态信息。

## State
状态，指系统当前需要持久化或共享的运行信息。

## Now Playing
当前播放状态，表示系统此刻正在播放的歌曲及其附带信息。

## Interface Terms

## HTTP API
同步请求接口，用于聊天、取状态、手动播放、切歌和计划查询。

## WebSocket Stream
实时事件流，用于推送流式文本、当前歌曲变化、TTS 完成和调度事件。

## Stream Event
通过 WebSocket 推送给前端的一条标准消息。

## Environment Terms

## Environment Context
环境上下文，指当前时间、天气、日历、节假日和设备状态等外部信息。

## Calendar Context
从飞书或其他日历系统中读取的当日事件摘要。

## Weather Context
当前天气、温度、体感、降雨等信息。

## Time Slot
用于调整语气、播报密度和音乐能量水平的时间区间。

## Device Cast
把歌曲或音频推送到家庭音响或其他外部设备进行播放。

## Engineering Terms

## Cache
缓存，用于减少重复请求和重复生成。

## Fallback
兜底策略，当外部依赖不可用时退回到可继续工作的次优路径。

## Contract
系统不同模块之间约定的数据结构和调用方式。

## MVP
最小可行版本，重点是跑通输入、理解、播报、放歌和状态同步主链路。

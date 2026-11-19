# 个人成长指数 · 项目 Wiki

个人成长指数把日常对话变成可回看的记录和目标。模型提取结构化信息，浏览器按固定规则计算指数。点开周 K，可以追溯每次变化的原因。

## 从哪开始

| 入口 | 可以做什么 |
| --- | --- |
| 行情 | 看总指数和周 K，发消息录入，点 K 线看计算明细。 |
| 目标中心 | 同时查看未完成与已完成的目标，打开详情并处理任务。 |
| 成长记录 | 按日期回看行为、情绪、休息和任务完成，处理待确认记录，查看本周复盘。 |

试一句「今天有点焦虑，但还是去跑了五公里」。去成长记录核对两条记录，再点周 K 查看贡献。情绪留痕，行为按规则计分。任务完成只记一次增益。

## 队友上手

使用 Node.js 22.13 或更高的 22.x 版本。克隆仓库后执行：

```sh
cd p0-delivery
npm ci
npm run build
npm start
```

打开 [本地预览](http://127.0.0.1:8123/)，默认使用 Mock。改 Vue 页面时保持本地服务运行，另开终端执行 `npm run dev`。完整的文件导航、测试与发版说明见 [主线 README](https://github.com/Han-B1ng/per-agent/blob/main/README.md)。

## 系统结构

- **Vue 页面**在 `p0-delivery/frontend/`，负责行情、对话、目标中心与成长记录。
- **浏览器账本与引擎**在 `p0-delivery/web/`，管理本机记录、待确认状态和可复算的周 K。
- **抽取服务**在线上走 Qoder Sites Function 和 Cloud Agents，本地走 Node 和 Mock。发送对话时，当前消息和必要上下文会传给模型服务。
- **周复盘**在 `p0-delivery/weekly-review/`，从同一份账本和引擎结果生成。

## 当前协作

从 [main](https://github.com/Han-B1ng/per-agent/tree/main) 开始。新一轮 UI 逐页确认，以之后的 Penpot 画板与交互说明为准。改动通过 PR 提交，并附实际验证结果。计分和确认规则见 [算法规格](https://github.com/Han-B1ng/per-agent/blob/main/docs/design/agent-engine-spec-v0.1.md) 与 [决策记录](https://github.com/Han-B1ng/per-agent/blob/main/docs/decisions/decision-log.md)。

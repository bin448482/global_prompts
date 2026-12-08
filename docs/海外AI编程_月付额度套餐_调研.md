# 海外 AI 编程月付额度套餐调研

> 调研时间：2026 年 12 月 8 日  
> 目标：寻找类似 OpenCode Go、Command Code GOAT 的固定月费 AI 编程模型额度套餐。

## 结论摘要

目前可作为候选继续核实的低价套餐有 **Command Code GOAT（约 $10/月）**、**Freebuff Starter（搜索结果称约 $8/月）** 和 **RunPass Lite（搜索结果称约 $10/月）**。另有 OpenCode Go（$10/月）作为参照。

服务的额度单位、模型范围、工具兼容性和订阅价格可能变化。尤其是 Freebuff、RunPass 的额度能否直接用于 OpenCode，本次没有从官方套餐说明中确认，不应仅凭搜索摘要认定兼容。

## 套餐对比

| 服务/套餐 | 搜索到的参考价格 | 额度或使用方式 | OpenCode 兼容性 | 核实情况 |
|---|---:|---|---|---|
| Command Code GOAT | 约 $10/月 | 搜索摘要称多模型共享额度，曾出现“最高约 $100 月使用额度”的描述；实际额度会受模型与用量影响 | 未确认能否作为 OpenCode 的外部 API 提供方；Command Code 本身是独立编程工具 | 已找到 [官网](https://commandcode.ai/)，但官网当前页面主要介绍 Command Code 产品；GOAT 套餐与额度应以实际套餐页为准 |
| Freebuff Starter | 搜索结果称约 $8/月 | 搜索摘要称有每日刷新额度及更多模型 | 未确认能否将订阅额度接入 OpenCode | 当前信息来自搜索摘要，须核对官网套餐说明、接入方式和地区可用性 |
| RunPass Lite | 搜索结果称约 $10/月 | 搜索结果出现请求数/时间窗口限制及 Qwen 模型信息 | 未确认能否接入 OpenCode | 当前信息来自搜索摘要，须核对官网套餐说明与限制 |
| OpenCode Go | $10/月 | OpenCode 提供的模型套餐 | 适用于 OpenCode；其他工具的支持范围以官方说明为准 | 搜索结果显示有 Go Plus（$40/月）高用量档；详情见 [官网搜索入口](https://www.google.com/search?q=site%3Aopencode.ai+Go+subscription+pricing+OpenCode+Go) |
| Kilo Pass | $19/月起 | Kilo Code 的月度额度订阅 | 主要面向 Kilo 自家工具；并非已确认可直接用于 OpenCode 的通用额度 | 价格高于约 $10 档，可参考 [Kilo 定价页](https://kilo.ai/pricing) |
| APIClaw | $19/月起（搜索摘要） | 搜索结果称以每日请求配额限制，提供兼容 OpenAI 的接口 | 若套餐实际提供兼容接口，理论上可由支持自定义 endpoint 的客户端接入；需核对官方文档 | 请求额度不等同于固定 token 池，作为相近方案列出 |

## 选购时需要确认

1. 套餐是否允许在第三方客户端使用，还是只能在服务自带的 IDE/CLI 中使用。
2. 是否提供 API Key、Base URL 和兼容协议；若要接 OpenCode，需确认 OpenCode 支持相应的提供方配置。
3. 额度究竟按 token、请求数、时间窗口、模型倍率还是共享余额计算。
4. 是否存在 5 小时、每日、每周或月度上限，以及额度是否结转。
5. 目标模型是否包含在套餐中，模型切换是否消耗不同倍率额度。
6. 价格是否为月付原价，是否有首月优惠、年付折扣、地区限制或额外费用。

## 来源与可信度说明

- [Command Code 官网](https://commandcode.ai/)：产品官网；本次页面可见 Command Code 产品介绍，但未能从页面内容确认 GOAT 套餐的完整当前权益。
- [Kilo Code 定价页](https://kilo.ai/pricing)：Kilo 产品定价入口。
- OpenCode、Freebuff、RunPass、APIClaw 的价格和额度信息，本次部分来自搜索引擎摘要；摘要可能过期或不完整。订阅前应以服务商当前套餐页和文档为准。

## 本次调研的范围边界

本文关注固定月费、含模型调用额度、面向 AI 编程使用的服务。普通按量付费 API、纯编辑器订阅以及模型厂商自有 Coding Plan 不作为主要候选；仅将接近但计费机制不同的 APIClaw、Kilo Pass 列作参考。

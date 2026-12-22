# 04　Lago 用量与对账

**查一笔费用用交易编号，查当期累计用量用账户标识。** Gravitee 订阅决定应用能访问哪个 API，Lago 订阅决定费用计入哪位客户的账期。

## 从调用结果查单笔费用

1. 复制调用响应的 `run_id`。用 `admin` 在[调用记录](http://localhost:18090/#/runs)搜索这个编号。
2. 打开「详情」，核对应用 ID、扣费账户、实际结算和投递状态。核对额度流水时，`reserve-` 和 `settle-` 后面的编号对应同一笔调用。
3. 点「查看 Lago 对账」。平台按交易编号读取 Lago 事件，比较订阅标识、调用标识和结算金额。

![相同交易编号下平台与 Lago 的金额都为 0.01 元](images/guide/5-18-audit.png)

如果尚未投递，先查看投递状态。补发计量事件时应沿用原交易编号，避免重复执行业务请求。

## 查当期用量

在 YQ Dev 复制 `user-` 开头的个人账户标识。登录 [Lago](http://localhost:8091/login)，在 **Customers** 按外部标识找到客户。打开有效订阅，确认 **Subscription external_id** 和套餐代码 `api-cny-v1`。

![套餐代码、订阅标识与 Usage 入口](images/guide/5-21-plan.png)

打开 **Usage → Current usage**，看 `api_cost_cents`。这里每个单位代表人民币 1 分。单次请求的计费数量可能是调用次数或页数，Lago 按已结算金额汇总。

## 解释两处余额

本次演示赠送 1 元，成功调用 1 次，结算 0.01 元。YQ Dev 可用额度立即变为 **0.99 元**。Lago 记录当期使用费 **0.01 元**，钱包仍显示 **1 个积分**。钱包按账期出账抵扣。本次只核对了当期计量，月末出账尚未验证。

![Lago 中 api_cost_cents 的当期计量结果](images/guide/5-22-usage.png)

[下一篇　从创建用户到首次调用与对账](first-call.md)

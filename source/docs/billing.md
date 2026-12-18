# 查看费用与对账

应用在 Gravitee 订阅的是访问资格。客户在 Lago 订阅的是计费方案。一个客户可以为多个应用付费。

## 在 Lago 中查看当期用量

1.  用 admin@api-lab.local 登录 Lago。密码见本机账号窗口。
2.  选择 Customers，打开 Partner A，再打开 Partner A API subscription。
3.  点击 Usage，找到 Settled API cost (cents)。代码为 `api_cost_cents`。

![Lago 当期用量](images/charges.png)

*Settled API cost (cents) 行是本平台的计量。Native APISIX integration 是历史测试项，不计入现行网关。*

## 在 Superset 中按交易核对

1.  双击 outputs 文件夹中的「运营看板与网关试用.command」，按提示登录。
2.  打开「企业 API 运营与对账 · 本地试用」看板。
3.  在「调用明细」的 Search 中搜索 `run_id`。不要使用页面顶部的全站搜索。
4.  核对 cost 与 lago 两列。两列一致表示同一笔费用只记一次。

![按 run_id 搜索的调用明细](images/reconcile.png)

*搜索结果中 cost 与 lago 两列应一致。*

看板的数字是快照。调用次数含验收测试，已结算费用与 Lago 已出账金额口径不同，不能相减当作欠款。

## 为什么还没出现？

网关成功后，业务服务先结算额度，再由后台发送事件给 Lago。报表库每分钟同步。等一轮刷新后再查看。若仍缺失，保留交易编号、时间和客户，交给运维查投递状态。不要重新调用来刷新数据。

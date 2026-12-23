# 06　接入 HTTP 服务和 Agent，验证访问权限与计费

本机已经发布两项服务。**只查看结果**时，用 `user_c` 打开[我的账户](http://localhost:18090/#/account)，搜索 `summary`，展开成功记录。用 `admin` 打开[应用绑定](http://localhost:18090/#/bindings)，搜索「验收」，查看两个应用的归属。

| 服务 | 实际执行端 | 允许调用的应用 | Lago 计价 |
| --- | --- | --- | --- |
| `POST /v1/text-length` | HTTP 服务统计文本长度 | 已订阅的内部应用 | `yq_query`，¥0.01 / 次 |
| `POST /v1/summary` | kagent 调用本机 Qwen2.5 1.5B | 所有有效订阅应用 | `yq_agent`，¥0.05 / 次 |

## 6.1　准备执行端和入口

1. 产品团队部署 HTTP 服务，或在 kagent 创建 Agent 并等待就绪。计费管理员在 [Lago](http://localhost:8091/login) 的 `api-cny-v1` 套餐核对计量指标和标准单价。
2. 管理员在 [Gravitee](http://localhost:18084/) 创建 HTTP 代理。入口填 `/v1/{标识}`，后端填 `http://bridge:8100/v1/{标识}`，启用 **Strip context path**。配置请求头策略，由网关写入 `X-Lab-Application`，移除外部凭据和伪造的身份头。
3. 发布 API Key 计划，暂不启动和发布 API。进入 [YQ Dev → 服务绑定](http://localhost:18090/#/services)，点「新增服务绑定」，选择对应的 Gravitee API。查看现有示例时，直接点「编辑」。

## 6.2　绑定执行目标和计量指标

| 表单项 | 文本长度统计 | 中文摘要 |
| --- | --- | --- |
| 执行目标 | 受信服务地址 `http://yq-service-text:8090` | 已就绪的 `kagent/yq-summary` |
| 后端请求 | `POST /measure`，凭据引用 `measure` | A2A SendMessage |
| 请求字段 | `input → text` | 保留 `input` |
| 用量来源 | 原始响应 `usage.requests`，上限 1 | 按次，用量字段留空 |
| 开放范围 | 仅企业内部应用 | 所有已订阅应用 |
| 超时 | 10 秒 | 90 秒 |

文本服务的响应映射如下。适配层先从原始响应提取用量，再把三个字段返回给应用。

```json
{
  "characters": "length.characters",
  "bytes": "length.utf8_bytes",
  "lines": "length.lines"
}
```

## 6.3　试运行，再发布

在「检查变更」点「检查网关、执行端和单价」。这一步检查网关配置、目标连接或 Agent Card 及 Lago 单价。再使用以下样例点「试运行并验证用量」。

```json
{"input":"新设备通过三轮测试，计划周三交付。"}
```

试运行以独立身份访问真实执行端，会触发模型推理或后端操作。请使用测试数据。平台只记录试运行审计，不扣客户额度，也不投递 Lago 用量。

![HTTP 试运行返回 17 个字符、51 个 UTF-8 字节和 1 行](images/guide/6-text-length.png)

![中文摘要试运行的模型回答、Token 和预估单价](images/guide/6-summary.png)

新绑定由同一操作人在试运行通过后 10 分钟内点「确认生效」。配置、版本或单价变化后重新试运行。回到 Gravitee 部署、启动和发布 API。图中两个 API 已上线，查看时直接关闭面板即可。

## 6.4　用同一用户的两个应用验证权限

两个应用都属于 `user_c`，都已订阅两项服务。新应用默认归为外部应用。运营人员核实归属后，在「应用绑定 → 查看归属」点「确认为内部应用」。应用转让后需重新确认。

| 应用 | 文本长度统计 | 中文摘要 |
| --- | --- | --- |
| YQ 内部应用验收 | 可调用 | 可调用 |
| YQ 外部应用验收 | 拒绝执行 | 可调用 |

![应用持有两条有效订阅，文本长度统计仍仅限内部应用](images/guide/6-external.png)

「仅内部应用」控制执行权限。示例在门户可见，外部应用也能订阅。需要在申请时筛选调用方时，在 Gravitee 配置手动审批，同时核对已有订阅。

## 6.5　核对网关返回和用量

复测时在[开发者门户](http://localhost:18085/applications/mine)选择应用和对应订阅。从 HTTP 客户端向 `http://localhost:18082` 下的目标路径发送 POST。请求体使用第 6.3 节的 JSON，设置 `Content-Type: application/json`、`X-Gravitee-Api-Key` 和 `Idempotency-Key`。每个新请求使用独立编号，成功调用会消耗演示额度。

| 实测操作 | 返回 | 新增预估费用 |
| --- | --- | ---: |
| 不带订阅密钥 | 401 | ¥0.00 |
| 外部应用请求文本长度 | 403，`internal_application_required` | ¥0.00 |
| 内部应用请求文本长度 | 200，17 个字符、51 字节、1 行 | ¥0.01 |
| 外部应用请求摘要 | 200，三轮测试后，新设备计划于周三交付。 | ¥0.05 |
| 两次成功请求各按原幂等键重发 | 200，分别返回原调用编号 | ¥0.00 |
| 同一应用、路径、幂等键，改动文本 | 409，`idempotency_payload_conflict` | ¥0.00 |

![展开个人调用，红框内的编号用于逐笔对账](images/guide/6-activity.png)

运营人员在「账务对账」按编号核对 Lago 事件。

- [文本长度统计](http://localhost:18090/#/check?q=4099fe6c6b87f96c38424a93a391d475) · `4099fe6c6b87f96c38424a93a391d475`，查询 1 次。
- [中文摘要](http://localhost:18090/#/check?q=da1df4bc82b171157651bb9d16fcfaae) · `da1df4bc82b171157651bb9d16fcfaae`，Agent 1 次。模型输入 85、输出 13，合计 98 Token。本服务按次收费。

2026 年 12 月 22 日核对时，首次回显 ¥0.01，加上这两笔 ¥0.06，Lago 当期费用为 **¥0.07**。迁入 Blnk 的期初余额为 **¥0.93**，冻结 ¥0.00。三笔记录均已核对一致。

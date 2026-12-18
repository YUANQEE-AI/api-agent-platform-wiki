# 用预置应用完成第一次调用

单独调用普通接口时，参见[普通 HTTP API 的请求与响应](http-call.md)。以下步骤一次验证三个预置产品。

使用预置外部应用 A 可以直接验证三个产品。每轮全部成功会消耗 **12 美分测试额度**。你可以在窗口里看到每个产品的调用编号。

1. 打开本机项目的 `outputs` 文件夹。
2. 双击「Gravitee平台.command」。
3. 输入 `4` 并回车。脚本用外部应用 A（预置账号 `partner-a` 的应用 `partner-app`）依次发送回显、OCR 和助手三笔调用。
4. 复制助手响应里的 `run_id`，留作查账。

| 结果 | 核对字段 | 测试费用 |
| --- | --- | --- |
| HTTP 回显 | `result.echo` 包含请求内容 | 1 美分 |
| 模拟 OCR | `result.pages` 为 3。`result.synthetic` 为 true。 | 6 美分 |
| 企业规范助手 | 任务完成，工具记录含 `company_policy` | 5 美分 |

## 怎样读返回值

下面是三页 OCR 的返回示例。`units` 表示页数，`price_cents` 表示每页单价，`cost_cents` 表示本次费用。这里的编号可以和报表章节的截图对照。

```json
{
  "run_id": "ee0dbf28f977c0697464bcace02b6a5f",
  "product": "ocr",
  "result": {"pages": 3, "text": "本地 OCR 测试输出", "synthetic": true},
  "usage": {"units": 3, "price_cents": 2, "cost_cents": 6}
}
```

## 怎样验证自己新建的应用

脚本菜单第 4 项固定使用预置应用，不读取任何新应用的配置。新建应用时，请先让管理员完成账户绑定。开发者用新应用的订阅密钥发一次请求，再按调用编号核对归属。

[查看助手调用记录](agent-flow.md) · [核对调用费用](billing.md) · [按错误码排查](troubleshoot.md)

[使用新应用调用普通 HTTP API](http-call.md) · [查看调用时序](integration.md#http-api)

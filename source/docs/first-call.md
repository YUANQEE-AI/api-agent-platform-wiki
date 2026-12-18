# 用预置应用完成第一次调用

使用预置外部应用 A 可以直接验证三个产品。每轮全部成功会消耗 **12 美分测试额度**。你可以在窗口里看到每个产品的调用编号。

1. 打开本机项目的 `outputs` 文件夹。
2. 双击「Gravitee平台.command」。
3. 输入 `4` 并回车。脚本使用外部应用 A 的初始订阅。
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

菜单第 4 项始终使用预置应用。新建应用时，请先让管理员完成账户绑定。开发者用新应用的订阅密钥发一次请求，再按调用编号核对归属。

[查看助手结果](agent-use.md) · [核对调用费用](billing.md) · [按错误码排查](troubleshoot.md)

### 开发者示例 · 用新应用调用 HTTP 回显

在 macOS 终端中执行下列命令。命令会提示粘贴订阅 Key，密钥不会显示在屏幕上。

``` bash
read -s 'TRIAL_KEY?粘贴 HTTP 订阅密钥并回车：'
echo
curl -i http://localhost:18082/v1/echo -H "X-Gravitee-Api-Key: $TRIAL_KEY" -H "Idempotency-Key: $(uuidgen)" -H 'Content-Type: application/json' -d '{"input":"hello"}'
unset TRIAL_KEY
```

预期返回 HTTP 200，`usage.cost_cents` 为 1。每次新业务请求都必须使用新的幂等键。

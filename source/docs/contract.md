# 兼容层：接口与迁移

Gravitee 传入可信应用 ID。YQ Dev 按应用绑定查找账户、服务和结算套餐。管理员为新应用登记绑定后，应用才可以调用产品。门户账号、业务应用、计费账户各有独立编号。

![本机部署图。网关调用 bridge。bridge 把内部调用标识交给 platform。platform 执行接口并记账。](images/integration.svg)

*本机部署。绿色区域内有两个容器。只有 platform 读写额度账本。HTTP 回显调用 sample-api，OCR 调用独立的 RapidOCR PP-OCRv6 服务。*

[下载 Mermaid 源文件](diagrams/integration.mmd)

## 接口契约

| 位置 | 输入与输出 | 失败结果 |
|----|----|----|
| 网关 → `bridge:8100` | POST 路径为 `/v1/echo`、`/v1/ocr` 或 `/v1/agent`。网关传入单个 `X-Lab-Application`、幂等键和 JSON 请求体。 | 来源或绑定无效返回 403。未知路径返回 404。 |
| YQ Dev 配置 | 用应用 ID 查应用绑定。读取账户、服务范围、执行目标和计量规则。 | 缺少绑定、订阅或服务权限时返回 403。 |
| 业务适配服务 → 执行端 | 保留请求体，附带可信应用 ID、账户 ID 和幂等键。普通 API 使用 HTTP，Agent 使用 A2A。 | 后端不可达或响应映射失败时返回对应错误，并保留调用状态。 |
| 兼容层 → 网关 | 回传 HTTP 状态和 JSON。保留上游提供的 `X-Request-Id` 或 `Idempotency-Replayed`。 | 连接失败、等待超时或响应解析失败返回 502。调用方用原幂等键查询同一请求的结果。 |

以业务应用调用 OCR 为例：YQ Dev 按应用 ID 查到绑定，检查订阅和 OCR 服务权限，向配置的 OCR 后端发送请求，并从响应中的 `usage.processed_pages` 读取页数。本机 OCR 后端使用 RapidOCR PP-OCRv6。开发者应用、2C 应用和内部应用使用同一执行路径，订阅 `internal-v1` 时跳过 Blnk 资金动作。

## 迁移到目标设计

把网关应用 ID 设为 YQ Dev 应用绑定的唯一键。每条记录指向一个账户和一组服务绑定。服务按应用查账户、权限和套餐。迁移时保留原应用 ID，历史重试仍能命中原记录。

1.  导入绑定。逐项对比两个实现解析出的业务应用、客户和有效产品集合。
2.  用受限内网和双向 TLS 验证网关。网关清除客户端提交的身份头，再写入订阅所属的应用 ID。
3.  在测试环境切换一条路由。核对拒绝结果、扣款归属、重试编号和 Lago 金额。每笔请求只走一条记账路径。
4.  核对失败时恢复原路由。全部产品通过检查后，停用独立兼容层和旧转发凭据。

实现依据　work/gravitee/bind.py、bridge.py、publish.py 和 work/platform/server.py。单服务方案待实施。

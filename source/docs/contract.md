# 兼容层：接口与迁移

Gravitee 传入应用 ID。原业务程序按内部调用标识 `consumer` 查账户。兼容层用静态绑定表转换这两个标识。管理员为新应用登记绑定后，应用才可以调用产品。门户账号、业务应用、计费客户各有独立编号。

![本机部署图。网关调用 bridge。bridge 把内部调用标识交给 platform。platform 执行接口并记账。](images/integration.svg)

*本机部署。绿色区域内有两个容器。只有 platform 读写额度账本。HTTP 回显和模拟 OCR 在该进程内执行。*

[下载 Mermaid 源文件](diagrams/integration.mmd)

## 接口契约

| 位置 | 输入与输出 | 失败结果 |
|----|----|----|
| 网关 → `bridge:8100` | POST 路径为 `/v1/echo`、`/v1/ocr` 或 `/v1/agent`。网关传入单个 `X-Lab-Application`、幂等键和 JSON 请求体。 | 来源或绑定无效返回 403。未知路径返回 404。 |
| 配置 → 兼容层 | 用应用 ID 查 `bindings`。读取 `consumer`。对应的 `policies[product]` 必须为 `application`。 | 缺少策略或策略值未知时返回 403。 |
| 兼容层 → `platform:8090` | 保留路径和请求体。转发 `Idempotency-Key`。用配置生成内部认证头和 `X-Consumer-Username`。后者的值是 `consumer`。 | 缺少长度或分块传输返回 411。请求体必须为 1 至 65,536 字节，超出范围返回 413。 |
| 兼容层 → 网关 | 回传 HTTP 状态和 JSON。保留上游提供的 `X-Request-Id` 或 `Idempotency-Replayed`。 | 连接失败、等待超时或响应解析失败返回 502。调用方用原幂等键查询同一请求的结果。 |

以外部应用 A 调用 OCR 为例：兼容层按应用 ID 查到绑定，检查 OCR 策略，把内部调用标识交给业务程序。业务程序查到业务应用 `partner-app`，其计费客户为 `partner-a`。外部应用 B 的绑定只开放回显接口。

## 迁移到目标设计

把网关应用 ID 设为绑定表的唯一键。每条记录指向一个业务应用。服务按业务应用查客户和产品权限。迁移时保留原业务应用 ID，历史重试仍能命中原记录。

1.  导入绑定。逐项对比两个实现解析出的业务应用、客户和有效产品集合。
2.  用受限内网和双向 TLS 验证网关。网关清除客户端提交的身份头，再写入订阅所属的应用 ID。
3.  在测试环境切换一条路由。核对拒绝结果、扣款归属、重试编号和 Lago 金额。每笔请求只走一条记账路径。
4.  核对失败时恢复原路由。全部产品通过检查后，停用独立兼容层和旧转发凭据。

实现依据　work/gravitee/bind.py、bridge.py、publish.py 和 work/platform/server.py。单服务方案待实施。

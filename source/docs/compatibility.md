# 为什么本机多了一层

Gravitee 传入应用 ID。原业务程序按内部调用标识 `consumer` 查账户。更换网关时，原型增加了 `bridge`，用一张绑定表转换这两个标识。

![本机部署图。网关调用 bridge。bridge 把内部调用标识交给 platform。platform 执行接口并记账。](images/integration.svg)

*本机部署。绿色区域内有两个容器。只有 platform 读写额度账本。HTTP 回显和模拟 OCR 在该进程内执行。*

[下载 Mermaid 源文件](diagrams/integration.mmd)

## 以外部应用 A 调用 OCR 为例

1.  管理员为外部应用 A 配置绑定。绑定记录包含内部调用标识和各产品的访问策略。
2.  网关验证 OCR 订阅。兼容层按应用 ID 查绑定，并检查 OCR 策略。
3.  业务程序按内部调用标识查到业务应用 `partner-app`。该应用的计费客户是 `partner-a`。
4.  业务程序核对客户状态、产品授权和额度。外部应用 B 的配置只开放回显接口。

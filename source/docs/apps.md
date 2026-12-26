# 02　应用与 API 订阅

**仅供内部联调。** 本机原型通过 Gravitee Portal 手工验证开通流程，按应用主所有者关联账户，调用时使用 `X-Gravitee-Api-Key`。这些操作不是客户接入步骤。正式接入见[开发者平台的实现](developer-platform.md)。

Gravitee 的 **Application** 代表调用程序。应用在 API 下订阅一个 **Plan**，订阅生效后取得 API Key。Platform Core 再把应用关联到客户账户。内部技术账户可以作为特殊客户使用零价套餐，业务应用后端可以使用 Service Account 代客户调用。

## 创建开发者应用

当前试用使用 `robotdog-internel` 登录开发者门户。

1. 打开 [Applications → My applications](http://localhost:18085/applications/mine)，点击 **Create an app**。
2. 名称填写 `YQ Internal · RobotDog`，用途填写内部应用说明。
3. 在 **Security** 选择 **Simple**，Type 填 `Web`。
4. 在 **Subscription** 中选择 HTTP 回显 API 和本地 API Key Plan，提交申请。
5. 进入应用的 **Subscriptions**，确认状态为 **Accepted**，从 **API Keys** 复制密钥。

API Key 属于应用，不属于员工个人。调用方使用应用自己的密钥，Platform Core 按应用绑定的技术账户记录调用。

## 在业务运营平台核对应用绑定 { #在-yq-dev-完成应用绑定 }

1. 用 `admin` 打开 [应用绑定](http://localhost:18090/#/bindings)。
2. 搜索 `YQ Internal · RobotDog`，核对主所有者为 `robotdog-internel`。
3. 确认扣费账户为 `robotdog-internel`。
4. 确认应用已标记为**内部应用**。
5. 检查应用订阅、服务绑定和 `internal-v1` 套餐状态。

“确认为内部应用”只授予内部 API 的访问资格。它不修改 API Key，不改变应用所有者，也不单独决定计量规则。

## 外部应用

外部应用使用同样的 Gravitee 创建流程。Platform Core 将外部应用关联到 Gravitee 主所有者的账户，费用按该账户和订阅套餐处理。外部应用不能通过内部应用标记取得内部 API 权限。

## 账户和权限关系

```text
Keycloak 用户
    ↓ 登录
Gravitee Application
    ↓ 订阅 API Plan
API Key
    ↓ 调用
Platform Core 应用绑定
    ├── 访问范围
    ├── 账户归属
    └── Lago 套餐
```

[下一篇　账户、额度与内部套餐](customers.md)

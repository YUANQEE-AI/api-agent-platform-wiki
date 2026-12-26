# 01　登录账号与权限

## 本机原型入口（内部验证） { #developer-entry }

以下步骤供团队验证网关和登录集成。正式客户使用[开发者平台](developer-platform.md)，不进入网关门户。

1. 打开 [Gravitee 开发者门户](http://localhost:18085/user/login)，选择 **Keycloak** 登录。
2. 在门户中打开 **Applications**，查看应用、订阅和 API Key。
3. 同一浏览器打开 [个人费用中心](http://localhost:18090/sso/billing)。Keycloak 会话有效时无需再次输入密码。
4. 修改密码或管理会话时，打开 [Keycloak 账号中心](http://localhost:18091/realms/yq-dev/account/)。

本页的 `localhost` 指运行试用环境的计算机。GitHub Pages 只展示文档，不提供这些本地服务。切换 `admin` 和开发者身份时，请使用不同的浏览器配置文件。

本机原型的运营台和个人费用中心共用一个站点。本文按用途区分两个入口，页面标题与截图可能仍显示旧名称。后台组件与操作界面的区别见[Platform Core 与业务运营平台](architecture-baseline.md#platform-core)。

## 当前账号

| Keycloak 登录名 | 组 | 用途 | 账户与计费 |
| --- | --- | --- | --- |
| `admin` | `yq-operators` | 平台运营、应用归属、服务绑定和审计 | 运营身份，不作为内部应用的长期扣费主体 |
| `robotdog-internel` | `yq-developers` | RobotDog 内部技术账号 | 订阅 `internal-v1`，当前零价，不需要余额 |
| `xiaoyulong` | `yq-developers` | 开发者试用账号 | 按当前订阅使用对应账户策略 |

`robotdog-internel` 保留现有账号名称中的 `internel` 拼写。`kc-admin` 属于 Keycloak `master` 管理域，不是平台客户账户。

## 入口和权限

| 要做的事 | 入口 | 使用的身份 |
| --- | --- | --- |
| 管理用户、组和角色 | [Keycloak](http://localhost:18091/admin/master/console/#/yq-dev/users) | `kc-admin` 登录 `master`，切换到 `yq-dev` |
| 创建应用、订阅 API、取得密钥 | [开发者门户](http://localhost:18085/user/login) | `robotdog-internel` 或 `xiaoyulong` |
| 查看个人调用和账户信息 | [个人费用中心](http://localhost:18090/sso/billing) | 当前开发者身份 |
| 管理 API 和访问计划 | [Gravitee 控制台](http://localhost:18084/) | `admin` 通过 Keycloak 登录 |
| 核对归属、服务绑定和用量 | [业务运营平台](http://localhost:18090/#/bindings) | `admin` |
| 管理套餐和核对 Lago 用量 | [Lago](http://localhost:8091/login) | 独立计费管理员账号 |

Gravitee 的本地应急管理员只用于 Keycloak 故障时恢复管理。日常业务用户统一使用 Keycloak 登录。Gravitee 门户退出目前仍有 `id_token_hint` 问题，切换身份时使用不同浏览器配置文件。

## 创建开发者账号

1. 用 `kc-admin` 登录 Keycloak，切换到 `yq-dev`。
2. 进入 **Users → Add user**，填写用户名、姓名和邮箱。
3. 在 **Groups → Join Groups** 中加入 `yq-developers`。需要运营权限时加入 `yq-operators`。
4. 在 **Credentials → Set password** 设置密码并关闭 **Temporary**。
5. 用 `admin` 打开 [业务运营平台 · 账户与额度](http://localhost:18090/#/accounts)，确认账号已经同步。

系统按 Keycloak 用户 ID 自动建立平台客户账户、Lago 客户和订阅。删除后重建同名用户会产生新的用户 ID 和账户。

[下一篇　应用与 API 订阅](apps.md)

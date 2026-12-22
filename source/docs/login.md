# 01　登录账号与权限

第一次体验请用 **`user_c`** 登录[我的账户](http://localhost:18090/#/account)。打开「最近调用」，可以找到应用 **YQ First Call** 已完成的 HTTP 请求。想从创建用户开始，请阅读[完整实操](first-call.md)。

!!! note "本机演示"
    本页的 `localhost` 指运行演示环境的计算机。GitHub Pages 只展示文档。请向演示环境管理员获取密码。切换身份时，请为运营人员和开发者使用不同的浏览器配置文件。

## 登录名与显示名

| Keycloak 登录名 | Gravitee 显示名 | 身份 | 名下应用 |
| --- | --- | --- | --- |
| `admin` | admin YQ | 运营人员 | Default application、演示应用 · admin、YQ Dev HTTP 示例 |
| `user_a` | partner-a YQ | 开发者 | Default application、演示应用 · partner-a |
| `user_b` | partner-b YQ | 开发者 | 演示应用 · partner-b |
| `user_c` | user_c YQ | 开发者 | Default application、YQ First Call |

登录时填写第一列，注意下划线。Gravitee 的 **Owner** 可能显示姓名或邮箱。看到 `partner-a YQ` 或 `partner-a@sso.api-lab.local` 时，用 `user_a` 登录。看到 `partner-b YQ` 时，用 `user_b` 登录。

![Keycloak Users 页面红框内是实际登录名](images/guide/1-current-logins.png)

## 选择入口

| 要做的事 | 入口 | 使用的身份 |
| --- | --- | --- |
| 管理用户与组 | [Keycloak](http://localhost:18091/admin/master/console/#/yq-dev/users) | `kc-admin` 登录 master，切换到 yq-dev |
| 创建应用、订阅 API、取得密钥 | [开发者门户](http://localhost:18085/user/login) | 选择 Keycloak，用开发者账号登录 |
| 查看个人余额、应用和调用明细 | [我的账户](http://localhost:18090/#/account) | 运营人员和开发者均可查看本人账户 |
| 管理 API 和访问计划 | [Gravitee 控制台](http://localhost:18084/) | 选 Keycloak，用 `admin` 登录 |
| 核对归属、赠额和对账 | [YQ Dev](http://localhost:18090/#/accounts) | `admin` |
| 查询客户、钱包和账单 | [Lago](http://localhost:8091/login) | 独立计费管理员账号 |

Gravitee 控制台的本地表单只供应急管理员使用。Keycloak 身份管理员和 Gravitee 应急管理员均无业务扣费账户。

## 创建用户和分配权限

1. 在 **yq-dev → Users → Add user** 填写用户名、姓名和邮箱。
2. 在 **Groups → Join Groups** 选择一个组。`yq-developers` 允许开发者管理自己的应用和余额，`yq-operators` 另有平台运营权限。
3. 保存后，在 **Credentials → Set password** 设置密码，确认用户已启用。
4. 在[账户与额度](http://localhost:18090/#/accounts)按登录名查询。系统自动开通个人账户和 Lago 计费资源。

![在 Keycloak 选择开发者组并加入](images/guide/5-03-group.png)

改名后，用户 ID 和余额不变。删除后重建同名用户会产生新的用户 ID 和个人账户。

[下一篇　应用与 API 订阅](apps.md)

# 02　应用与 API 订阅

Gravitee 的 **Application** 代表调用程序。应用在某个 API 下选择 **Plan**，获批后会出现一条 **Subscription**。使用 API Key 计划时，应用凭订阅密钥调用该接口。

## 创建并订阅

1. 用开发者身份进入[开发者门户](http://localhost:18085/applications/mine)，打开 **Applications → My applications → Create an app**。
2. 在 **General** 填写名称和用途。在 **Security** 选择 **Simple**，Type 填 `Web`。
3. 在 **Subscription** 搜索 HTTP，选择「HTTP 回显服务」和「本地试用 · API Key」，点 **Subscribe**。
4. 点 **Next**，核对 **Subscription request (1)**，再点 **Create the app**。

![应用创建向导中的试用计划及订阅按钮](images/guide/5-11-plan.png)

## 找到正确的密钥

从 **My applications** 进入目标应用，打开 **Subscriptions**，点击目标 API 所在行。检查状态是否为 **Accepted**，从右侧 **API Keys** 复制密钥。查看密钥时无需更新或撤销订阅。

![订阅状态和密钥位置，密钥值已遮盖](images/guide/5-13-key.png)

同名应用可以属于不同用户。先核对主所有者和应用 ID，再看 API 名称。例如，`user_a` 应选择「演示应用 · partner-a」调用 Agent，名下的 Default application 只订阅了 `echo`。

## 本机应用清单

| 主所有者登录名 | Gravitee 应用 | 有效订阅 |
| --- | --- | --- |
| `admin` | Default application | agent、echo |
| `admin` | YQ Dev HTTP 示例 | query |
| `admin` | 演示应用 · admin | echo |
| `user_a` | Default application | echo |
| `user_a` | 演示应用 · partner-a | agent、echo、ocr |
| `user_b` | 演示应用 · partner-b | echo |
| `user_c` | Default application | 无 |
| `user_c` | YQ First Call | echo |
| `user_c` | YQ 内部应用验收 | text-length、summary |
| `user_c` | YQ 外部应用验收 | text-length、summary |

![YQ Dev 应用绑定页按应用列出主所有者、扣费账户和 API](images/guide/3-current-owners.png)

两个验收应用的订阅相同。文本长度统计仅限内部应用，外部应用调用时返回 403。[查看权限验证](onboarding.md)

付费调用还需要有效的个人账户和足够的可用额度。本文列出的订阅以 2026 年 12 月 22 日的演示环境为准。

[下一篇　个人账户与额度](customers.md)

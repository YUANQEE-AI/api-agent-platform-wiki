# 05　从创建用户到首次调用与对账

[登录账号与权限](login.md) · [直接核对这笔交易](http://localhost:18090/#/check?q=34610f7d6699ce47d209bb2cf28662bb)

2026 年 12 月 22 日，开发者 `user_c` 创建应用 **YQ First Call**，订阅 HTTP 回显服务。运营人员赠送 **¥1.00**。应用成功调用一次，扣费 **¥0.01**，余额 **¥0.99**。同一请求重试后，余额保持不变。

![开发者的个人账户中，① 为调用后的可用额度，② 为应用、调用时间和费用](images/guide/5-18-result.png)

> 文中的 `localhost` 链接仅在部署了演示环境的本机可用。其他读者可以按红框编号阅读截图。

**只想查看结果**　用 `user_c` 打开[我的账户](http://localhost:18090/#/account)，再用 `admin` 从 [5.8](#ledger) 核对交易。演示资源已保留，无需再次创建用户、赠额或发起请求。

**核对登录名**　这笔交易属于 `user_c`。如需查看其他示例，`partner-a YQ` 对应 `user_a`，`partner-b YQ` 对应 `user_b`。可在[当前用户列表](images/guide/1-current-logins.png)核对 **Username**。

**从头操作**　为新用户和应用另取名称。以下操作按角色分开，开发者和运营人员各用一个浏览器配置文件，避免 Keycloak 自动沿用另一个人的登录会话。图中红框按数字顺序阅读。

| 谁来操作 | 使用哪个入口 | 要核对的结果 |
| --- | --- | --- |
| 身份管理员 `kc-admin` | [Keycloak](http://localhost:18091/admin/master/console/#/yq-dev/users) | 用户已启用，属于开发者组 |
| 运营人员 `admin` | [YQ Dev](http://localhost:18090/#/accounts) | 个人账户已开通，应用归属正确，试用额度到账 |
| 开发者 `user_c` | [Gravitee 开发者门户](http://localhost:18085/user/login) 和[我的账户](http://localhost:18090/#/account) | 应用有有效订阅，调用费用从本人余额扣除 |
| 计费管理员 | [Lago](http://localhost:8091/login) | 在同一客户的订阅下查到 ¥0.01 的当期费用 |

## 5.1　创建开发者

1. 用 `kc-admin` 登录 Keycloak。切换到 **YQ Dev**（`yq-dev`），进入 **Users → Add user**。
2. 填写用户名 `user_c`、邮箱 `user_c@sso.api-lab.local`、名 `user_c`、姓 `YQ`。本机使用演示邮箱，截图中的 **Email verified** 已打开。
3. 在 **Groups** 点 **Join Groups**，勾选 `yq-developers`，点 **Join**。确认表单中出现 `/yq-developers`，点 **Create**。

![① 选择 Users，② 点击 Add user](images/guide/5-01-users.png)

![① 选择开发者组，② 加入该组](images/guide/5-03-group.png)

[查看提交前的完整用户表单](images/guide/5-02-create.png)

打开新用户的 **Credentials → Set password**，输入两次密码。本机演示把 **Temporary** 设为 **Off**，依次点 **Save** 和 **Save password**。确认用户名称旁显示 **Enabled**。

![① 两次输入密码，② 检查 Temporary，③ 保存](images/guide/5-04-credentials.png)

## 5.2　确认系统已自动开户

在开发者第一次登录之前，用 `admin` 打开 [YQ Dev → 账户与额度](http://localhost:18090/#/accounts)。搜索 `user_c`，确认类型为「开发者」、Lago 订阅为「有效」、可用额度为 ¥0.00。若刚加组，等 5 至 10 秒再刷新。

![① 账户与额度，② 新用户已出现，订阅有效且初始额度为零](images/guide/5-05-account.png)

记下账户标识。后面在 Lago 用它查找客户和订阅。应用名称、用户名和账户标识各有用途。

| 查询对象 | 本次使用的值 |
| --- | --- |
| Keycloak 登录名 | `user_c` |
| YQ Dev 个人账户、Lago 客户与订阅的外部标识 | `user-7f2cdcad650f5783a209952ceb6e45ff` |
| Gravitee 应用 ID | `425ad9f0-4f3e-4aa5-9ad9-f04f3efaa5b3` |

## 5.3　创建应用，同时订阅 HTTP API

换到开发者的浏览器，打开[开发者门户](http://localhost:18085/user/login)，选 **Keycloak**，用 `user_c` [登录](images/guide/5-06-login.png)。进入 [Applications → My applications](http://localhost:18085/applications/mine)。

首次登录后已有 **Default application**。保留它，点 **Create an app** 创建第二个应用，用来对照两个应用的权限。

![① 进入 Applications，② 新建应用](images/guide/5-07-apps.png)

| 向导页面 | 填写内容 | 下一步 |
| --- | --- | --- |
| [General](images/guide/5-08-form.png) | 名称填 `YQ First Call`，描述填「首次调用 HTTP 回显服务，核对个人账户扣费」 | 点 **Next** |
| [Security](images/guide/5-09-security.png) | 选 **Simple**，Type 填 `Web`。本次使用 API Key，Client ID 和证书留空 | 点 **Next** |
| [Subscription](images/guide/5-10-find.png) | 搜索 `HTTP`，选 **HTTP 回显服务** | 选 **本地试用 · API Key**，点 **Subscribe** |

![① 选择本地试用计划，② 将订阅加入应用创建申请](images/guide/5-11-plan.png)

看到 **Only one subscription** 后点 **Next**。在确认页核对 **Subscription request (1)**、API 名称和 **Automatic**，再点 **Create the app**。出现 **Bravo !** 表示应用已创建。

![① 检查申请的 API 和自动审批方式，② 提交创建](images/guide/5-12-confirm.png)

> 门户的服务描述仍写着「1 美分」。本次实际返回的币种是 `CNY`，每次成功调用扣人民币 1 分。核价时查看 YQ Dev 服务绑定和本次响应的 `usage`。

## 5.4　取得应用的 API Key

1. 在 **My applications** 打开 **YQ First Call**，点 **Subscriptions**。
2. 点 **HTTP 回显服务 1.0** 这一行。确认状态为 **Accepted**。
3. 从右侧 **API Keys** 复制密钥。截图已遮住密钥值。查看现有密钥无需点击 **Renew** 或 **Revoke**。

![① 应用内的 Subscriptions，② HTTP 回显服务订阅](images/guide/5-13-open.png)

![① 确认 Accepted，② 从右侧 API Keys 复制密钥](images/guide/5-13-key.png)

也可以从 [My subscriptions](images/guide/5-13-link.png) 找到应用和对应的订阅。[打开本次订阅详情](http://localhost:18085/applications/425ad9f0-4f3e-4aa5-9ad9-f04f3efaa5b3/subscriptions?subscription=08750606-6dad-433b-b506-066dad033b7a)。

## 5.5　核对哪个应用能调用，哪个账户付费

开发者打开[我的账户](http://localhost:18090/#/account)，确认「我的应用」出现 [Default application 和 YQ First Call](images/guide/5-14-mine.png)。

运营人员在[应用绑定](http://localhost:18090/#/bindings)搜索 `user_c`。两行的扣费账户相同。默认应用没有有效订阅，只有 **YQ First Call** 的「可调用 API」列显示 `echo`。

![① 默认应用尚无订阅，② 新应用可调用 echo，两者共用同一账户](images/guide/5-15-bind.png)

点 **YQ First Call → 查看归属**，核对应用 ID、个人账户和 `/v1/echo`。这里的「可调用」表示订阅和服务配置已生效。执行收费请求还需要足够的余额。

![① 应用 ID，② 个人账户，③ 有效的 HTTP 服务](images/guide/5-15-ownership.png)

**零余额验证**　本次先在余额为零时发出一次请求。返回 `HTTP 402` 和 `insufficient_balance`。接口需要 1 分，当前可用 0 分。此时应给所属账户增加额度，保留已经生效的订阅和密钥。

![终端返回 402，required_cents 为 1，available_cents 为 0](images/guide/5-15-denied.png)

## 5.6　赠送 1 元试用额度 { #grant }

用 `admin` 打开[账户与额度](http://localhost:18090/#/accounts?q=user_c)，找到 `user_c`，点 **管理额度 → 赠送额度**。输入 `1`，点击 **赠送额度**。

![① 确认目标用户，② 选择赠送额度，③ 填写金额，④ 提交](images/guide/5-16-grant.png)

[确认框](images/guide/5-16-confirm.png)显示账户标识和 **¥0.00 → ¥1.00**。核对后点「确定」。若出现「待核查」，保留流水号并等待查询结果，避免重复提交。

开发者刷新「我的账户」，确认[可用额度已变为 ¥1.00](images/guide/5-16-balance.png)。本次操作增加试用额度，没有微信支付或真实收款。

## 5.7　发起一次成功调用 { #call }

应用向 Gravitee 网关发送 `POST http://localhost:18082/v1/echo`。请求体为 `{"input":"hello-yq"}`。两个请求头分别标识订阅和这次请求。

| 请求头 | 填写内容 |
| --- | --- |
| `X-Gravitee-Api-Key` | 第 5.4 节从当前应用订阅复制的密钥 |
| `Idempotency-Key` | 本次请求生成的唯一编号。重试同一次请求时复用 |

![真实终端响应，① HTTP 200，② 交易编号，③ 数量、单价、费用及币种](images/guide/5-17-success.png)

接口返回原始输入 `hello-yq`。复制 `run_id` 以便查账。响应中的 `units = 1`、`cost_cents = 1`、`currency = CNY` 表示一次调用共扣人民币 1 分。

### 复现请求

在 macOS 的 zsh 终端执行第一行，粘贴 API Key 后按回车。输入时不会显示密钥。每次重新执行整段都会生成新的请求编号，成功后会扣费。

```zsh
read -rs 'API_KEY?API Key: '
echo
REQUEST_ID=$(uuidgen)
curl -sS http://localhost:18082/v1/echo \
  -H "X-Gravitee-Api-Key: $API_KEY" \
  -H "Idempotency-Key: $REQUEST_ID" \
  -H 'Content-Type: application/json' \
  -d '{"input":"hello-yq"}' \
  -w '%{stderr}HTTP %{http_code}\n' | jq .
```

## 5.8　核对个人余额和扣费流水 { #ledger }

开发者在[我的账户](http://localhost:18090/#/account)点「刷新」。本次可用额度从 ¥1.00 降到 **¥0.99**，冻结额度为 ¥0.00。「最近调用」显示 `YQ First Call` 在 09:50:25 调用 `/v1/echo` 成功。

运营人员进入 **账户与额度 → user_c → 管理额度 → 额度流水**。页面按时间倒序排列，按图中编号从下向上读。

![① 赠额增加 1 元，② 预留扣去 1 分，③ 结算使用已预留金额](images/guide/5-18-ledger.png)

| 顺序 | 流水 | 可用额度变化 | 变化后余额 |
| --- | --- | ---: | ---: |
| ① | 管理员赠额 | +¥1.00 | ¥1.00 |
| ② | 预留 | −¥0.01 | ¥0.99 |
| ③ | 结算 | ¥0.00 | ¥0.99 |

**为什么结算行是 ¥0.00？** 「余额变动」只显示可用额度的变化。平台已在预留时扣减可用额度，成功后用冻结的 1 分结算。两条流水去掉 `reserve-` 和 `settle-` 后，编号都等于本次 `run_id`。

## 5.9　按交易编号核对 Lago 计量

用 `admin` 打开[调用记录](http://localhost:18090/#/runs)，按交易编号搜索，点[对应行的「详情」](images/guide/5-18-runs.png)。

```text
34610f7d6699ce47d209bb2cf28662bb
```

确认 HTTP 状态为 200、实际结算为 ¥0.01、Lago 显示「已投递」。点 **查看 Lago 对账**。

![① 核对 run_id，② 实际结算，③ 进入 Lago 对账](images/guide/5-18-detail.png)

在[账务对账](http://localhost:18090/#/check?q=34610f7d6699ce47d209bb2cf28662bb)中，平台结算与 Lago 金额均为 **¥0.01**。点「核对」可[核实订阅标识、调用标识和金额](images/guide/5-18-match.png)。若尚未投递，先等待计量事件送达，再刷新对账页。

![① 交易编号与响应相同，② 平台与 Lago 金额一致](images/guide/5-18-audit.png)

## 5.10　在 Lago 核对当期用量和赠额

1. 用独立的计费管理员账号登录 [Lago](http://localhost:8091/login)。在 **Customers** 搜索第 5.2 节的[个人账户标识](images/guide/5-19-search.png)，点 `user_c`。
2. 在 **Overview → Subscriptions** 打开[状态为 Active 的人民币订阅](images/guide/5-20-sub.png)。确认套餐代码为 `api-cny-v1`，**Subscription external_id** 与个人账户标识一致。
3. 点 **Usage**，找到 **Current billing period**。本次账期为 2026 年 12 月 22 日至 31 日。看 **Current usage** 下的 `api_cost_cents`。

![① 人民币套餐代码，② 订阅外部标识，③ Usage 入口](images/guide/5-21-plan.png)

![① 当期费用 CN¥0.01，② api_cost_cents 为 1 个计量单位](images/guide/5-22-usage.png)

这里的 **1 个单位表示人民币 1 分**。本次只有一笔成功调用，所以当期累计费用与单笔结算金额相同。页面上方的 **Unlock Progressive billing** 是功能展示区，核对费用时只读当期用量表。

返回客户详情，打开 [Wallets → 人民币余额](images/guide/5-24-wallet.png)，点 **Transactions**。本次可查到一笔 **Credit offered**，金额为 **+1 credit**。

![① 钱包余额为 1 个积分，② 赠送交易为 1 个积分](images/guide/5-25-credit.png)

**为什么钱包仍有 ¥1.00？** YQ Dev 在调用时实时扣减可用额度。Lago 此时已收到 ¥0.01 用量，钱包按账期出账抵扣。本次核对截至计量入账，尚未验证月末出账。

## 5.11　重试会重复扣费吗

保留相同的应用、API、请求体和 `Idempotency-Key`，只重发第 5.7 节中的 `curl` 请求。不要再次执行 `REQUEST_ID=$(uuidgen)`。

![① 重试沿用 REQUEST_ID，② 返回与第一次成功调用相同的交易编号](images/guide/5-23-retry.png)

本次重试仍返回 HTTP 200，`run_id` 未变。复查平台账本，只有 1 条成功调用、1 条预留和 1 条结算。个人余额仍为 **¥0.99**，Lago 当期费用仍为 **¥0.01**。

[返回操作笔记](login.md) · [打开本次交易](http://localhost:18090/#/check?q=34610f7d6699ce47d209bb2cf28662bb)

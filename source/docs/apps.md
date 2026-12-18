# 创建应用与订阅

应用是调用 API 的软件。订阅表示应用获准访问某个产品。两者都必须存在，调用才能成功。

## 创建应用

1.  登录后打开 Applications，点击创建应用。
2.  在 Application name 中填写调用方程序名称。
3.  描述中写明用途。不要把 API Key 填入描述或域名。

![创建应用表单](images/create.png)

*Application name 填调用方程序名称。不要把 API Key 填入描述或域名。*

## 订阅产品

1.  打开 Catalog，选择产品，点击 Subscribe。
2.  选择访问方案「本地试用 · API Key」。
3.  选择调用它的应用，确认后提交。

![订阅确认页面](images/subscribe.png)

*方案、应用、确认。只看不提交即可退出。*

## 取得订阅 Key

在 My subscriptions 中，左栏选择应用，右栏选择产品。点击产品行右侧的箭头，在详情中找到 API Keys。每个产品有独立的 Key，不能混用。

![订阅列表](images/subscriptions.png)

*左栏选应用，右栏选产品。*

![订阅详情与 API Key](images/accepted.png)

*点产品行右侧的箭头进入订阅详情。*

订阅只说明网关允许使用这把 Key。新应用还必须由管理员完成业务绑定，包括客户、产品权限和额度。只有订阅而无绑定的应用，调用会被拒绝。

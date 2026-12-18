# Gravitee APIM：门户与网关

Gravitee 是所有对外能力的唯一入口。它管理开发者门户、应用、API 订阅、订阅 Key 和网关。

| 项目     | 说明                                                          |
|----------|---------------------------------------------------------------|
| 作用     | 提供开发者门户、应用管理、API 订阅、订阅 Key 和 API 网关。    |
| 何时用   | 需要对内或对外发布 HTTP 接口时。                              |
| 本地入口 | 管理 API 18083，控制台 18084，门户 18085，网关 18082。        |
| 依赖     | MongoDB 7.0 保存管理数据。Elasticsearch 8.17.3 保存统计数据。 |
| 验证     | 未订阅访问、跨产品 Key、匿名管理和应用凭据管理均返回 401。    |
| 限制     | 门户账号为本地账号。                                          |

![Gravitee 控制台 APIs 页面](images/apis.png)

*左侧 APIs 查产品。Applications 查调用方。Analytics 查网关流量。*

![Gravitee 访问方案页面](images/plans.png)

*Plans 显示访问方案的类型与发布状态。Subscriptions 显示哪些应用已获准使用。*

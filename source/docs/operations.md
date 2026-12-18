# 本机环境、启动与离线阅读

这套操作适用于保留项目目录、容器数据卷和预置账号的本机环境。迁移到空白机器前，先核对[部署拓扑](compatibility.md)、[依赖版本](storage.md)和[恢复条件](maintenance.md)。

| 服务组 | 部署依据 | 初始化完成的标志 |
| --- | --- | --- |
| 业务服务和 Lago | `work/platform/compose.yaml` | 客户、测试额度、计费订阅和指标存在 |
| 网关与门户 | `work/gravitee/compose.yaml` | 门户展示三个试用产品，预置应用有订阅 |
| 助手 | K3s、kagent 与 `work/platform/agent.yaml` | 助手就绪，工具返回规范原文 |
| 报表 | `work/insights/compose.yaml` | 报表库刷新时间和调用编号可以核对 |
| Wiki | `work/wiki/compose.yaml` | 18089 端口展示四册目录 |

## 恢复现有环境

本机重启后，先启动 OrbStack。再按下列顺序恢复服务。

1.  双击「Gravitee平台.command」，输入 5 启动网关和共享业务服务。输入 6 查看组件状态。
2.  只需要打开 kagent 页面时，双击「kagent.command」恢复页面转发。
3.  双击「运营看板与网关试用.command」，输入 4 手动同步报表，输入 5 开启定时同步。
4.  网关需要停止时，在「Gravitee平台.command」中输入 7。它只停止 Gravitee 这组服务，不影响共享业务服务。

本 Wiki 运行在本机 18089 端口。服务不可用时，可直接打开 `outputs/wiki/site/index.html` 离线阅读。

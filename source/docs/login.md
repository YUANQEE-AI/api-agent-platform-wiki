# 第一次登录

!!! note "本地试用环境"
    GitHub Pages 仅提供文档。以下链接中的 `localhost` 指当前设备。只有在该设备部署相应服务后，才能打开控制台。预置账号和启动脚本由本地环境提供。

第一次试用，请打开[开发者门户](http://localhost:18085/)。人用 Gravitee 本地账号管理应用。程序用订阅密钥调用服务。费用记在应用绑定的客户账户上。

| 你想完成的事 | 本机入口 | 成功标志 |
| --- | --- | --- |
| 使用预置应用 | [登录门户](http://localhost:18085/)后，按[第一次调用](first-call.md)操作 | 看见三个不同的调用编号 |
| 发布产品 | [Gravitee 控制台](http://localhost:18084/) | APIs 中有目标产品 |
| 查看助手 | [kagent](http://localhost:8082/) | Agents 中有 `api-lab-agent` |
| 查费用和明细 | [Lago](http://localhost:8091/) 与 [Superset](http://localhost:18088/) | 前者按账期汇总，后者按调用编号查询 |

页面无法打开时，先看[本机启动顺序](operations.md)。本手册的截图来自本机试用环境，截图中的余额和编号仅供定位。

## 使用预置账号登录

1.  在本项目的 outputs 文件夹中，双击「查看本地测试账号.command」。
2.  从窗口中取得 partner-a 的门户密码。密码保存在本机，不要写入文档或聊天。
3.  打开开发者门户的登录页，用户名填 `partner-a`，粘贴密码，然后登录。
4.  登录后，顶部出现 Applications 菜单即表示成功。

![开发者门户登录页](images/login.png)

*用户名填 partner-a。登录按钮下方是注册入口。*

## 注册新账号

注册页面只创建个人账号。注册不会自动开通应用、订阅或额度。当前本地环境未配置激活邮件，不要等待邮件。

![开发者门户注册表单](images/register.png)

*此表单只申请个人账号。创建应用、订阅产品、分配额度是后续步骤。*

## 预置账号的默认应用

| 账号 | 业务应用 | 核算账户 | 已授权产品 |
|-----------|--------------|-----------|------------------|
| partner-a | partner-app  | partner-a | HTTP、OCR、Agent |
| partner-b | limited-app  | partner-b | HTTP             |
| admin     | internal-app | internal  | HTTP             |

`internal-app` 代表本企业的内部应用。`partner-app` 和 `limited-app` 分别代表两个外部客户的应用。

`partner-a` 与 `partner-b` 是历史命名，分别对应手册中的外部应用 A 和外部应用 B。

门户、管理员控制台、Lago 和 Superset 各自登录。管理账号仅供平台运营人员使用。

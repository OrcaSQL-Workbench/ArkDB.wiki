# ArkDB 开发者手册

ArkDB 是供 HarmonyOS 应用使用的原生 ArkTS 数据库驱动。把驱动 HAR 加入项目后，就可以在应用里连接 MySQL，不需要安装 OrcaSQL Workbench，也不需要 Node.js、WebView 或原生 MySQL 客户端。

这份手册介绍 **MySQL 1.0.2 工程预览版**。第一次接入请从[下载与快速接入](%E4%B8%8B%E8%BD%BD%E4%B8%8E%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5)开始；已有应用需要安排线程和消息传递时，看 [Worker 集成](Worker-%E9%9B%86%E6%88%90)。

想先理解驱动如何工作，可以从[总览架构与源码导读](%E6%80%BB%E8%A7%88%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%BA%90%E7%A0%81%E5%AF%BC%E8%AF%BB)查看模块边界、查询链路和独立取消会话。

## 当前提供什么

| 项目 | 说明 |
| --- | --- |
| 驱动 | `@arkdb/mysql`，一个包含共享核心代码的 HAR |
| 目标平台 | HarmonyOS 6.1.1 / API 24，tablet 和 2in1 |
| 下载 | [MySQL 1.0.2 Release](https://github.com/OrcaSQL-Workbench/ArkDB/releases/tag/mysql-v1.0.2) |
| MySQL | 文本协议查询、TLS、流式结果、事务、元数据、取消和服务器指标 |

当前没有 PostgreSQL 驱动、参数绑定、预处理语句、连接池或自动管理的 Worker。工程预览也不代表已经通过目标设备与服务器的兼容性验收，详见[兼容性与升级](%E5%85%BC%E5%AE%B9%E6%80%A7%E4%B8%8E%E5%8D%87%E7%BA%A7)。

## 按任务阅读

### 开始使用

- [下载与快速接入](%E4%B8%8B%E8%BD%BD%E4%B8%8E%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5)：下载、校验和安装 HAR，完成第一次查询。
- [Worker 集成](Worker-%E9%9B%86%E6%88%90)：注册 Worker，传递消息，安排连接与页面的生命周期。

### MySQL 使用指南

- [连接配置与 TLS](%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE%E4%B8%8E-TLS)：定义主机、端口、数据库和账号，连接、检查并关闭，使用系统信任或自定义证书。
- [查询、结果与流式读取](%E6%9F%A5%E8%AF%A2%E3%80%81%E7%BB%93%E6%9E%9C%E4%B8%8E%E6%B5%81%E5%BC%8F%E8%AF%BB%E5%8F%96)：分别运行建表和 CRUD 示例，读取结果，保留数值精度，处理多个结果集。
- [有界流式读取](%E6%9C%89%E7%95%8C%E6%B5%81%E5%BC%8F%E8%AF%BB%E5%8F%96)：逐块处理结果，限制内存占用，处理截断。
- [事务](%E4%BA%8B%E5%8A%A1)：提交、回滚，以及同时保留操作和清理错误。
- [取消与超时](%E5%8F%96%E6%B6%88%E4%B8%8E%E8%B6%85%E6%97%B6)：取消正在执行的查询，区分取消请求和实际执行结果。
- [元数据与服务器指标](%E5%85%83%E6%95%B0%E6%8D%AE%E4%B8%8E%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%8C%87%E6%A0%87)：读取对象结构和监控数据。

### 参考

- [公共接口与错误处理](%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3%E4%B8%8E%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86)：查找工厂、连接、Provider 和可选能力接口。
- [配置参考](%E9%85%8D%E7%BD%AE%E5%8F%82%E8%80%83)：连接、TLS 和查询选项的默认值及限制。
- [数据类型与结果](%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%E4%B8%8E%E7%BB%93%E6%9E%9C)：值类型、列信息、结果集和会话状态。
- [错误与日志](%E9%94%99%E8%AF%AF%E4%B8%8E%E6%97%A5%E5%BF%97)：错误分类、服务器错误码和日志设置。
- [兼容性与升级](%E5%85%BC%E5%AE%B9%E6%80%A7%E4%B8%8E%E5%8D%87%E7%BA%A7)：版本、平台要求、已知限制和 HAR 升级。

### 故障排查

[故障排查与问题反馈](%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5%E4%B8%8E%E9%97%AE%E9%A2%98%E5%8F%8D%E9%A6%88)按安装、Worker、连接、证书和查询现象列出检查方法。

### 贡献与维护

- [总览架构与源码导读](%E6%80%BB%E8%A7%88%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%BA%90%E7%A0%81%E5%AF%BC%E8%AF%BB)：理解共享核心、MySQL 实现、协议与传输分层，定位源码入口。
- [构建、示例与发行](%E6%9E%84%E5%BB%BA%E3%80%81%E7%A4%BA%E4%BE%8B%E4%B8%8E%E5%8F%91%E8%A1%8C)：自行编译驱动、运行源码示例或维护发行。普通应用接入不需要这些步骤。

## 接入前的边界

- 应用负责 Worker、同一连接上的调用串行化、凭据保管和连接清理。驱动不会自动重连或重放 SQL。
- 新接入请明确设置 TLS 策略。默认的 `PREFERRED` 允许回退到明文，不能当作服务器身份验证。
- 当前没有参数绑定接口，不要把不可信输入拼进 SQL。
- 连接断开、等待超时或取消请求返回，都不能单独证明写入没有发生。

## 源码、示例与反馈

[ArkDB 仓库](https://github.com/OrcaSQL-Workbench/ArkDB)维护驱动源码和发行包；[Worker 示例](https://github.com/OrcaSQL-Workbench/ArkDB/tree/f532d0c37adf4dbba7a1a313679f0024822ed752/examples/mysql-client)展示一个完整应用的接入方式。Workbench 本身的使用方法在[用户文档](https://orcasql-workbench.github.io/docs/)中。

驱动问题请提交到 [ArkDB Issues](https://github.com/OrcaSQL-Workbench/ArkDB/issues)。需要准备哪些信息，见[问题反馈](Troubleshooting.md#提交问题时附上什么)。不要提交密码、私钥或客户数据。

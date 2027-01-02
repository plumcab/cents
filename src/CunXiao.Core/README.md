# CunXiao.Core

这里是软件的核心部分，负责“账单应该怎样处理”。

核心层不依赖 Android 界面，也不直接理解 JSON、临时文件或目录路径，因此大部分规则可以直接在电脑上测试。

## 子目录

- [Domain](Domain/README.md)：核心概念和必须始终成立的规则。
- [Operations](Operations/README.md)：新增、修改、查询等完整操作流程。
- [StorageContracts](StorageContracts/README.md)：核心层要求本地存储完成的事情。

账单字段尚未确认，所以这里不会提前创造账户、分类、预算等业务概念。

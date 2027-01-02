# CunXiao.Storage.Local

这里负责把核心层确认的数据安全地保存在手机本地。

当前确认的方向是普通本地 JSON 文件，不使用在线服务，也不采用 Android 偏好设置保存账单。核心层不直接接触这里的文件格式和路径。

## 子目录

- [Json](Json/README.md)：JSON 数据与核心对象之间的转换。
- [Files](Files/README.md)：文件位置、临时文件和正式替换。
- [Recovery](Recovery/README.md)：有效备份和异常恢复。
- [Migrations](Migrations/README.md)：本地文件格式升级。

这里不判断一笔账在业务上是否合理，也不决定页面如何提示用户。

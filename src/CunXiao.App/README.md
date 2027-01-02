# CunXiao.App

这是面向 HarmonyOS 2、3、4 的 Android 界面项目，负责显示内容和响应用户操作。

界面采用事件驱动方式：

- 页面直接响应按钮和输入事件。
- 页面把业务操作交给核心层。
- 操作完成后，页面直接更新控件或重新加载列表。
- 不使用 ViewModel、属性通知或传统 MVVM 数据绑定。

## 子目录

- [Pages](Pages/README.md)：实际页面及其代码后置。
- [Controllers](Controllers/README.md)：仅在页面逻辑复杂时使用的轻量控制器。
- [Controls](Controls/README.md)：可重复使用的界面控件。
- [Resources](Resources/README.md)：图片、图标、字体和样式资源。
- [Platforms](Platforms/README.md)：Android 平台专用配置。

页面不直接读写本地文件，也不自行计算账单结果。

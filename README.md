# DCC Bridge

**Windows x64 · 作者 taqichoma**

[下载 0.62.1 绿色版](https://github.com/19thWaste/DCCBridge/releases/download/v0.62.1/DCCBridge-0.62.1.zip) · [版本记录](CHANGELOG.md) · [第三方声明](THIRD_PARTY_NOTICES.md)

DCC Bridge 是一款桌面工具。你可以把 UE 关卡中的选中物体送到 Blender、Maya 或 3ds Max 编辑，再按原位置回传。三款 DCC 软件之间也可以直接传输选中对象。

这是公开发行仓库，用于提供程序、使用说明和问题反馈。开发仓库保持私有。发行包包含软件运行所需的 Python 和 JavaScript 脚本。

## 下载与运行

1. 在 [Releases](https://github.com/19thWaste/DCCBridge/releases) 的 **Assets** 中选择 `DCCBridge-版本号.zip`。GitHub 自动生成的 Source code 压缩包只含本站资料。
2. 将整个 ZIP 解压到可写的本地目录，双击根目录的 `DCCBridge.exe`，保留同级的 `app` 文件夹。
3. 首次启动会检查并配置当前用户的 DCC 接收脚本。建议先打开 Bridge，再启动宿主。使用 UE 时请在工程中启用 Python Editor Script Plugin 和 Editor Scripting Utilities，再选择并连接目标编辑器。

需要 Windows 10 或 11 x64、.NET Framework 4.8，以及你要使用的宿主软件和授权。安装和连接细节见[使用说明](docs/使用说明.md)。

## 使用前

- 首次往返请用测试场景中的一个静态网格。回传前核对目标工程、对象和材质选项。替换共享贴图会影响其他引用它的对象。
- 更换版本前，完成待回传的任务，保存工作并退出旧版。请保留旧目录直到确认任务已完成。
- [报告问题](https://github.com/19thWaste/DCCBridge/issues)时请提供 Bridge 版本、宿主版本、复现步骤和脱敏错误信息。公开页面请勿上传真实工程、资产、完整日志或凭据。

# DCC Bridge 0.63 · Windows x64

**[Download DCCBridge-0.63.zip](https://github.com/19thWaste/DCCBridge/releases/download/v0.63/DCCBridge-0.63.zip)** · [English guide](https://github.com/19thWaste/DCCBridge/blob/v0.63/README.md) · [中文说明](https://github.com/19thWaste/DCCBridge/blob/v0.63/docs/使用说明.md)

By taqichoma · Windows 10/11 x64 · .NET Framework 4.8

- **English and Chinese in one download.** Extract the complete ZIP and run DCCBridge.exe. On a Chinese system choose **English** in the sidebar and restart Bridge.
- **Updates** checks GitHub for stable releases. Confirm installation to verify and install a new version beside the old one. For offline updates, download the matching ZIP and DCCBridge-update.json together.
- **Maya animation and skin** have separate export controls. Review rig mapping, bake to a new layer and return an animation copy first. Host tools and raw logs may still display Chinese.

From 0.62.1, download manually once. Finish pending edits and save your work before switching. Existing tasks stay in their original folder. Download the program ZIP under Assets. GitHub source archives contain documentation only.

### 中文

- 同一份 ZIP 包含中英文桌面版和使用说明。完整解压后运行 DCCBridge.exe，侧栏可切换语言，重启生效。
- 0.62.1 需要手动下载一次。以后可从 **检查更新** 安装新版。自动检查可关闭。离线升级请选择和 ZIP 放在一起的签名清单。
- Maya 增加动画与蒙皮分开导出、控制器映射和动画层烘焙，建议先回传副本。切换版本前请完成回传、保存工作并保留旧目录。

ZIP · 47,784,820 bytes · SHA-256

`F96B7EE9B28E6DEB5F6A3FD3465F57EF23D470E1CDA6106E73FAF5F790C6A57B`

# DCC Bridge 0.62.1

首次公开发行 · Windows x64 · 作者 taqichoma

请在 **Assets** 中下载 [DCCBridge-0.62.1.zip](https://github.com/19thWaste/DCCBridge/releases/download/v0.62.1/DCCBridge-0.62.1.zip)（47,689,864 字节），完整解压后运行 `DCCBridge.exe`。无需单独安装 Node.js 或 Python。

## 主要功能

- 在 Unreal Engine 和 Blender、Maya、3ds Max 之间编辑与回传选中对象。预览支持基础色、PBR 和仅网格模式。
- 直接在三个 DCC 之间传输选中网格，可选择居中编辑或保留世界坐标。
- 支持 Blender、Three.js HTML 和 ScenePack v2 整包导入。Blender 可选择烘焙 PBR 贴图。

## 版本说明

这个补丁把地图名称示例改为 `L_DemoScene`，更新了作者署名和版本信息。沿用 0.62 的转换逻辑和接收端协议。当前版本通过下载完整压缩包更新。

请先使用测试场景验证你的宿主版本。官方 UE 5.0.3、5.4.4、5.6.0、5.7.4 的既有实测主要覆盖静态网格和 Blender 往返。此包不含 UE 4.6 插件。

## SHA-256

```text
00f140469a67c6854577a434f0b267dacb2bdc98e2865aaade0ab153763c7146
```

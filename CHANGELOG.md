# DCC Bridge 0.64.1 · Windows x64

**[Download DCCBridge-0.64.1.zip](https://github.com/19thWaste/DCCBridge/releases/download/v0.64.1/DCCBridge-0.64.1.zip)** · [Upgrade manifest](https://github.com/19thWaste/DCCBridge/releases/download/v0.64.1/DCCBridge-update.json) · [English](https://github.com/19thWaste/DCCBridge/blob/v0.64.1/README.md) · [中文说明](https://github.com/19thWaste/DCCBridge/blob/v0.64.1/docs/使用说明.md)

By taqichoma · Windows 10/11 x64 · .NET Framework 4.8

### Blender 5.3.1 for scene imports

Open Import scene → Blender runtime. Blender 5.3 is preferred by default, and installing 5.3.1 is sufficient. UE full package import, Cycles material baking, and Godot static conversion are all supported. You can still manually select 4.5, and already connected windows will not switch. To reproduce UV from an unapplied Bevel modifier in an old scene, use 4.5 on the original file.

Bridge checks the saved file version before conversion. If you select 4.5 for a file saved in 5.3, switch back to 5.3 and retry. Check the log for the version used.

Finish pending returns first. In 0.64 choose **Updates → Install update**. For a fresh install, extract the complete ZIP to a writable folder. For an offline update, put both attachments together and select the JSON in **Offline update**. Keep the old folder for previous jobs and rollback.

### 场景导入支持 Blender 5.3.1

进入「导入场景 → 后台 Blender」。默认优先使用 Blender 5.3，安装 5.3.1 即可。UE 整包导入、Cycles 材质烘焙和 Godot 静态转换都支持。仍可手动选择 4.5，已连接的窗口不会切换。若需要复现旧场景中未应用的倒角修改器 UV，请使用 4.5 处理原版文件。

转换时会检查文件版本。如果用 4.5 打开 5.3 保存的场景，Bridge 会提示切回 5.3。日志会显示实际使用的版本。

先完成旧任务的回传。0.64 用户可点 **检查更新 → 安装新版**。首次安装请下载完整 ZIP，解压到可写目录。离线升级时，将两份附件放在一起，点 **离线升级** 选择 JSON。保留旧目录以便查看历史任务和回退。

### SHA-256

| File | Bytes | SHA-256 |
| --- | --- | --- |
| DCCBridge-0.64.1.zip | 47,917,044 | `1D8E370B1BC73D2D37165433A63FA89FDB85F00D86DD2EC4A03367E34B2C6555` |
| DCCBridge-update.json | 639 | `83D092007BA8916D609D3404975883D75008BE70FA15D4DC4C57DFE9A6A0EC26` |

Bridge verifies the update manifest signature. GitHub source archives contain documentation only.

签名清单用于软件内升级验证。GitHub 自动生成的源码包仅包含说明文档。

---

# DCC Bridge 0.64 · Windows x64

**[Download DCCBridge-0.64.zip](https://github.com/19thWaste/DCCBridge/releases/download/v0.64/DCCBridge-0.64.zip)** · [Upgrade manifest](https://github.com/19thWaste/DCCBridge/releases/download/v0.64/DCCBridge-update.json) · [English](https://github.com/19thWaste/DCCBridge/blob/v0.64/README.md) · [中文说明](https://github.com/19thWaste/DCCBridge/blob/v0.64/docs/使用说明.md)

By taqichoma · Windows 10/11 x64 · .NET Framework 4.8

### Godot 4.8

- Import Blender or ScenePack scenes into Godot, export an offline GLB or start a new UE import from selected static nodes and files.
- Send a static UE selection to Godot. Choose transforms, meshes, material parameters and texture copies to return. Resume eligible jobs after reopening the saved scene.
- Try skin editing with UE 5.7 and Geometry Script. Return LOD0 positions and weights from one mesh to an unsaved UE copy. Check it before saving. Keep the skeleton and topology unchanged. Animation transfer is outside this workflow. Skin tests used synthetic samples in UE 5.7.4 and Godot 4.8.

Finish pending returns. In 0.63 or 0.63.1, use **Updates → Install update**. Otherwise extract the entire ZIP to a short, writable folder. For offline updates, keep both assets together and open the JSON from **Offline update**. GitHub source archives contain documentation only.

In Godot, disable any earlier DCC Bridge plugin. In **Import scene → Godot**, install the plugin for your project.godot, then enable it in Godot and reconnect. Save and restart hosts that still have an older receiver loaded.

### Godot 4.8 工作流

- 可将 Blender 和 ScenePack 场景导入 Godot，离线导出 GLB，或选中 Godot 静态节点和文件发起 UE 导入。
- UE 静态选区可发到 Godot 编辑，按需回传变换、网格、材质参数和贴图副本。保存原场景后，符合条件的任务可在重连后恢复。
- 蒙皮试用功能需要 UE 5.7 和 Geometry Script。单个骨骼网格仅回传 LOD0 点位和权重，生成未保存的 UE 新副本。检查后请手动保存。需保留骨架和拓扑，不传动画。蒙皮测试使用 UE 5.7.4 与 Godot 4.8 合成样例。

请先完成旧任务。0.63 和 0.63.1 可点 **检查更新 → 安装新版**。也可下载完整 ZIP，解压到较短的可写目录。离线升级时请将两份附件放在一起，点 **离线升级** 选择 JSON。GitHub 自动生成的源码包仅含说明文档。

若工程已有旧插件，请先在 Godot 中停用。到 **导入场景 → Godot** 点 **安装插件**，选择 project.godot，在 Godot 中启用插件后重新连接。仍在使用旧接收器的宿主请先保存工作再重启。

ZIP SHA-256 `D64DF62398FBDECFC4744CD8F62B0C2371B1352777548166AC35850FA68DABEB`

---

# DCC Bridge 0.63.1 · Windows x64

**[Download DCCBridge-0.63.1.zip](https://github.com/19thWaste/DCCBridge/releases/download/v0.63.1/DCCBridge-0.63.1.zip)** · [English guide](https://github.com/19thWaste/DCCBridge/blob/v0.63.1/README.md) · [中文说明](https://github.com/19thWaste/DCCBridge/blob/v0.63.1/docs/使用说明.md)

By taqichoma · Windows 10/11 x64 · .NET Framework 4.8

### UE animation export

Select an Animation Sequence in the UE Content Browser. Bridge checks compatible selected meshes, the animation preview, the Skeleton preview and the Asset Registry in order. If several matches remain, filter by mesh name or path and confirm one. Cancel stops export. If the selection changes, send again. If there is no match, select a matching Skeletal Mesh alongside the sequence. A Skeleton alone is insufficient. Export animation sends bones and motion only. Use Export skin for geometry.

In 0.63, finish pending returns, open **Updates** and click **Install update**. Launch the new version. Save and reopen UE if it still has the previous receiver loaded. Older versions need a manual download. Extract the full ZIP to a short writable path to avoid Windows path length limits. For offline updates, keep the matching ZIP and DCCBridge-update.json together. GitHub source archives contain only documentation.

Verified single-clip export in an isolated custom UE 4.26.1 project. UE 5.7.4 testing covered registry lookup only.

### UE 动画导出修复

在 UE 内容浏览器可以单选动画。Bridge 依次检查选中的同骨架网格、动画预览、骨架预览和资产注册表。若仍有多个候选，请在弹窗搜索并确认网格。取消不会导出，改变选区后请重新发送。无法找到时同时选中一个匹配的 Skeletal Mesh（骨骼网格），请勿用 Skeleton（骨架）代替。导出动画序列只发送动画和骨架，模型请另用导出蒙皮模型。

0.63 用户请先完成回传，点 **检查更新** → **安装新版**，启动新版。若 UE 仍加载旧接收端，请保存工作后重开 UE。更早版本请下载完整 ZIP，解压到较短的可写路径，避免 Windows 路径过长。离线升级请把同版 ZIP 和 DCCBridge-update.json 放在一起。

已在隔离的定制 UE 4.26.1 工程验证单选动画导出。UE 5.7.4 本次仅验证资产注册表查询。

ZIP SHA-256 `B9F061C740D3083378A1F4887AAA9698B2D8E91DE7A6C02D0540B09210B5D7D0`

---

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

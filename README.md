# DCC Bridge 0.63.1 for Windows x64

**[Download 0.63.1 / 下载绿色版](https://github.com/19thWaste/DCCBridge/releases/download/v0.63.1/DCCBridge-0.63.1.zip)** · [中文说明](docs/使用说明.md) · [Changelog](CHANGELOG.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

By taqichoma · [Releases](https://github.com/19thWaste/DCCBridge/releases/latest) · [Issues](https://github.com/19thWaste/DCCBridge/issues)

Send selected objects from Unreal Editor to Blender, Maya or 3ds Max and return edits at the original placement. You can also transfer selected meshes directly between these three applications.

## Start here

1. Download **DCCBridge-0.63.1.zip** from Releases. Extract the entire folder to a writable local drive. Keep **DCCBridge.exe** beside **app**. You need Windows 10 or 11 x64, .NET Framework 4.8 and the host applications you use.
2. Open Bridge before your DCC. It checks receiver scripts for the current Windows user. If the host was open during installation, save and restart it, then click **Refresh**. If several windows are open, verify the file and PID.
3. Bridge follows the Windows UI language on first launch. On a Chinese system, click **English** in the sidebar, confirm and restart Bridge. Select **中文** to switch back. The globe icon opens the language setting in narrow windows. Host scripts, Maya mapping tools and raw logs may contain Chinese.
4. For UE, enable **Python Editor Script Plugin** and **Editor Scripting Utilities** and reopen the project. Choose your project and click **Connect**. Follow the fallback instructions if the local bridge is unavailable. Use a test scene first. Direct DCC transfers work without UE.

## Animation mesh selection

Select an Animation Sequence in the UE Content Browser. Bridge checks compatible selected meshes, the animation preview, the Skeleton preview and the Asset Registry in order. If several matches remain, filter by mesh name or path and confirm one. Cancel stops export. If the selection changes, send again. If there is no match, select a matching Skeletal Mesh alongside the sequence. A Skeleton alone is insufficient. Export animation sends bones and motion only. Use Export skin for geometry.

## Round trips

- **UE ↔ DCC**. Choose Level selection or Content Browser, the editing application and the receiver window. Preview the selected items. Choose Center or World, mesh sharing and material options. Send and edit. Use **Check edits**, choose what to return, confirm and inspect in UE. Save manually. Original texture and asset replacements affect every reference. Keep backups.
- **Maya animation**. Select an Animation Sequence in the UE Content Browser. Include a matching skeletal mesh if the preview is ambiguous. Choose Maya, then **Export animation** for a clip or **Export skin** for a reference mesh. To bake, open the rig first, use centimeters, degrees and Y up, match the frame rate, restore the reference pose and enable **Map and bake controls**. Review mappings, validate and bake to a new layer. Keep the reference skeleton, job folder and layer. Return an animation copy first. Custom constraints and complex IK require rig-specific checks.
- **DCC ↔ DCC**. Choose source and destination, select meshes, then click **Send selection**. Keep both files open and avoid Save As. Click **Check and return** and review changes. Save manually.
- **Import scene**. Choose a Blender file, trusted Three.js page or ScenePack v2 scene.json. Check the output, map mode and asset root. Use **Check scene**, then **Build package** or **Import to UE**. HTML can run scripts and access local resources and the network. Saving can trigger source control.
- **Clean up**. Review registered files first. Import files can be permanently deleted. Removing job history may break returns and external texture links.

## Updates and recovery

Versions up to 0.62.1 need one manual download. Finish pending returns and save your work first. Keep your previous folder. Receiver scripts already loaded in a host may need a restart.

From 0.63, open **Updates** in the sidebar. Bridge checks the public GitHub release at startup once a day when enabled. This sends a normal HTTPS request with the app version. Project names and files are excluded. A successful update check never installs by itself.

1. Review the version and destination. Click **Install update** and confirm. Bridge checks the release signature, size and SHA-256 and unpacks to a new folder beside the old one.
2. For an offline update, put **DCCBridge-update.json** and the corresponding ZIP in one folder. Choose **Offline update** and open the JSON file. The same checks apply.
3. Launch the new version when prompted and update any shortcuts. Existing jobs stay in their original folder. To go back, finish active jobs, exit Bridge and launch the previous EXE. Receiver changes may require removal from the newer version and re-enabling in the older one.

Official UE 4.26 and 4.27 and every host/version combination have not been tested. UE 4.6 requires a separate native integration. Report issues with versions and sanitized steps only. Keep assets, credentials and full logs private.

## 中文快速开始

下载上方完整 ZIP，解压后运行 DCCBridge.exe。中文 Windows 默认显示中文，英文系统可点侧栏 **中文**，重启切换。旧版请先完成回传再升级。公开仓库用于文档、下载和反馈。发行包包含运行所需的 Python 和 JavaScript 脚本。

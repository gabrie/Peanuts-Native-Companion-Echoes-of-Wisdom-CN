# Peanuts Native Companion - Echoes of Wisdom CN

《塞尔达传说 智慧再现》下屏 companion 适配包。

- 基础：igawa6/eden-duo-companions 官方发布包 1.0.3
- 适配：Lite+ 下屏 1280x960（画布与布局缩放，模块原样）
- 兼容游戏版本：1.1.0
- 中文：companion 文字读游戏本地化，游戏切中文即中文显示
- 文件：`EchoesOfWisdom-1.0.3-official-lite.dsmod.zip`
- sha256：`49fea69dc351a4a5fead705aa227ea032585f95b162329928de9b5cde7693a04`

安装：游戏长按 → Add-ons → Install → Dual screen mods，选 zip。

下载：`EchoesOfWisdom-1.0.3-official-lite.dsmod.zip.b64` 是 zip 的 base64 文本，解码还原：

```sh
base64 -d EchoesOfWisdom-1.0.3-official-lite.dsmod.zip.b64 > EchoesOfWisdom-1.0.3-official-lite.dsmod.zip
```

## 遇到的问题与解决（2026-12-23 补记）

- **游戏起不来（与 companion 无关）**：不装 companion 也崩（crash-game-null）。根因是本游戏需要导入 Switch 固件字体：宿主自带替代字体缺首帧用到的 U+25A1 字形，空指针崩。导入固件（Firmware 23.5.0）后日志显示固件字体加载，游戏跑过 900 帧零崩溃。马力欧惊奇/最终幻想共鸣不需要固件字体，所以此前没暴露。
- **不能拿旧源码自编**：曾用本地旧 checkout（2026-12-07）自编 companion，旷野之息包被宿主拒绝、智慧再现碰巧能跑。按规矩改回官方发布包 1.0.3 为底，只改 manifest 画布/布局到 1280×960（1240×1080 与宽屏 1440×1080 两种布局都适配），模块字节原样。
- **画布尺寸漏改**：第一版布局缩放了但 canvas_w/h 仍是 1240×1080，实机发现后修正，并把 zip 从设备拉回解包校验 canvas 1280×960。
- **代码修改存档**：无模块代码修改；改动只有 manifest，最终版 manifest 补传在 `source/manifest.json`。companion 文字读游戏本地化，游戏切中文即中文显示。


## 完整源码重建（2026-12-24）

此前本地源码文件夹已删，仓库只有成品包和部分改动记录。现按官方源码
（igawa6/eden-duo-companions 基线 `14e09fb`，与交付版 1.0.3 的官方基线一致）
加本汉化/适配改动记录重建完整源码：`source/` 下含 `native/`、`tools/`、
`packages/EchoesOfWisdom/`、`docs/`，只收源码、不收编译过程文件。
构建命令见 `source/BUILD.md`，克隆后按命令可直接编译出 `01008CF01BAAC000.so`（已实测）。
重建产物功能与交付版一致，逐字节不保证相同。
Ubuntu 本地源码文件夹与本仓库 main 一致。

## 许可

GPL-3.0，见 LICENSE。基于 igawa6/eden-duo-companions 官方包修改，上游项目同为 GPL-3.0。

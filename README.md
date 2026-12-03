# 蔚蓝档案 模型查看器 · 本地离线版

把 [kotonbu.github.io/ba-motion-swap](https://kotonbu.github.io/ba-motion-swap/) 搬到本地的小工具：
自带浏览器内核，双击就能跑，**断网也能用**，支持模型按需下载、动作互换、GIF/WebP/WebM 导出。

界面支持 **中文① / 中文② / 日本語 / 한국어 / EN** 五种语言。

---

## 下载

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows 10/11 x64 | [`BA-Motion-Swap.v1.1.1.exe`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/BA-Motion-Swap.v1.1.1.exe) | 单文件，双击即用；首次启动会释放内核（2~5 秒） |
| macOS 11+（Apple 芯片） | [`BA-Motion-Swap.v1.1.1-mac-arm64.zip`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/BA-Motion-Swap.v1.1.1-mac-arm64.zip) | 解压后先双击 `首次启动.command` |
| macOS 11+（Intel） | [`BA-Motion-Swap.v1.1.1-mac-x64.zip`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/BA-Motion-Swap.v1.1.1-mac-x64.zip) | 同上 |
| Android 7.0+ | [`BA-Motion-Swap.v1.1.0.apk`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/BA-Motion-Swap.v1.1.0.apk) | 竖屏；模型存 `Android/data/com.baviewer.app/files/models` |
| **全平台（可选）** | [`models.zip`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/models.zip) | 全量模型离线包 **1.5 GB**，解压出的 `models` 文件夹放到程序同级即可，断网也能用（解压后 2,769 MB） |

> GitHub 会把上传文件里的空格换成点（`BA-Motion-Swap v1.1.1.exe` → `BA-Motion-Swap.v1.1.1.exe`），下载后可以自己改名，不影响使用。

**模型数据不随程序分发**：第一次点某个角色时程序会自动下载它的 `.glb`（约 2 GB 全量），存到本地后秒开。
想一次性拿到全部模型（比如给别人拷）可以下这个离线包：

- [`models.zip`](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/models.zip)（约 1.5 GB）— 解压出的 `models` 文件夹放到 exe 同级目录即可

---

## 功能

- **320 个学生模型**（含泳装、乐队、礼服等全部换装）+ 家具互动、胜利姿势、额外动作组
- **动作互换**：把 A 角色的动作套到 B 角色身上，可指定渲染层与配件来源
- **模型库管理**：按需下载、一键全部下载、批量删除、打开文件夹
- **视角操作按 3D 软件的习惯**：鼠标左键平移、**鼠标中键（按下滚轮）旋转**、滚轮缩放
- **导出**：PNG / APNG / GIF / WebP / WebM，可指定帧率、尺寸、透明背景、地面阴影
- 五种界面语言、深浅色主题、完整键盘快捷键

---

## 各平台注意

**Windows** — 首次运行若被 SmartScreen 拦，点「更多信息 → 仍要运行」（没有购买数字签名，正常现象）。

**macOS** — 没有做苹果签名，第一次必须先双击 `首次启动.command`（它会做一次 ad-hoc 重签并打开 App），之后就能直接双击 App 了。
若提示「无法验证开发者」，右键 App → 打开，或在终端执行 `xattr -cr BA-Motion-Swap.app`。

**Android** — 需要系统 WebView 为 Chrome 89 以上；导出走系统相册（`Pictures/蔚蓝档案模型查看器/`）。

---

## 从源码构建

```
build/           Windows：Stub.cs（自解压启动器）+ build.py（打包单文件 exe）
build/web/       网页本体（index.html / app.js / i18n-zh.js / i18n-langs.js …）
mac/             macOS：build_mac.py（改官方 Electron 包，保留符号链接）
android/         Android：纯 aapt2 + javac + d8 + apksigner，不依赖 Gradle
ios/             iOS 工程（Swift + WKWebView，需 macOS + Xcode 编译）
```

网页层依赖极少：`three@0.182.0`（已内置）、`gifenc`（已内置），没有运行时联网依赖。

---

## 免责声明

- 本项目是**第三方爱好者工具**，与原网站作者之外的任何官方主体无关；与 NEXON / Yostar /《蔚蓝档案》官方无关，也未获其授权。
- 模型、动作、贴图等素材版权归原权利方所有，本项目只把公开发布的资源搬到本地，**未破解、未绕过任何付费或授权机制**。
- 仅供个人学习、技术研究与欣赏，**禁止出售、出租、捆绑牟利或二次收费**。
- 导出内容的版权责任由发布者承担；程序按「现状」提供，不提供任何担保。
- 若权利方有异议，请提 Issue，会立即停止分发并删除相关内容。

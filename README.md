# 蔚蓝档案 模型查看器 · 本地离线版

**语言 / Language:** 中文（当前） · [English](#english-version)

## 这是什么

把 [kotonbu.github.io/ba-motion-swap](https://kotonbu.github.io/ba-motion-swap/) 搬到本地的小工具：自带浏览器内核，双击就能跑，**断网也能用**。

界面支持 **中文 / 日本語 / 한국어 / English** 四种语言（中文可勾选「全名」显示姓 + 名），深浅色主题、完整键盘快捷键。

主要功能：

- **320 个学生模型**（含泳装、乐队、礼服等全部换装）+ 家具互动、胜利姿势、额外动作组
- **动作互换**：把 A 角色的动作套到 B 角色身上，可指定渲染层与配件来源
- **模型库**：按需下载（点哪个角色下哪个）、一键全部下载、批量删除、打开文件夹
- **下载地区切换**：「中国下载」走国内镜像，「其他国家下载」走 GitHub / 全球镜像；国外通道会自动使用系统代理（开代理时）
- **视角按 3D 软件的习惯**：鼠标左键平移、**鼠标中键（按下滚轮）旋转**、滚轮缩放
- **导出**：PNG / APNG / GIF / WebP / WebM，可指定帧率、尺寸、透明背景、地面阴影，并可设定保存目录

## 下载

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows 10/11 x64 | [BA-Motion-Swap.v1.2.6.exe](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6.exe) | 双击即用，无需安装 |
| macOS 11+（Apple 芯片） | [BA-Motion-Swap.v1.2.6-mac-arm64.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6-mac-arm64.zip) | 解压后先双击 `首次启动.command` |
| macOS 11+（Intel） | [BA-Motion-Swap.v1.2.6-mac-x64.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6-mac-x64.zip) | 同上 |
| Android 7.0+ | [BA-Motion-Swap.v1.2.6.apk](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6.apk) | 直接安装 |
| **全平台（可选）** | [models.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/models.zip) | 全量离线模型包 **1.5 GB**，解压后 2,769 MB |

## 注意事项

1. **模型不随程序分发**：第一次点某个角色时程序会自动下载它的模型并保存到本地，之后秒开。只下程序就能用。
2. **要不要下 models.zip**：想一次拿全、拷给别人、或者完全断网使用，再下那个 1.5 GB 的包，解压出的 `models` 文件夹放到程序同一目录即可。
3. **国内 / 国外通道**：默认「中国下载」（`tools.ysnb.com.cn` 镜像）；挂代理或人在境外时，切到「其他国家下载」会走 GitHub 与全球镜像，并自动继承系统代理。
4. **Windows**：首次运行若被 SmartScreen 拦，点「更多信息 → 仍要运行」（未购买数字签名，属正常现象）。
5. **macOS**：未做苹果签名，第一次必须先双击 `首次启动.command`（会做一次 ad-hoc 重签并打开），之后可正常双击。若提示「无法验证开发者」，右键 App → 打开，或终端执行 `xattr -cr BA-Motion-Swap.app`。
6. **Android**：需要系统 WebView 为 Chrome 89 以上；导出的图片 / 视频保存在相册 `Pictures/蔚蓝档案模型查看器/`。
7. **文件名**：GitHub 会把上传文件里的空格替换成点（`BA-Motion-Swap v1.2.4.exe` → `BA-Motion-Swap.v1.2.4.exe`），下载后改名不影响使用。

### 免责声明

- 本项目是**第三方爱好者工具**：本地化封装部分已获得原网站作者同意，但与 NEXON / Yostar /《蔚蓝档案》官方无关，也未获其授权。
- 模型、动作、贴图等素材版权归原权利方所有；本项目只把公开发布的资源搬到本地，**未破解、未绕过任何付费或授权机制**。
- 仅供个人学习、技术研究与欣赏，**禁止出售、出租、捆绑牟利或二次收费**。
- 导出内容的版权责任由发布者承担；程序按「现状」提供，不提供任何担保。
- 若权利方有异议，请提 Issue，会立即停止分发并删除相关内容。

---

## English version

### What this is

A local port of [kotonbu.github.io/ba-motion-swap](https://kotonbu.github.io/ba-motion-swap/). It ships its own browser engine, so you just double-click and it runs — **and it works offline**.

The interface is available in **中文 / 日本語 / 한국어 / English** (in Chinese you can tick "全名" to show surname + given name), with light/dark themes and full keyboard shortcuts.

Main features:

- **320 student models** (every swimsuit, band, dress and other variant) plus furniture interactions, victory poses and extra animation sets
- **Motion swapping** — play character A's animation on character B, choosing which render pass and accessories come from which character
- **Model library** — download per character, download everything at once, delete in bulk, open the folder
- **Region switch** — "China" uses a domestic mirror, "Other countries" uses GitHub / global mirrors and automatically inherits your system proxy when one is set
- **Camera follows 3D/DCC conventions** — left-drag pans, **middle-drag (press the wheel) orbits**, wheel zooms
- **Export** — PNG / APNG / GIF / WebP / WebM with configurable frame rate, size, transparent background, ground shadow and output folder

### Download

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 x64 | [BA-Motion-Swap.v1.2.6.exe](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6.exe) | Double-click, no installation |
| macOS 11+ (Apple silicon) | [BA-Motion-Swap.v1.2.6-mac-arm64.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6-mac-arm64.zip) | Run `首次启动.command` once after unzipping |
| macOS 11+ (Intel) | [BA-Motion-Swap.v1.2.6-mac-x64.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6-mac-x64.zip) | Same as above |
| Android 7.0+ | [BA-Motion-Swap.v1.2.6.apk](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.2.6/BA-Motion-Swap.v1.2.6.apk) | Install directly |
| **Any platform (optional)** | [models.zip](https://github.com/MoChenAiMoYu/BA-Motion-Swap/releases/download/v1.1.1/models.zip) | Full offline model pack, **1.5 GB** (2,769 MB unpacked) |

### Notes

1. **Models are not bundled.** The first time you pick a character the app downloads that character's model and caches it locally; after that it opens instantly. Downloading only the app is enough.
2. **When to grab models.zip** — if you want everything up front, want to hand the app to someone else, or need to run fully offline. Unzip it and put the `models` folder next to the app.
3. **China / other countries** — "China" (default) uses the `tools.ysnb.com.cn` mirror; "Other countries" uses GitHub and global mirrors and automatically inherits the system proxy when one is configured.
4. **Windows** — if SmartScreen blocks the first run, click "More info → Run anyway" (the binary is not code-signed, which is normal).
5. **macOS** — the app is not notarised, so the first launch must go through `首次启动.command`, which applies an ad-hoc signature and opens the app. After that, double-click works normally. If macOS says the developer cannot be verified, right-click the app → Open, or run `xattr -cr BA-Motion-Swap.app`.
6. **Android** — requires system WebView based on Chrome 89 or newer; exported images/videos are saved to `Pictures/蔚蓝档案模型查看器/` in the gallery.
7. **File names** — GitHub replaces spaces in uploaded file names with dots (`BA-Motion-Swap v1.2.4.exe` → `BA-Motion-Swap.v1.2.4.exe`); renaming after download changes nothing.

### Disclaimer

- This is a **third-party fan tool**: the local packaging was made with the original site author's consent, but it is not affiliated with, endorsed by, or licensed by NEXON / Yostar / *Blue Archive*.
- All models, animations and textures remain the property of their respective rights holders. This project only repackages publicly available assets — **it does not crack or bypass any paid or licensed content**.
- For personal study, technical research and appreciation only. **Selling, renting, bundling for profit or charging for it is not allowed.**
- You are responsible for the copyright implications of anything you export; the software is provided "as is", without warranty of any kind.
- If a rights holder objects, open an issue and distribution will be taken down immediately.

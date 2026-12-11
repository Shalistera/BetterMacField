# BetterMacField

Play **Arknights: Endfield** on a Mac with a real keyboard and mouse, and with better graphics.
在 Mac 上用键鼠玩《明日方舟：终末地》，画面也更好看。

**0.6.3 (test release) · for the iOS 1.7.2 client · 测试版，适配 iOS 1.7.2**

[English](#english) · [简体中文](#简体中文)

## English

### What is this

On an Apple Silicon Mac you can run the iOS version of Endfield through [PlayCover](https://github.com/PlayCover/PlayCover). It works, but it is still a phone game: phone-level graphics, and controls that map keys onto a touch screen.

BetterMacField is a launcher that sits on top of that and fixes two things:

- **Controls.** It switches the game to its own keyboard-and-mouse mode, so you are not relying on PlayCover's touch mapping.
- **Graphics.** Higher resolution, MetalFX upscaling, and lighting, distant scenery and grass closer to the PC version.

It does not touch the game you installed in PlayCover. It makes its own copy and runs that. Whenever you want the plain game back, just start it from PlayCover.

### What you get

| | |
| --- | --- |
| Resolution | 720p, 1080p, 1440p or 4K |
| Upscaling | MetalFX Spatial (default), MetalFX Temporal (experimental) or the game's own TAAU, at 66.7% / 58.8% / 50% render scale |
| Detail | Shadow sharpness, distant scenery (phone / PC medium / PC high), grass density, ambient occlusion, contact shadows, ground and water reflections, sharpening |
| Characters | Self-shadows, softer shading, PC-style highlights (experimental) |
| Controls | Keyboard and mouse, scroll to zoom, a scroll-wheel picker for interaction prompts, the tool wheel |
| Everyday | Freely resizable window, power saving in the background (drops to 15 FPS when you switch away), an FPS overlay, live settings, one-key comparison with the original graphics |

You don't have to tune every option. Pick one of three presets, then choose resolution and upscaling separately:

| | Smooth 流畅 | Recommended 推荐 | Max 极致 |
| --- | --- | --- | --- |
| Shadow sharpness | Game default | Medium | High |
| Distant scenery | Phone | Phone | PC high |
| Grass density | 50% | 100% | 100% |
| Ambient occlusion | Off | On | On |
| Contact shadows | Off | On | On |
| Reflections | Off | Off | On |

Out of the box it runs at 1080p with MetalFX Spatial, 66.7% render scale and the Recommended preset.

**Shortcuts in game**

| Key | What it does |
| --- | --- |
| **⌘⌥P** | Open the in-game settings menu |
| **⌘G** | Switch to the original graphics; press again to switch back |
| Scroll | Zoom the camera |
| **Option + scroll** | Pick between interaction prompts |
| Hold **R** | Tool wheel |

By default ⌘G also switches back to the game's own upscaler at 50% and to phone-level scenery, so you see the real "before". You can turn either part off on the 高级 (Advanced) page.

**Not in this version**

- Custom key bindings, the 120 FPS unlock and restoring missing scene vegetation existed for the older client and have not been ported to 1.7.2 yet.
- UID hiding, MOD loading, model or texture replacement and asset extraction are not part of the public version.

### Before you start

- **An Apple Silicon Mac on macOS 13 or later.** I have only tested on an M1 Max with macOS 27.
- **PlayCover 4.0.0 Pre-release or a newer nightly.** The 3.1.0 stable release will not work: it cannot load plugins, and you will end up stuck on "PlayTools 未报告增强插件已载入".
- **Game version iOS 1.7.2**, Global or CN. The launcher checks the exact game build and refuses anything else. After a game update you have to wait for a new BetterMacField.
- **CN players:** CN support has only been checked offline. Nobody has actually played CN with it yet, so treat it as untested.

### How to use it

1. Install the game in PlayCover. In PlayCover's settings for the game, under **Bypasses**, turn on **Block SleepSpamming** and leave **Enable Jailbreak Bypass** off (the game copy cannot start with it on). Start the game once from PlayCover, let it finish downloading its data, then quit.
2. Download `BetterMacField-macOS-arm64.zip` from [Releases](https://github.com/Shalistera/BetterMacField/releases), unzip it and open `BetterMacField.app`. You do not need Python, Xcode or the terminal.
3. Read the risk notice (see below) and decide.
4. If you have both Global and CN installed, the launcher asks which one. With only one installed it picks that one.
5. Pick a preset and click **开始游戏** (Start game). Make sure the same game is not already running from PlayCover.
6. Log in and enter the open world. That is when the settings kick in.

A few things worth knowing:

- **The first launch is slower.** The launcher is preparing its copy of the game. Later launches are quick.
- **macOS may refuse to open the app the first time.** It is signed locally and not notarized by Apple. Go to System Settings → Privacy & Security and allow it.
- **Settings apply while you play.** Change something in the launcher window or the ⌘⌥P menu and the game follows. Options marked 下次启动 need a game restart.
- **The launcher is in Chinese for now.** The labels you need: tabs 画质 (Graphics), 角色 (Characters), 操作 (Controls), 高级 (Advanced); and under 高级 · 维护 (Maintenance): 校验客户端 (Verify client), 复制诊断信息 (Copy diagnostics), 恢复 PlayCover 设置 (Restore PlayCover settings).

### Account risk

BetterMacField injects an extra module into the game process. PlayCover is already an unofficial way to run the game, and this adds one more layer on top. Nobody can promise it is safe for your account. The launcher shows this warning before you start; please make your own call.

### What it changes on your Mac

- **Your PlayCover install is left as it is.** The copy lives in `~/Library/Application Support/BetterMacField/PlayCover` (Global) or `…/BetterMacField/CN/PlayCover` (CN). It is an APFS clone, so it takes almost no extra disk space.
- **Saves and downloaded data are shared with the original game.** Nothing is downloaded twice, and your in-game settings carry over.
- **A few PlayCover settings for the game are changed**: key mapping is turned off, and resolution and window settings are set. The launcher remembers the old values.
- **Your BetterMacField settings** are in `~/Library/Application Support/BetterMacField/settings-global.json` or `settings-cn.json`.

To uninstall: quit the game, click 恢复 PlayCover 设置 under 高级 · 维护, then delete the app and `~/Library/Application Support/BetterMacField`.

### When something goes wrong

| What you see | What to do |
| --- | --- |
| "PlayTools 未报告增强插件已载入" (the plugin never reported in) | Your PlayCover is too old. Update it to 4.0.0 Pre-release or newer. |
| "…的版本或代码尚未适配" / "Unsupported client build" | The game is not iOS 1.7.2. Install the matching version, or wait for an update here. |
| "另一份同服游戏正在运行" | The same game is already running from PlayCover. Quit it first. |
| "无法创建游戏的独立 APFS 副本" | The PlayCover game and your home folder must be on the same APFS volume. |
| "公开版组件已更新。请先退出游戏" | You updated BetterMacField while the game was running. Quit the game and start again. |
| Flicker or smearing with MetalFX Temporal | It is experimental. Switch back to Spatial. |
| A setting seems to do nothing | Settings apply once you are in the open world. Options marked 下次启动 need a game restart. |
| An on/off option never takes effect, or the game menu says "不支持的即时设置" | A bug in 0.6.2 and earlier ([#3](https://github.com/Shalistera/BetterMacField/issues/3)). Update to 0.6.3; your saved settings are kept. |
| "请先在 PlayCover 关闭这个游戏的「启用绕过越狱检测」" (turn off Jailbreak Bypass first) | **Enable Jailbreak Bypass** is on for the game in PlayCover. Turn it off under Bypasses, start the game once from PlayCover, quit, then launch from BetterMacField again. |
| The game crashes right at launch | On 0.6.1 or earlier, first make sure **Enable Jailbreak Bypass** is off in PlayCover (see the row above). Then check that the original game still starts from PlayCover. If it does, open an issue. |

**Please do not re-sign the game copy with `codesign` yourself.** That removes its sandbox. The game may start, but the plugin can no longer reach the launcher and nothing works ([#2](https://github.com/Shalistera/BetterMacField/issues/2)).

### Reporting a problem

Open an [issue](https://github.com/Shalistera/BetterMacField/issues) and include:

- your macOS version, PlayCover version, and Global or CN;
- the text from 高级 · 维护 → 复制诊断信息;
- for a crash, the full report from `~/Library/Logs/DiagnosticReports/` (the file starting with `Endfield-`).

### How well tested is it

- **Global** has been played for real on one machine (M1 Max, macOS 27). That does not cover every map, character or fight, or other macOS versions.
- **CN** has only been checked offline.
- **The 0.6.1 frame-drop fix** was confirmed in game on my own build; the public package itself was only checked offline.
- **The 0.6.2 Jailbreak Bypass message** was checked with automated tests and a small test app. It has not been tried with the game itself, and the 0.6.2 package was only checked offline.
- **The 0.6.3 fix for on/off options** was checked with automated tests only. The 0.6.3 package was not run with the game, so it is not yet confirmed that ambient occlusion, contact shadows and reflections render on CN.

The full record is in [validation](docs/validation.md).

### Build it yourself

You need Apple Silicon, macOS 13+, Xcode Command Line Tools and Python 3.9+.

```sh
# Compile the project's own code and run the tests. No game files needed.
python3 bettermacfield.py build
python3 -m unittest discover -s tests

# Build the full app. This needs a rendering export that is not in this repo.
python3 prepare_graphics172.py /path/to/export-containing-character172-scene172-native172
python3 build_release.py
python3 bettermacfield.py check
python3 bettermacfield.py launch
```

- **The repo alone does not produce a working app.** The full package needs shader and compute programs derived from the game. They are not committed here, and `prepare_graphics172.py` only verifies and imports an export you already have. It does not extract anything from a game install.
- **Both regions share one export.** Add `--region cn` or `--region global` to pick the client, for example `python3 bettermacfield.py --region cn check`.
- **Output** goes to `dist/BetterMacField.app`, `dist/BetterMacField-macOS-arm64.zip` and `dist/SHA256SUMS.txt`. Game-derived inputs stay in the git-ignored `build/Graphics172`.
- **The launcher identifies the game by its code, not its signature**: bundle ID, version and build, the Unity UUID, and SHA-256 of the arm64 code section and the metadata. It does not matter how PlayCover signed the install; an unsupported game build cannot be forced through.

More detail: [architecture](docs/architecture.md), [update checklist](docs/update-checklist.md), [usage notes](docs/quickstart.md).

### License

The launcher and integration source are under [MIT](LICENSE). Rendering programs derived from the game, game assets, IPA files, Unity bundles and MOD payloads are not relicensed under MIT. See [NOTICE](NOTICE).

## 简体中文

### 这是什么

在 Apple 芯片的 Mac 上，可以用 [PlayCover](https://github.com/PlayCover/PlayCover) 跑终末地的 iOS 版。能玩，但它还是个手机游戏：画质是手机档，操作靠把按键映射到触屏上。

BetterMacField 是套在这上面的一个启动器，补两件事：

- **操作。** 直接切到游戏自带的键鼠模式，不用再靠 PlayCover 的触屏映射。
- **画面。** 更高的分辨率、MetalFX 超分，光影、远景和草丛更接近电脑版。

它不动你在 PlayCover 里装的那份游戏，而是自己复制一份来跑。想玩原版，从 PlayCover 启动就行。

### 能做什么

| | |
| --- | --- |
| 分辨率 | 720p、1080p、1440p、4K |
| 超分辨率 | MetalFX 空间超分（默认）、MetalFX 时间超分（实验）、游戏自带 TAAU；渲染比例 66.7% / 58.8% / 50% |
| 画质细节 | 阴影清晰度、远景细节（手机默认 / 电脑版中 / 电脑版高）、草丛密度、环境光遮蔽、接触阴影、地面与水面反射、锐化 |
| 角色 | 自阴影、柔和明暗、电脑版高光（实验） |
| 操作 | 键鼠、滚轮缩放镜头、滚轮选交互项、工具转盘 |
| 日常 | 窗口随意缩放、后台省电（切到别的窗口时降到 15 帧）、帧率浮窗、设置实时生效、一键对比原画 |

不用一项项调。先在三个预设里选一个，分辨率和超分再单独选：

| | 流畅 | 推荐 | 极致 |
| --- | --- | --- | --- |
| 阴影清晰度 | 游戏默认 | 中 | 高 |
| 远景细节 | 手机默认 | 手机默认 | 电脑版 · 高 |
| 草丛密度 | 50% | 100% | 100% |
| 环境光遮蔽 | 关 | 开 | 开 |
| 接触阴影 | 关 | 开 | 开 |
| 反射 | 关 | 关 | 开 |

什么都不改的话，默认是 1080p、MetalFX 空间超分、66.7% 渲染比例、推荐预设。

**游戏里的快捷键**

| 按键 | 作用 |
| --- | --- |
| **⌘⌥P** | 打开游戏内设置菜单 |
| **⌘G** | 切回原版画面，再按一次切回来 |
| 滚轮 | 缩放镜头 |
| **Option + 滚轮** | 在多个交互项之间选择 |
| 长按 **R** | 工具转盘 |

⌘G 默认会连超分和远景一起换回去（游戏自带超分 + 50% 渲染 + 手机远景），这样看到的才是真正的"原版"。不想要的话，在「高级」页可以分别关掉。

**这个版本没有的**

- 自定义键位、120 帧解锁、补回缺失的场景植被：旧版客户端上有，还没移到 1.7.2。
- 隐藏 UID、MOD 加载、模型／贴图替换、素材提取：公开版不包含。

### 开始之前

- **Apple 芯片的 Mac，macOS 13 或更新。** 我自己只在 M1 Max + macOS 27 上测过。
- **PlayCover 4.0.0 Pre-release 或更新的 nightly。** 稳定版 3.1.0 不行：它不会加载插件，启动后会卡在「PlayTools 未报告增强插件已载入」。
- **游戏是 iOS 1.7.2**，国际服或国服都可以。启动器会核对游戏的具体版本，对不上就不让启动。游戏更新之后要等这边出新版。
- **国服玩家注意：** 国服只做过离线核对，还没有人真的用它进过国服游戏，请当作未经测试。

### 怎么用

1. 用 PlayCover 装好游戏。在 PlayCover 里这个游戏的设置 →「绕过」中打开 **Block SleepSpamming**，「启用绕过越狱检测」保持关闭（开着它游戏副本启动不了）。先从 PlayCover 正常进一次游戏，把资源下完，然后退出。
2. 从 [Releases](https://github.com/Shalistera/BetterMacField/releases) 下载 `BetterMacField-macOS-arm64.zip`，解压后打开 `BetterMacField.app`。不需要 Python、Xcode，也不用碰终端。
3. 看一下风险提示（见下文），自己决定用不用。
4. 两个服都装了，启动器会让你选；只装了一个就自动选它。
5. 选一个画质预设，点「开始游戏」。先确认没有从 PlayCover 开着同一个游戏。
6. 登录，进入大世界，设置这时候才生效。

几件值得知道的事：

- **第一次启动比较慢。** 启动器在准备它自己的那份游戏副本，之后就快了。
- **第一次打开可能被 macOS 拦住。** 应用是本地签名，没有做 Apple 公证。到「系统设置 → 隐私与安全性」里点允许。
- **设置边玩边改。** 在启动器窗口或 ⌘⌥P 菜单里改，游戏马上跟着变。标了「下次启动」的选项要重开游戏才生效。

### 封号风险

BetterMacField 会往游戏进程里多注入一个模块。PlayCover 本来就不是官方的运行方式，这又在上面加了一层。没有人能保证账号一定安全。启动器在使用前会弹出这条提示，用不用请自己掂量。

### 它动了你电脑上的什么

- **PlayCover 里装的那份游戏保持原样。** 副本放在 `~/Library/Application Support/BetterMacField/PlayCover`（国际服）或 `…/BetterMacField/CN/PlayCover`（国服）。用的是 APFS 克隆，几乎不额外占空间。
- **存档和下载的资源跟原游戏共用。** 不会重复下载，游戏里的设置也都还在。
- **会改 PlayCover 里这个游戏的几项设置**：关掉按键映射，设好分辨率和窗口比例。原来的值启动器会记下来。
- **BetterMacField 自己的设置**在 `~/Library/Application Support/BetterMacField/settings-global.json` 或 `settings-cn.json`。

想卸载：退出游戏，在「高级 · 维护」里点「恢复 PlayCover 设置」，然后删掉应用和 `~/Library/Application Support/BetterMacField`。

### 出问题了怎么办

| 看到什么 | 怎么办 |
| --- | --- |
| 「PlayTools 未报告增强插件已载入」 | PlayCover 太旧。更新到 4.0.0 Pre-release 或更新的版本。 |
| 「…的版本或代码尚未适配」 | 游戏不是 iOS 1.7.2。装对应的版本，或者等这边更新。 |
| 「另一份同服游戏正在运行」 | 从 PlayCover 开的那个还没关，先退掉。 |
| 「无法创建游戏的独立 APFS 副本」 | PlayCover 的游戏和你的用户目录得在同一个 APFS 卷上。 |
| 「公开版组件已更新。请先退出游戏」 | 游戏还开着的时候换了新版 BetterMacField。退出游戏再启动。 |
| 开了 MetalFX 时间超分后画面闪或者拖影 | 它是实验功能，换回空间超分。 |
| 改了设置好像没反应 | 进了大世界设置才生效；标「下次启动」的要重开游戏。 |
| 开关类的选项怎么点都不生效，或游戏内菜单显示「不支持的即时设置」 | 0.6.2 及更早版本的 bug（[#3](https://github.com/Shalistera/BetterMacField/issues/3)）。更新到 0.6.3，原来保存的设置会沿用。 |
| 「请先在 PlayCover 关闭这个游戏的『启用绕过越狱检测』」 | PlayCover 里给这个游戏开了「启用绕过越狱检测」。在「绕过」里关掉，从 PlayCover 启动一次游戏并退出，再用 BetterMacField 启动。 |
| 一启动就闪退 | 0.6.1 及更早版本：先确认 PlayCover 里「启用绕过越狱检测」是关的（见上一行）。再确认从 PlayCover 直接开原版是正常的。原版正常的话，来提 issue。 |

**请不要自己用 `codesign` 给游戏副本重新签名。** 这样会把它的沙盒去掉。游戏也许能启动，但插件再也连不上启动器，所有功能都不会生效（[#2](https://github.com/Shalistera/BetterMacField/issues/2)）。

### 反馈问题

到 [issue](https://github.com/Shalistera/BetterMacField/issues) 里说明情况，并带上：

- macOS 版本、PlayCover 版本、国际服还是国服；
- 「高级 · 维护 → 复制诊断信息」复制出来的内容；
- 如果是闪退，`~/Library/Logs/DiagnosticReports/` 里以 `Endfield-` 开头的那份完整崩溃报告。

### 测到什么程度

- **国际服**在一台机器上（M1 Max，macOS 27）实际玩过。没有覆盖所有地图、角色和战斗，也没测过其他 macOS 版本。
- **国服**只做过离线核对。
- **0.6.1 修的周期性掉帧**在我自己的版本里进游戏确认过；公开安装包本身只做了离线检查。
- **0.6.2 的越狱检测绕过提示**用自动测试和一个小测试程序检查过，没有在游戏本体上试；0.6.2 安装包也只做了离线检查。
- **0.6.3 修的开关类选项不生效**只用自动测试检查过。0.6.3 安装包没有进游戏跑，国服上环境光遮蔽、接触阴影和反射能否正常画出来还没有确认。

完整记录见[验证记录](docs/validation.md)。

### 自己编译

需要 Apple 芯片、macOS 13+、Xcode Command Line Tools 和 Python 3.9+。

```sh
# 只编译项目自己的代码并跑测试，不需要任何游戏文件。
python3 bettermacfield.py build
python3 -m unittest discover -s tests

# 打完整的应用包。需要一份不在本仓库里的渲染导出。
python3 prepare_graphics172.py /path/to/export-containing-character172-scene172-native172
python3 build_release.py
python3 bettermacfield.py check
python3 bettermacfield.py launch
```

- **只克隆仓库打不出能用的应用。** 完整包需要从游戏派生的 shader 和计算程序，这些没有提交到仓库。`prepare_graphics172.py` 只负责校验并导入你手头已有的导出，不会从游戏安装里提取任何东西。
- **两个服共用一份导出。** 命令行加 `--region cn` 或 `--region global` 选服，例如 `python3 bettermacfield.py --region cn check`。
- **产物**在 `dist/BetterMacField.app`、`dist/BetterMacField-macOS-arm64.zip` 和 `dist/SHA256SUMS.txt`。游戏派生的输入留在 Git 忽略的 `build/Graphics172`。
- **启动器认的是游戏代码，不是签名**：bundle ID、版本和 build、Unity UUID，以及 arm64 代码段和元数据的 SHA-256。PlayCover 用什么签名装的都行；没适配的游戏版本没法强行跳过。

更多细节：[架构](docs/architecture.md)、[更新清单](docs/update-checklist.md)、[使用说明](docs/quickstart.md)。

### 许可

启动器和集成部分的源码采用 [MIT](LICENSE)。从游戏派生的渲染程序、游戏美术资产、IPA、Unity 资源包和 MOD 数据不按 MIT 授权，具体边界见 [NOTICE](NOTICE)。

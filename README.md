# 手机投屏 · Windows 启动器

把 Android 手机画面投到 Windows 桌面，鼠标键盘直接操作手机。带一个能改参数的可视化面板，配置存在同目录的 ini 里，不用背命令行参数。

![设置面板](设置面板预览.png)

## 这是什么

一个给 [scrcpy](https://github.com/Genymobile/scrcpy) 套的可视化外壳。

```
手机投屏.hta  ──(拼参数 + 启动)──>  scrcpy.exe  ──(adb)──>  手机
      │
      └── 手机投屏.ini（配置）
```

**没有修改 scrcpy 一行代码**，只是调用它的命令行接口。所以这是封装（wrapper），不是 fork，两者授权互不影响。

## 功能

- 双击出一个设置面板，改完参数点一下就能投屏
- 无边框 / 全屏 / 置顶 / 保活 / 转发声音，勾选即用
- 「用本窗口定位」：把面板拖到想要的位置，一键把面板坐标写成投屏窗口坐标——无边框窗口不能拖，靠这个定位置
- 参数落在 `手机投屏.ini`，记事本可改，也可以直接手改后再开面板
- 启动时自动检测手机是否连接、3 秒后确认投屏真的起来了，失败会告诉你原因
- 顺手恢复 `adb forward tcp:8787`（如果手机上有局域网控制台之类的服务依赖这条转发）

## 前置条件

| 组件 | 说明 |
|---|---|
| scrcpy | `winget install Genymobile.scrcpy`（实测 5.0.1） |
| Android Platform Tools | `winget install Google.PlatformTools`（提供 adb） |
| 手机 | Android 5.0+，打开 USB 调试，首次连接时在手机上点「允许 USB 调试」 |

两个都装完后，`adb` 和 `scrcpy` 应该能在任意终端里直接敲出来。

## 使用

1. 下载或克隆本仓库
2. 双击 `手机投屏.hta`
3. 面板里点「启动投屏」

想放到桌面上更方便，可以右键 `手机投屏.hta` → 发送到 → 桌面快捷方式。快捷方式的目标是 `mshta.exe`，参数填 hta 的完整路径，图标可以借用 `scrcpy.exe` 的。

## 配置项

改 `手机投屏.ini`，或在面板里改完点「保存设置」。

| 键 | 默认 | 含义 |
|---|---|---|
| `MaxSize` | 1152 | 画面宽度上限。**超过 943 窗口就不再变大**——1080 屏幕减去标题栏和边距只放得下 943 |
| `BitRate` | 8 | 视频码率 Mbps，糊了调高，卡了调低 |
| `WinX` / `WinY` | 100 / 60 | 投屏窗口**客户区**左上角坐标 |
| `StayAwake` | 1 | 插着 USB 时手机不自动息屏 |
| `AlwaysOnTop` | 0 | 窗口置顶 |
| `Borderless` | 0 | 无边框。点哪准哪，但不能拖动也不能改大小，关闭按 `Alt+F4` |
| `Fullscreen` | 0 | 启动即全屏 |
| `Audio` | 0 | 转发手机声音到电脑 |
| `CloseAfter` | 1 | 点启动后自动关掉设置面板 |

### 窗口位置怎么定

无边框窗口拖不动，位置只能靠 `WinX` / `WinY`。面板里的**「用本窗口定位」**按钮专门干这个：

1. 把面板拖到你想让手机画面出现的位置
2. 点「用本窗口定位」，X/Y 自动填成面板的坐标
3. 勾「无边框窗口」
4. 保存 → 启动

实测面板客户区在 `34,57` 时点按钮，X/Y 填 `34,57`，启动后无边框窗口客户区就是 `34,57`，零误差。

注意是**左上角对齐**：面板宽 452，画面宽 419，画面右边会比面板窄 33 像素。

## 快捷键

焦点必须在投屏窗口里（先点一下画面）。

| 组合 | 作用 |
|---|---|
| `Alt+F4` | 关闭投屏 |
| `F11` | 全屏切换 |
| `Ctrl+B` | 返回键 |
| `Ctrl+H` | 回到桌面 |
| `Ctrl+P` | 电源键 |
| `Ctrl+Shift+V` | 把电脑剪贴板内容发到手机 |

**修饰键是左 Ctrl。** scrcpy 5.0.1 把默认修饰键从 Ctrl 改成了 `lalt,lsuper`，本项目的启动参数里用 `--shortcut-mod=lctrl` 改回来了。想换回 Alt 就把这个参数改成 `lalt`。

## 踩过的坑

这些都是实测出来的，写在这里省得别人再撞一遍。

**不要加 `--no-mouse-hover`。** 加上之后点击坐标会全乱：点画面正中，手机收到的是 `32,356`（左上方向）。原因是 scrcpy 靠 hover 事件维护鼠标当前位置，关掉之后 down 事件用的是过期缓存。

**无边框时也要传 `--window-x/y`。** 早期版本的判断写反了，勾上无边框就把位置参数吞掉，scrcpy 自己开在屏幕中央，你保存的坐标等于没填。

**手机断开后 scrcpy 可能留下僵尸进程。** 拔线或换设备后，scrcpy 的窗口消失了但 `scrcpy.exe` 进程还挂着（`MainWindowHandle=0`），面板如果只按进程名判断就会误报「投屏已经在跑了」。现在改成同时检查窗口是否真的存在（`tasklist /V` 的窗口标题列），发现这种僵尸会自动 `taskkill` 清掉再启动。
**没有 `Ctrl+W` 关闭。** scrcpy 5.0.1 不认这个组合。要么点标题栏的 X，要么 `Alt+F4`。

**adb 的端口转发会被清掉。** 如果手机上有别的服务依赖 `adb forward tcp:PORT tcp:PORT`，`adb kill-server`、拔插 USB 都会让转发消失，重建：

```
adb forward tcp:8787 tcp:8787
```

本项目的面板在每次启动投屏前会自动补 8787 这条，不需要的话删掉 `手机投屏.hta` 里 `doStart()` 中的 `sh.Run('"' + adbExe + '" forward tcp:8787 tcp:8787', ...)` 那一行即可。

## 上游与致谢

本项目的核心能力来自 **scrcpy**，由 [Genymobile](https://github.com/Genymobile) 开发，作者 [rom1v](https://github.com/rom1v)。

- 项目地址：<https://github.com/Genymobile/scrcpy>
- 许可证：**Apache License 2.0**
- 官方文档：<https://github.com/Genymobile/scrcpy/blob/master/doc/>

没有 scrcpy 就没有这个项目。如果觉得好用，请去给原项目点个 star。

本仓库**不包含** scrcpy 的二进制文件，需要自行安装（见「前置条件」）。如果你要把 scrcpy 一起打包分发，请务必保留其安装目录下的 `LICENSE.txt`，并在你的 README 中注明「scrcpy by Genymobile, Apache-2.0」。

## 许可证

本仓库的封装代码（`手机投屏.hta`、`手机投屏.ini`、文档）采用 [MIT License](LICENSE)。

scrcpy 本体为 Apache License 2.0，与本项目许可互不影响。

## 已知限制

- 仅 Windows（HTA 是 Windows 特有的）
- 无线投屏需要先插一次 USB 跑 `scrcpy --tcpip` 完成配对
- 多显示器场景下 scrcpy 的坐标相对主屏，副屏上需要手动确认位置
- 面板尺寸固定 452×786，改布局要动 HTML 里的 CSS

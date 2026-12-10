# ADB GUI

Windows 图形化的 ADB 工具 —— 用 C++ / Win32 API 写，无第三方依赖，绿色单文件。
这个文件夹是**完全自包含**的：adb、编译器、源码全在里面，拷到别的电脑也能直接用、还能重新编译。

---

## 目录结构

```
ADB GUI\
├── AdbGui.exe        ← 主程序，双击运行
├── README.md         ← 本文件
│
├── ADB tools\        ← adb 相关工具
│   ├── adb.exe
│   ├── fastboot.exe
│   ├── AdbWinApi.dll
│   ├── AdbWinUsbApi.dll
│   ├── sqlite3.exe
│   └── ...
│
├── GCC\              ← 编译器（MinGW-w64 GCC 16.1.0）
│   ├── bin\          ← g++.exe / gcc.exe / windres.exe / ld.exe ...
│   ├── include\      ← 头文件（windows.h、C++ 标准库）
│   ├── lib\          ← 链接库与启动对象
│   └── x86_64-w64-mingw32\
│
└── Code\             ← 源码
    ├── main.cpp          （约 1770 行，全中文注释）
    ├── res.rc            （资源脚本）
    └── AdbGui.manifest   （应用清单：现代控件样式 + 高 DPI）
```

**约 333 MB，其中 GCC 占 318 MB** —— 这是完整的 64 位工具链，为了能离线重新编译。

---

## 怎么用

1. **手机开「开发者选项 → USB 调试」**
2. 插上 USB 线，手机上点「允许 USB 调试」
3. **双击 `AdbGui.exe`**
4. 顶部状态栏显示「已连接 1 台设备 — 序列号」就可以操作了

程序启动时会按顺序找 `adb.exe`：

```
1. AdbGui.exe 同目录下的 adb.exe
2. 同目录下的 ADB tools\adb.exe     ← 本文件夹用的就是这个
3. 上一级的 platform-tools\adb.exe
4. 桌面 platform-tools\adb.exe
5. 系统 PATH 里的 adb.exe
```

找不到会提示你点右上角「选择 adb」手动指定，路径会记进 `AdbGui.ini`（自动生成在旁边）。

---

## 功能

### ① 安装 / 卸载 APK
- **安装 APK…** — 弹文件选择框，选 `.apk` 后执行 `adb install`
- **覆盖安装 -r** — 已存在则覆盖
- **卸载** — 填包名（如 `com.tencent.mm`）后点卸载
- **保留数据 -k** — 卸载但保留应用数据

### ② 电源
| 按钮 | 命令 | 说明 |
|---|---|---|
| 关机 | `adb shell reboot -p` | |
| 重启 | `adb reboot` | |
| Bootloader | `adb reboot bootloader` | 引导程序里的传统 fastboot |
| Recovery | `adb reboot recovery` | |
| **Fastbootd** | `adb reboot fastboot` | **Android 10+ 的用户空间 fastboot**。末尾 `d` = daemon，用来操作动态分区，不是错别字 |

> 把鼠标停在按钮上能看到说明。

### ③ 设备 / 无线
- **设备信息** — `adb devices -l`，结果解析到顶部状态栏
- **截图** — 截图并自动拉回电脑，存到 `screenshots\` 并定位文件
- **电池** — `adb shell dumpsys battery`
- **⚡ 一键无线调试** — 见下节
- **断开无线** — `adb disconnect`
- **连接 / 开 5555** — 手动模式

### ④ 脚本（.sh）
- **选择并运行本地脚本…** — 选本地 `.sh`，自动 `push → chmod → sh 执行`
- **运行设备脚本** — 填设备上的路径，直接 `sh <路径>` 执行
- **root (su)** — 勾选后改用 `su -c "sh <路径>"`

### ⑤ 其他
- **打开 adb 目录**
- **清空日志**
- **实时监控** — 每 3 秒静默查一次设备，插拔时自动刷新状态栏（日志不刷屏）

### 终端模式（底部）
- 左边下拉框：**常用命令**，选中即执行
- 右边输入框：直接敲 adb 参数（可省略 `adb`），**回车即发送**
- **停止** — 终止正在跑的命令（比如 `logcat`）

---

## 一键无线调试

点一下自动完成三步：

```
1. adb shell ip route       → 从 wlan0 那行取手机 WiFi IP
2. adb tcpip 5555           → 让 adbd 监听 TCP
3. adb connect <IP>:5555    → 连上，之后可以拔掉 USB 线
```

### 为什么手动开常常失败

**① 少了 `adb tcpip 5555`** — 最常见。直接 `adb connect` 手机根本没监听 5555。而且这条命令**只能走 USB**，拔了线就开不了。

**② IP 取错** — 手机可能同时有多个地址：

```
192.168.5.11      ← wlan0，WiFi，这个才对
10.183.104.193    ← 流量卡，连不通
```

程序只从 `wlan` 开头的网卡里取。

**③ 手机重启过** — `tcpip 5555` 是临时的，重启就失效。

**④ 和「无线调试」配对混了** — Android 11+ 设置里那个带配对码的走**随机端口**，是另一条路：

| 方式 | 命令 |
|---|---|
| 设置里的无线调试 | `adb pair IP:端口` + 配对码 |
| tcpip 模式 | `adb tcpip 5555` + `adb connect IP:5555` |

**⑤ ping 不通不代表连不上** — Android 默认不回 ICMP，别被误导。

---

## 怎么重新编译

全部用本文件夹里的 GCC，不需要装别的东西。

### 方法一：双击脚本（最简单）

在 `Code\` 里新建 `build.bat`：

```bat
@echo off
cd /d "%~dp0"
set PATH=%~dp0..\GCC\bin;%PATH%
windres res.rc -o res.o || goto :err
g++ main.cpp res.o -o "..\AdbGui.exe" -mwindows -O2 -static -std=c++17 ^
    -lcomctl32 -lcomdlg32 -lole32 -luuid -lshell32 -lgdi32 -luser32 || goto :err
del res.o
echo 编译成功：..\AdbGui.exe
pause
exit /b 0
:err
echo 编译失败
pause
exit /b 1
```

### 方法二：手动命令行

```powershell
cd "C:\Users\27734\Desktop\ADB GUI\Code"
$env:Path = "..\GCC\bin;" + $env:Path

# 1. 编译资源（图标/清单）
windres res.rc -o res.o

# 2. 编译主程序
g++ main.cpp res.o -o "..\AdbGui.exe" -mwindows -O2 -static -std=c++17 `
    -lcomctl32 -lcomdlg32 -lole32 -luuid -lshell32 -lgdi32 -luser32

del res.o
```

参数说明：
- `-mwindows` — 不弹控制台黑框
- `-static` — 静态链接，exe 可单独拷走
- `-O2` — 优化
- `-std=c++17` — 使用 C++17

---

## 实现要点

| 模块 | 说明 |
|---|---|
| `RunAdb()` | 核心：`CreatePipe` + `CreateProcess` 启动 adb，边读边等，支持中途取消，UTF-8 解码 |
| `TaskThread()` | 后台线程执行单条命令，结果用 `PostMessage` 回 UI 线程，界面不卡 |
| `ScriptThread()` | 脚本任务：push → chmod → 执行 |
| `WirelessThread()` | 无线调试：读 IP → tcpip → connect |
| `PanelProc()` | 左侧滚动容器的窗口过程 |
| `WndProc()` | 主消息处理：`WM_SIZE` 自适应、`WM_DEVICECHANGE` 热插拔、`WM_TIMER` 轮询 |

### 左侧面板滚动为什么不会重影

踩过两个坑，最后都解决了：

**1. `SetWindowPos` 要带 `SWP_NOCOPYBITS`**

它默认会把窗口客户区的有效内容「保存下来、移动后再复制回去」，
子控件连续移动时旧像素会叠加成重影。

**2. 面板不能带 `WS_CLIPCHILDREN`**

带了之后，面板擦背景时会**跳过所有子控件占据的矩形**；
而分组框（`BS_GROUPBOX`）、静态文字（`SS_LEFT`）是「透明」的 ——
只画文字、不擦自己的背景，靠父窗口擦底。

结果父窗口不擦、子控件也不擦 → 旧内容永远留在屏幕上，越滚越多层。

正确写法：

```cpp
// 面板样式
WS_CHILD | WS_VISIBLE | WS_VSCROLL          // 不要 WS_CLIPCHILDREN

// 滚动时
SetWindowPos(h, nullptr, x, y - scroll, 0, 0,
             SWP_NOSIZE | SWP_NOZORDER | SWP_NOACTIVATE
             | SWP_NOREDRAW | SWP_NOCOPYBITS);

RedrawWindow(g_hPanel, nullptr, nullptr,
             RDW_INVALIDATE | RDW_ERASE | RDW_ALLCHILDREN | RDW_UPDATENOW);
```

### 中文为什么不会乱码
adb 输出是 UTF-8，程序用 `MultiByteToWideChar(CP_UTF8, ...)` 转换后再显示。

---

## 实测环境

- Windows 11 26200
- MinGW-w64 GCC 16.1.0（UCRT64）
- adb 1.0.41 / 36.0.0
- 设备：Redmi K70 至尊版（`rothko` / `2407FRK8EC` / Android 17 / OS 4.0）
- 无线调试实测：`192.168.5.11:5555` 连接成功，1 MB 文件推送 0.004 秒

---

## 常见问题

**Q：双击没反应？**
A：看看是不是被杀毒软件拦了。exe 是 943 KB 静态编译，没有外部依赖。

**Q：顶部一直显示「未连接设备」？**
A：① 数据线是不是只能充电的线 ② 手机上「允许 USB 调试」点了没 ③ 试试 `ADB tools\adb.exe kill-server` 再 `adb devices`

**Q：无线调试连上了但拔线就断？**
A：`adb connect` 之后不要执行 `adb usb`（那会切回 USB 模式）。另外手机重启后要重新开。

**Q：想换 adb 版本？**
A：把新的 adb 文件放进 `ADB tools\` 覆盖旧的即可；或者点「选择 adb」指定别处的。

**Q：这个程序是谁写的？**
A：那肯定是DeepSeek V4.1Flash 1017啊,毕竟README我都懒得写😅,时代进步咯🙂

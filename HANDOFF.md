# OatClipboard 项目交接文档

> 最后更新：2026-12-11
> 定位：Windows 剪贴板管理器的自研替代品，替代系统 Win+V，解决"复制后内容莫名消失"的问题。
> 仓库：https://github.com/OatmeaILL/OatClipboard （公开）
> 版本备份：`v0.2-softrender` tag（软件渲染旧版），完整仓库 bundle 见第 11 节

---

## 1. 项目概览

- 技术栈：WPF / .NET 10（`net10.0-windows`），**零第三方依赖**
- 命名：程序集与命名空间均为 `OatClipboard`；中文文档里旧名 "MaiCopy" 已全部停用
- 产物：`bin\Release\net10.0-windows\OatClipboard.exe` + `OatClipboard.dll`
- 构建：在项目根目录执行 `dotnet build -c Release`
- 单实例：命名互斥量 `OatClipboard.SingleInstance`；重复启动会给已运行实例发显示事件后退出
- 开机启动：`HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 下的 `OatClipboard` 值，只在进程确为 `OatClipboard.exe` 时才写
- 界面语言：中 / 英双语，默认中文，设置窗口顶部可切换
- 渲染：主面板为**不透明窗口 + `WindowChrome`**，由 DWM 画圆角/阴影，走硬件加速；**不要再把 `AllowsTransparency` 改回 `True`**，那会让 WPF 强制退回软件渲染，高刷屏上明显卡顿（旧版保留在 `v0.2-softrender`）
- 托盘常驻，关闭面板只是隐藏窗口；退出走托盘菜单

---

## 2. 目录结构

```
App.xaml / App.xaml.cs        全局资源、托盘、单实例、Win+V 接管、启动/退出、语言初始化与切换
Core/
  AppPaths.cs                 数据目录（程序目录下 data\）与索引路径
  AppSettings.cs              settings.json（主题、语言、热键、容量、保留天数）
  L10n.cs                     中英文文案表（ZhText / EnText）+ 当前语言 + T()/F() + 语言变化事件
  Entry.cs                    ClipboardEntry 模型与派生展示字段（标题/类型/大小都从 L10n 取）
  HistoryStore.cs             历史唯一数据源：载入/保存/去重/淘汰/回收站/保留天数
  CaptureService.cs           剪贴板内容入库、图片落盘、缩略图补生成
  ClipboardCapture.cs         读取剪贴板为 CaptureDraft
  ClipboardWriter.cs          写回剪贴板，提示文案走 L10n
  SafeFile.cs                 唯一允许触碰文件的地方（缓存删除、另存、资源管理器定位）
  ImageBlobs.cs               位图原图 + 缩略图写入
  FilePreview.cs              图片文件缩略图（最长边 192）
  MessageWindow.cs            消息窗口：剪贴板监听 + 全局热键
  ExplorerHotkeys.cs          注册表 DisabledHotkeys 读写 + 重启资源管理器
  Hotkey.cs                   快捷键预设与显示名
  Log.cs                      文件日志（2 MB 轮转）
UI/
  MainWindow.xaml(.cs)        主面板；ApplyLanguage / RefreshLanguage 负责运行时换语言
  TextWindow.xaml(.cs)        文本查看器
  GalleryWindow.xaml(.cs)     缩略图预览
  SettingsWindow.xaml(.cs)    设置；最上面一段是「语言 / Language」
  ScreenPlacement.cs          Win32 物理像素定位、取消置顶
  InputSender.cs              自动粘贴（SendInput）
  Converters.cs               缩略图/系统图标/相对时间/空串转换器；文件图标优先走 256px Shell 大图标，失败退回 16px；相对时间走 L10n
  ThemeManager.cs             浅色/深色/跟随系统
Tray/
  StartupManager.cs           开机启动（HKCU Run\OatClipboard）
  TrayIconFactory.cs          托盘图标
design/                       设置窗与主面板的界面示意图（HTML + PNG），含硬件加速版 main-hwaccel 与齿轮图标版 main-gear
```

---

## 3. 数据存储

全部位于**程序运行目录**，不写系统盘，不依赖 `%APPDATA%`。

| 文件/目录 | 内容 | 说明 |
|---|---|---|
| `data\index.json.gz` | 历史索引（gzip 压缩 JSON） | 旧版 `index.json` 载入后自动迁移并删除 |
| `data\settings.json` | 配置（主题、语言、热键、清理规则） | 即时保存，字段见 `AppSettings` |
| `data\blobs\` | 位图原图 PNG | 仅"从剪贴板复制的图片"，文件名 32 位十六进制 |
| `data\thumbs\` | 缩略图 PNG | 位图与图片文件条目共用，文件名 32 位十六进制 |
| `data\log.txt` | 运行日志 | 超过 2 MB 轮转为 `log.txt.1` |

索引写入：序列化 → gzip → 写 `.tmp` → `File.Move` 覆盖 → 删除明文索引。中途崩溃只会留下 `.tmp`，下次启动删除。

**重要保护**：`HistoryStore._loaded` 为 false 时禁止写盘。任何只构造了 `HistoryStore` 但没调用 `Load()` 的进程都无法覆盖正式索引（这是踩过坑后加的）。

---

## 4. 历史生命周期

### 4.1 条目类型

| Kind | 含义 | 是否存内容 |
|---|---|---|
| `Text` | 纯文本 | 文本存索引 |
| `RichText` | 富文本 | 文本 + HTML 存索引；RTF 见下 |
| `Image` | 剪贴板位图（截图、右键复制图片） | PNG 存 `blobs` |
| `Images` | 资源管理器复制的图片文件 | 只存路径 |
| `Files` | 资源管理器复制的文件/文件夹 | 只存路径 |

### 4.2 富文本格式策略（对齐 Windows 11 剪贴板历史）

Windows 11 剪贴板历史：每项上限 4 MB，只支持**文本、HTML、位图**，最多 25 条。本项目只借鉴格式策略，不照搬 25 条上限。

- 始终保存纯文本 + HTML；
- RTF **≤ 512K 字符时也保留**（Word 粘贴时内嵌图片更可靠）；
- RTF > 512K 字符时丢弃（HTML 仍保留基本格式）；
- 载入时对同时有 HTML 的超大 RTF 做一次清理。

### 4.3 去重

- 文本/富文本：`SHA256(UTF-8 文本)`
- 文件类：`SHA256(大写路径按字典序排序后以 \n 连接)`，与选择顺序无关
- 位图：`SHA256(PNG 字节)`
- 命中已有条目时只 `Bump` 到最前；**回收站里的条目被重新复制会自动复活**

### 4.4 容量与时间清理

| 规则 | 默认 | 行为 |
|---|---|---|
| `MaxEntries` | 1000 | 超出后最旧的**未置顶**条目移入回收站 |
| `MaxBlobBytes` | 300 MB | 先清回收站旧图片，再清未置顶最旧图片 |
| 回收站上限 | 200 条 | 超出后彻底删除最旧条目（含缓存） |
| `RetentionDays` | 0（关闭） | 超期未置顶条目移入回收站 |
| `TrashRetentionDays` | 0（关闭） | 回收站超期条目彻底删除 |
| `ClearOnStartup` | false | 启动时把未置顶条目移入回收站 |

置顶条目**永不自动淘汰**。时间清理在启动时、修改设置时、以及每 30 分钟的定时器中执行。

---

## 5. 捕获流程

`WM_CLIPBOARDUPDATE` → `MessageWindow` → `CaptureService.HandleClipboardUpdate()`（UI 线程）

读取优先级：

1. 排除标记（`CanIncludeInClipboardHistory=0` / `ExcludeClipboardContentFromMonitorProcessing`）→ 跳过
2. `FileDrop` → 文件/图片文件条目（全部是图片扩展名 → `Images`，否则 `Files`）
3. 图片（PNG 或 Bitmap）→ `Image`
4. 文本 / 富文本

特殊情况：**单个位于临时目录的图片文件 + 剪贴板同时有位图**时优先按图片存，避免临时文件被清理后记录失效。

本程序自己写回的剪贴板内容会被识别（`GetClipboardOwner` 的进程 ID 是自己）并忽略。

---

## 6. 写回与粘贴

- 文本：`UnicodeText`；富文本额外写 RTF（若有）和 HTML（若有）
- 位图：写 `Bitmap` + `PNG` 流
- 文件：写 `FileDrop`，并设置 `Preferred DropEffect = DROPEFFECT_COPY`（只复制不移动）；源路径不存在的项会被过滤并提示
- 单击 / Enter / 数字键：写回剪贴板 → 隐藏面板 → 激活原窗口 → 轮询确认前台后发送 Ctrl+V（最多等 500 ms，确认不了就放弃）
- 右键「复制」只写剪贴板，不自动粘贴

---

## 7. UI 行为

### 界面语言（中英双语）
- 全部界面文案集中在 `Core/L10n.cs`：`ZhText` 和 `EnText` 两个字典，键名完全一致
- `L10n.T("键")` 取文本，`L10n.F("键", 参数…)` 走 `string.Format` 填占位符（两种语言都用 `{0}` 风格）
- 当前语言存 `AppSettings.Language`（`zh` / `en`，默认 `zh`）；启动时 `L10n.SetLanguage(...)`
- 切换链路：设置窗顶部「语言 / Language」→ `App.SetLanguage`（落盘）→ `L10n.SetLanguage` 触发 `LanguageChanged`
  → `App.OnLanguageChanged` 重建托盘菜单（WinForms 菜单是静态文本，必须重建）→ `MainWindow.RefreshLanguage()`
- `MainWindow.RefreshLanguage()`：重设所有静态控件文案 → 遍历条目 `InvalidateLocalizedText()` 清掉标题/副标题/悬停缓存 → `_view.Refresh()` → 重画状态栏
- 卡片里的「置顶 / 更多」提示通过 `PinTooltip` / `MoreTooltip` 依赖属性绑定，DP 变更即刷新
- **新增文案的规矩**：`ZhText`、`EnText` 各加同一个键，代码里 `L10n.T` / `L10n.F` 引用。缺任意一边，对应语言下会直接把键名显示在界面上（不会报错，所以容易漏，改完务必两边都补）
- 已知边界：已打开的文本预览 / 缩略图窗口在切语言后不会即时换，需重新打开；设置窗口自身会立刻刷新

### 主面板
- **窗口形态**：`WindowStyle=None` + `AllowsTransparency=False` + `<shell:WindowChrome>`（CaptionHeight=0、边框 0）。`OnSourceInitialized` 里用 `DwmSetWindowAttribute(DWMWCP_ROUND)` 让 Win11 画圆角，Win10 没有此属性会静默降级为方角；阴影也是系统级的，不再有旧版 12px 透明外圈和自绘 `DropShadowEffect`
- 以鼠标位置为中心显示，淡入 + 轻微上移；贴边退场朝该方向滑出，否则下移淡出；退场途中被重新唤出会直接复位到可见，不重播入场
- 顶栏：搜索默认只露图标，点击展开；右侧为**齿轮形**设置、清空、关闭
- 分类页签：全部 / 文本 / 图片 / 文件 / 置顶 / 回收站，选中指示条用 `RenderTransform` 走合成线程；切页后列表再做 110ms 淡入（`FadeListIn`），内容先换、指示条后动，避免割裂
- 卡片：文本条目不占图标位；图片/文件显示缩略图；多项条目有堆叠底衬 + 数量角标（99+ 封顶）
- 悬停提示：文本 20 行、单行 400 字符；文件最多 20 条路径
- 滚轮平滑滚动：每格 110 px，160 ms 缓出，15 ms 定时器驱动（**不要用 CompositionTarget.Rendering**，会触发渲染重入）
- 右键菜单：复制 / 复制为纯文本 / 展开文本 / 打开 / 缩略图预览 / 另存为 / 置顶 / 在资源管理器中显示 / 移入回收站
- 删除 = 进回收站；Ctrl+Z 连续撤销；回收站内单击恢复

### 子窗口（文本查看器 / 缩略图预览 / 设置）
- 打开时**主面板直接收起**，子窗口不设 Owner，并在 Show 后显式 `HWND_NOTOPMOST`
- 三个子窗口都设 `ShowInTaskbar="False"`，不会在任务栏多出一个图标；从主面板点设置图标进入时走右侧滑入 36px（260ms 缓出）+ 淡入（200ms）
- **失焦自动退场**：`Deactivated` 时若 `Topmost=True` 则保留（置顶是有意钉住），否则关闭。有三重防重入：
  1. `_closing` 标记，关闭流程中不再响应第二次 Deactivated
  2. `_shownAt` 后 200ms 内忽略失活——主面板收起的过渡期会短暂失焦，直接关会"一闪就没"
  3. 真正的 `Close()` 用 `Dispatcher.BeginInvoke` 推到消息循环末尾，避免在 Show/Activate 过程中同步重入
- 设置窗额外有 `_suppressAutoHide`：切「接管 Win + V」会弹系统确认框，弹框期间窗口失焦属正常，不能顺手把自己关掉；用户取消后开关状态按实际结果回填
- 同一条目重复打开只激活已存在的窗口
- 文本查看器：超过 6 万字符自动关闭换行（避免 TextBox 排版几十秒），Ctrl+滚轮调字号
- 缩略图预览：默认加载 N 个（设置项），末尾省略号继续加载；双击用系统默认程序打开；缺失文件标红"（已不存在）"。**非图片文件**走 `IShellItemImageFactory` 请求 256×256 Shell 大图标（`SIIGBF.IconOnly | BiggerSizeOk`），失败才退回 `SHGetFileInfo` 的 16×16 小图标——旧版直接拉伸 16px 图标所以预览很糊；主面板列表卡片的小图标仍是 16px（只占 28px，兼顾性能）

### 托盘
- 打开面板 / 设置… / 清空未置顶的历史… / 退出
- 退出时若接管着 Win+V 会二次确认（退出后 Win+V 无响应）

---

## 8. 安全边界（不得突破）

1. 只删除 `data\blobs`、`data\thumbs` 中**本程序生成**、文件名为 32 位十六进制 + `.png` 的缓存
2. 绝不删除、移动、重命名用户的任何文件
3. 文件类条目只存路径，不读取、不复制内容
4. 另存图片/文件只在用户通过系统对话框选定路径后写入；同名文件自动加 `(1)`，**绝不覆盖**
5. 清理无主缓存只在本程序缓存目录内进行，文件名不合规直接拒绝
6. 索引损坏时备份为 `.bad`，不覆盖

---

## 9. 已知限制

- 4M 字符文本打开仍需数秒（TextBox 排版成本），可考虑分块加载
- 文件类条目只是指针，源文件移动/删除后会标红失效（不是缓存过期）
- 位图条目没有源文件，缓存删除后无法恢复
- 搜索每个按键最多扫描 5 万字符 × 条目数
- 缩略图预览每次打开都会重新解码（未做跨窗口缓存）
- 富文本的 RTF 只保留 ≤512K 的副本，超大 RTF 粘贴时依赖 HTML，内嵌图片可能丢失
- 英文界面在数量为 1 时仍显示 `1 items` / `1 files`，单复数没单独处理（中文无此问题）
- 已打开的文本预览 / 缩略图窗口切语言后不即时换，要重新打开（主面板、设置、托盘即时生效）
- **高刷屏动画封顶 60fps**：WPF 的 `DoubleAnimation` 走 60Hz 渲染时钟，180Hz 屏用不满。这是架构限制，不是掉帧。硬件加速只解决软件渲染导致的卡顿，不提高这个上限
- 滚动同样受 WPF 时钟约束；不能用 `CompositionTarget.Rendering` 逐帧推滚动——在渲染回调里改滚动位置会触发渲染重入（见第 7 节）
- Win10 没有 `DWMWCP_ROUND`，无边框窗口在那边是方角；Win11 才是圆角
- 主面板不再有自绘大阴影和 12px 透明外圈，改为系统级阴影、贴边显示（换取硬件加速）

---

## 10. 构建、运行与自测

```powershell
# 构建（先结束运行中的进程，否则 exe 被锁）
Stop-Process -Name OatClipboard -Force -ErrorAction SilentlyContinue
dotnet build -c Release

# 给没有 .NET 10 Desktop Runtime 的电脑做自包含单文件（67MB，ARM 设备把 win-x64 换成 win-arm64）
dotnet publish -c Release -r win-x64 --self-contained `
  -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true

# 框架依赖发布：只有 152KB，程序本体，目标机需装 .NET 10 Desktop Runtime
dotnet publish -c Release -r win-x64 --self-contained false

# 启动并查看日志
Start-Process ".\bin\Release\net10.0-windows\OatClipboard.exe" -ArgumentList "--show"
Get-Content ".\bin\Release\net10.0-windows\data\log.txt" -Tail 20 -Encoding UTF8
```

程序必须放在**有写权限**的目录（历史存在 exe 旁的 `data\`），放 `C:\Program Files` 会写不进去；程序启动时会检测并弹提示。

自测存储逻辑时**必须隔离数据目录**，否则会覆盖真实历史：

```powershell
$tmp = 'E:\...\obj\testdata\'
New-Item -ItemType Directory "$tmp\data" -Force | Out-Null
[System.AppDomain]::CurrentDomain.SetData('APP_CONTEXT_BASE_DIRECTORY', $tmp)
# 之后再 LoadFrom OatClipboard.dll
```

常用手段：反射调用私有方法（`BindingFlags 'Instance,NonPublic'`）、`RenderTargetBitmap` 渲染窗口后按像素检查配色、`GetWindowLong(GWL_EXSTYLE)` 检查 `WS_EX_TOPMOST`。

---

## 11. 事故记录与防护

**2026-12-10 误删缓存事故**：测试脚本构造了真实 `HistoryStore` 但未 `Load()`，保存定时器把 3 条测试数据写成正式索引；下次启动时无主缓存清理按该索引删除了 100 个缓存文件，丢失 19 条位图记录、文件条目缩略图被重建。

已加的防护：

1. `_loaded` 门闩：未完成 `Load()` 禁止写盘
2. 载入时统计并记录被跳过的无效条目数量
3. 缩略图文件丢失时自动重建（不再只看 `Preview` 是否为空）

教训：**任何触碰存储的测试都必须在隔离目录进行**。

**2026-12-11 子窗口关闭重入事故**：给子窗口加"失焦自动退场"后，窗口在 Show/Activate 过渡期被重复判定失焦，关闭过程中又调了一次 `Close()`，界面线程抛 `InvalidOperationException: 在窗口关闭期间无法…`。防护见第 7 节子窗口部分：`_closing` 标记 + 200ms 显示缓冲 + `Dispatcher.BeginInvoke` 延迟关闭；设置窗另有 `_suppressAutoHide` 覆盖系统确认框弹窗期。

### 版本备份与回退

硬件加速改造前做了双重备份，改动不满意可回退：

- Git tag：`v0.2-softrender`（软件渲染 + 自绘阴影旧版）
- 完整仓库 bundle（含全部分支和 tag）：`E:\Programming\xioamaipian\OatClipboard-backup-20261211-0006.bundle`

```powershell
# 查看差异 / 临时比对
git diff v0.2-softrender..HEAD -- UI/MainWindow.xaml

# 整版回退（注意会丢掉回退点之后的改动，先确认工作区干净）
git checkout v0.2-softrender -- .
```

---

## 12. 关键常量速查

| 常量 | 位置 | 值 |
|---|---|---|
| 文本上限 | `ClipboardCapture` | 4,000,000 字符 |
| 富文本每格式上限 | `ClipboardCapture` | 500,000 字符 |
| 保留 RTF 上限 | `ClipboardCapture` / `HistoryStore` | 512K 字符 |
| 位图上限 | `ClipboardCapture` | 64 MB |
| 缩略图最长边 | `ImageBlobs` / `FilePreview` | 192 px |
| 回收站条数上限 | `HistoryStore` | 200 |
| 搜索防抖扫描 | `Entry` | 前 20,000 字符摘要 |
| 滚动步长/时长 | `MainWindow` | 110 px / 160 ms / 15 ms tick |
| 卡片高度 | `MainWindow.xaml` | 72 px |
| 默认界面语言 | `AppSettings.Language` | `zh`（可选 `en`） |
| 子窗口失焦保护 | 三个子窗口 | 显示后 200 ms 内忽略失活；关闭走 `BeginInvoke` |
| 设置窗滑入 | `SettingsWindow` | 36 px / 260 ms 缓出 + 淡入 200 ms |
| 切页列表淡入 | `MainWindow.FadeListIn` | 110 ms，从 0.55 到 1 |
| 预览大图标 | `FileIconConverter` | 256 × 256（失败退回 16 × 16） |
| DWM 圆角属性 | `MainWindow.OnSourceInitialized` | `DWMWCP_ROUND = 2` |

---

## 13. 后续可做

1. 为文本查看器做分块加载，彻底解决超大文本打开慢
2. 富文本改为独立文件存储（索引更小、保留完整格式）
3. 缩略图预览跨窗口缓存
4. 设置项增加每批预览数量之外的显示密度选项
5. 搜索改为后台索引，避免逐条全文扫描
6. 英文单复数：数量为 1 时用单数文案（`1 item` 而不是 `1 items`）
7. 让已打开的子窗口也响应语言切换（订阅 `L10n.LanguageChanged`）
8. 高刷动画：把入场/退场改为 `CompositionTarget.Rendering` 手动逐帧驱动（可跟随 180Hz），**滚动不要用它**（渲染重入）；当前 WPF Timeline 动画仍是 60fps 上限
9. 主面板列表卡片的小图标从 16px 提到 48px（预览窗口已经是 256px）

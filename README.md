# 造语输入法

> Android 独立造语输入法 · 三套内置键盘 + 无限扩展语言 · 全本地词库 · 无网络

当前版本：**4.0（versionCode 36）**

## 目录

0. [快速开始（安装与启用）](#sec-0)
1. [定位](#sec-1)
2. [基本信息](#sec-2)
3. [总体架构](#sec-3)
4. [输入法生命周期与输入链路](#sec-4)
5. [语言键盘与多语言](#sec-5)
6. [造语输入](#sec-6)
7. [中文输入](#sec-7)
8. [英文与符号输入](#sec-8)
9. [候选、Shift 与手势](#sec-9)
10. [打词模式与词库](#sec-10)
11. [配置导入导出](#sec-11)
12. [数据存储](#sec-12)
13. [字体与界面](#sec-13)
14. [兼容与性能](#sec-14)
15. [工程与构建](#sec-15)
16. [更新记录](#sec-16)
17. [实现细节（2.8.1 起，面向二次开发者）](#sec-17)
18. [致谢](#sec-18)

<a id="sec-0"></a>

## 0. 快速开始（安装与启用）

1. **安装**：下载发布包 `zaoyu-v4.0.tar.gz`，解压后安装 `造语输入法-4.0.apk`（需要 Android 7.0 及以上；首次安装要允许「安装未知来源应用」）。
2. **启用**：系统设置 → 语言和输入法 → 造语输入法 → 打开「启用」。
3. **设为默认**：系统设置 → 语言和输入法 → 默认键盘 → 选择「造语输入法」；也可以在任意输入框点键盘上的「语言」键，长按「语言」键则打开系统输入法选择器来切换。
4. **打开设置页**：系统设置 → 语言和输入法 → 造语输入法 → 设置，或直接点桌面上的应用图标；4.0 起也可以在没有预输入时点候选栏最右侧的圆形设置键直接进入。设置页底部是悬浮导航岛，分「语言」「数字」「其他」「重置」四屏（见 5.4）。
5. **首次启动**：全新安装会先选键盘模板（拉丁 / 西里尔 / 希腊 / 阿拉伯），再选输入方案（① 字符输入 ② 编码输入）；两步完成后静默写入本机配置，键盘立即生效。从旧版本升级的用户不会看到这个页面，原有配置与词库原样保留。

> 造语输入法没有网络权限，词库、字体、配置与词频全部只留在本机。

<a id="sec-1"></a>

## 1. 定位

造语输入法是一款面向造语 / 人造语言（conlang）的 Android 输入法。它不是通用拼音输入法的换皮：核心是让使用者把自造字母、标点与符号直接做成键盘按键，并在同一套输入法内切换造语、中文、英文三套键盘。

- **造语**：自定义字符键盘，按键可改成任意 Unicode 符号，适合自造文字、转写方案与特殊标点。
- **中文**：全拼 / 小鹤双拼，内置本地中文词库，用于给造语词写释义或日常中文输入。
- **英文**：标准 QWERTY，用于 ASCII 草稿、代码、网址与英文输入。

本产品为原创产品，键盘模型、打词模式、词库与配置体系均为项目自有实现。应用完全离线，没有 `INTERNET` 权限，不收集、不上传输入内容。

**适合谁**：正在设计自己语言（文字 / 音标 / 转写方案）的人；想给自造语言做一套专用键盘的人；需要在没有网络的场合写中文释义的人；以及希望用一套键盘同时处理造语、中文与英文的人。

<a id="sec-2"></a>

## 2. 基本信息

| 项目 | 内容 |
|---|---|
| 应用名 | 造语输入法 |
| 包名 | `com.conlang.ime` |
| 版本 | 4.0（versionCode 36） |
| 系统要求 | Android 7.0+（minSdk 24，targetSdk 34） |
| 架构 | 纯 Java，无 native 库，不区分 arm / x86 |
| 安装包 | 约 4.99 MiB（5,227,943 字节），其中约 96% 是中文词库 |
| 内置词库 | `assets/dict.txt`，约 11 MiB（11,376,073 字节），525,103 行 |
| 权限 | 读写外部存储、`MANAGE_EXTERNAL_STORAGE`（仅外部目录模式使用）；无网络权限 |
| 数据目录 | 应用私有目录，或外部 `ConlangKey` 目录 |
| 诊断日志 | 崩溃堆栈与启动打点写入 `/sdcard/zaoyu_trace.log`、`/sdcard/zaoyu_crash_log.txt`（见 12.1） |
| 应用入口 | 桌面图标；或系统设置 → 语言和输入法 → 造语输入法 → 设置 |
| 签名 | AOSP testkey（公开测试密钥） |

<a id="sec-3"></a>

## 3. 总体架构

项目是单体 Android 应用，主要代码位于 `com.conlang.ime`：

| 类 | 职责 |
|---|---|
| `ConlangImeService` | 输入法服务：输入生命周期、 composing、候选、语言切换、符号面板、删除 / 回车 |
| `KeyboardView` | 自绘键盘：键帽、候选栏、Shift 预览、数字与符号页、快捷符号、触摸与手势 |
| `KeyboardConfig` | 配置模型：语言列表 `languages`（每项含 id / 名称 / 输入方案 / 布局 / 行高 / 模板）+ 当前语言下标、长按时间、拼音模式、打词模式、释义字号与间距、空白占位符；旧版 `conlang / chinese / english` 字段只作为读写兼容层 |
| `DefaultLayouts` | 造语 / 中文 / 英文三套内置语言与默认布局、四套模板语言（拉丁 / 西里尔 / 希腊 / 阿拉伯）的构造 |
| `DictEngine` | 内置中文词库加载与前缀查询 |
| `ConlangDictEngine` | 用户造语词库：解析、前缀查询、词频统计、增删与保存 |
| `CodeDictEngine` | 3.2 新增：编码输入语言的编码表 —— 每语言一份 `codes_<语言id>.txt`，按 `<编码><1~5 空格或 tab><上屏符号>[<1~5 空格或 tab><中文释义>]` 解析、前缀查询、增删与导出 |
| `ConfigStore` | 用 SharedPreferences 保存 JSON 配置 |
| `ConfigCsv` | 配置与全部语言布局（含数字与符号页）的 CSV 导出 / 导入与校验；多语言信息走向后兼容的扩展 `SETTING` 行 |
| `DataStorage` | 应用私有目录 / 外部 `ConlangKey` 目录切换与迁移 |
| `FontManager` | TTF / OTF / TTC 导入、校验、缓存与系统字体回退 |
| `SymbolData` / `SymbolPanelView` | 符号分类数据与符号大全面板 |
| `SettingsActivity` | 设置主页、键盘预览、按键编辑、词库与存储管理 |
| `ImePickerActivity` | 系统输入法选择器的兜底入口 |
| `Theme` | 2.8.1 新增：全局主题（亮色 / 深色）配色，三套键盘、符号面板、设置页、弹窗与预览统一取色 |
| `SettingsPages` | 3.9.6 新增：设置页四屏（语言 / 数字 / 其他 / 重置）与底部悬浮导航岛（`IslandBar` / `HaloDrawable` / `IconView`） |
| `SettingsActionBridge` | 3.9.4 新增：把 `KeyMask` 等子模块的回调适配成设置页统一的弹窗动作 |
| `KeyMask` | 3.9.4 新增：按键「假面」的编辑与键帽显示 |
| `EntryLists` | 3.9.1 新增：造语词条 / 编码条目的列表弹窗（`CappedScrollView` 限高） |
| `KeyStats` | 3.9.9 新增：击键次数统计（`key_stats.txt`），带防抖写盘 |
| `CandUI` | 4.0 新增：候选栏自绘扩展——两端留白、溢出时的下拉箭头与展开候选面板、无预输入时的圆形设置键（`classes3.dex`） |
| `SymbolOrder` | 4.0 新增：符号大全的顺序与使用频率——分类顺序、分类内符号顺序、上屏次数统计与「按使用频率排序」开关，存于 `symbol_panel` SharedPreferences（`classes3.dex`） |
| `SymbolEditor` / `SymbolEditorView` | 4.0 新增：「数字」屏的符号大全编辑区——按键盘样式渲染，支持长按拖动分类与符号排序，以及频率开关（`classes3.dex`） |
| `CodeWords` | 4.0 新增：编码模式的词库匹配——把编码字母串按编码表解析成上屏符号串，再用符号串查词库，候选追加在编码表候选之后；词条没填中文释义时按编码表各段含义自动拼出默认释义（`classes3.dex`） |
| `ThemeToggle` | 3.9.3 新增：深浅色同窗口切换（截图 → 翻转主题 → 重建界面 → 圆形揭开 + 恢复滚动位置） |
| `CrashLogApp` | 3.9.3 新增：Application 级全局异常捕获与启动打点，写诊断日志 |

```text
SettingsActivity ── ConfigStore ── KeyboardConfig
       │                              │
       ├── ConfigCsv                  ├── DefaultLayouts
       │                              └── DictEngine / ConlangDictEngine / CodeDictEngine
       ├── SettingsPages（3.9.6 四屏 + 悬浮导航岛）
       ├── KeyMask（3.9.4 假面）/ EntryLists（3.9.1 词条·编码列表）
       └── KeyStats（3.9.9 击键统计）
ConlangImeService ── KeyboardView ── CandUI（4.0 候选栏扩展）
       │                  │
       └── SymbolPanelView / FontManager / DataStorage
CrashLogApp（Application，全局兜底 → zaoyu_trace.log）
```

<a id="sec-4"></a>

## 4. 输入法生命周期与输入链路

### 4.1 生命周期

- `onCreate()`：读取配置，初始化中文词库与造语词库，创建键盘视图与符号面板。
- `onCreateInputView()`：用 `FrameLayout` 承载 `KeyboardView` 与 `SymbolPanelView`，绑定按键、候选、符号与打词开关监听。
- `onStartInputView()`：重新读取配置与词库，清空 composing，复位 Shift 与候选，按当前语言刷新键盘。
- `onFinishInput()`：清空 composing 与候选，结束当前输入会话。
- `onDestroy()`：释放视图、计时器与词库引用。

### 4.2 一次按键的链路

```text
触摸 KeyboardView
  → 命中按键 / 候选 / 数字与符号页 / 符号面板
  → OnKeyActionListener
  → ConlangImeService.onCharKey / onFunctionKey
  → 追加 composing 或直接 commitText
  → refreshCandidates()
  → DictEngine / ConlangDictEngine 查询
  → KeyboardView.setCandidates()
  → 候选栏重绘
```

### 4.3 状态与行为

- **composing**：打词模式、拼音（中文）与编码输入下，单个字母（3.7 起不限 ASCII，西里尔 / 希腊 / 阿拉伯字母同样进入 composing）进入 composing；其他字符先提交首候选，再提交该字符。
- **组码先上屏（3.6）**：进入 composing 的字母会以带下划线的 `setComposingText` 文本实时显示在输入框里（已打的字母先上屏），候选词语列在下方候选栏；点候选 / 空格 / 回车时用 `commitText` 提交，直接把输入框里的组码字母替换成上屏内容；退格删掉组码最后一个字母；切换语言、关闭打词模式、切换输入框时未选完的字母会被丢弃（不留在输入框里）。
- **空格**：composing 非空时提交首候选；否则提交一个空格。
- **删除**：composing 非空时删 composing 末字符；否则删除输入框前一个字符；长按连续删除。
- **清空**：删除键按住上滑，弹出确认后清空当前输入框全部文字。
- **回车**：先提交 composing；再按 `imeOptions` 执行搜索 / 发送 / 完成等编辑器动作，否则换行。
- **语言键**：单击按语言列表顺序循环（默认「造语 → 中文 → 英文 → 造语」，添加新语言后按「当前语言下标 + 1 取模」依次轮换全部语言）；长按调起系统输入法选择器。
- **拼音键**：仅在中文键盘显示，切换全拼 / 小鹤双拼，选择会被保存；默认使用全拼。

<a id="sec-5"></a>

## 5. 语言键盘与多语言

### 5.1 默认布局

| 键盘 | 默认布局 | 底排 |
|---|---|---|
| 造语 | 4 排自定义字母键（a/e/i/o/u/m/n 等） | `，`、语言、空格、换行 |
| 中文 | QWERTY 4 排 | `拼`、语言、空格、换行 |
| 英文 | QWERTY 4 排 | `123`、语言、空格、换行 |

### 5.2 按键模型

每个按键由 `KeyDef` 描述：

- `normal`：普通状态字符；
- `shifted`：Shift 后字符；
- `variants`：字母变体列表，用 `|` 分隔；长按该键时弹出供选择；
- `variantsShifted`（3.1）：与 `variants` **按 `|` 下标一一对应**的 Shift 后变体列表；某一项留空表示沿用同下标的普通变体；
- `mask`（3.9.4，假面）：可选，该键在键盘上**显示**的内容；为空表示按 `normal` / `shifted` 显示。只影响显示，不影响实际输入；
- `type`：`CHAR` 字符键 / `FUNC` 功能键；
- `func`：功能类型；
- `weight`：宽度权重，用于空格等加宽按键。

功能类型包括：

`NONE`、`SHIFT`、`BACKSPACE`、`ENTER`、`SPACE`、`LANGUAGE`、`SWITCH_PINYIN`、`COMMA`、`PERIOD`、`QUESTION`、`EXCLAM`、`TAB`、`DIGITS`，以及 3.1 新增的 `WORDMODE`（打词模式开关）、`SYMBOLS`（打开符号大全）、`PAGE_BACK`（关闭数字与符号页）、`QUICK_COL`（数字与符号页的快捷符号列）。

3.1 起「数字与符号页」也是一份 `Layout`（`KeyboardConfig.numberLayout`），键位模型与主键盘完全一致：`CHAR` 键输出 `normal` 字符；`FUNC` 键按上表映射成删除 / 空格 / 回车 / 符号大全 / 返回 / 快捷符号列；旧配置没有这一项时自动落到内置的 `DefaultLayouts.numberPage()`。

### 5.3 主页编辑

- 在预览中点击任意按键，可修改普通字符、Shift 后字符、按键类型、功能与宽度。
- **字母变体（3.1 起成对编辑）**：勾选「字母变体」后，每一组变体有「普通」与「Shift 后」两个输入框（「字母变体① · 普通」「字母变体① · Shift 后」……），下方「＋ 添加字母变体」按钮每点一次增加一组；Shift 后留空即沿用普通变体。保存时两组分别用 `|` 连接、按同一非空顺序对齐写入 `variants` 与 `variantsShifted`。
- **按键移动与行列增删（3.1）**：编辑弹窗里新增「左加一键」「右加一键」「删除本键」，以及「← 左移」「右移 →」（同排与相邻键交换）、「↑ 上移」「↓ 下移」（把本键移动到相邻排的同列位置，列号超出时落到排尾）和「删除本排」；移动后会保存、刷新预览并自动重新打开当前键的编辑框。主页按钮行改为「顶部加一排」「底部加一排」「删除末排」，**顶部也能加键了**。
- **假面（3.9.4）**：「编辑按键」弹窗底行左侧有一个圆形强调色 🎭 按钮，点开二级弹窗（一句说明 + 一个输入框），单独设置该键在键盘上**显示**的内容——任意字符、emoji 或多个字符都行，例如把输入 `:/-` 的键显示成 💢，或把 `q` 显示成 `ⓠ`。实际输入仍取「普通符号 / Shift 后符号」，候选、编码、变体都不受影响；留空并确定即恢复默认显示。假面在点「保存」时写入按键；键盘、数字与符号页和设置页的键盘预览都按假面显示。
- **数字与符号页可编辑（3.1）**：主页新增「数字与符号页」预览（123 键打开的那一页），点击其中按键进入同一个编辑弹窗（标题显示「编辑数字符号页（第 R 排第 C 键）」）；标空标签 + 功能「快捷符号列（数字与符号页）」的键就是可滚动快捷符号槽。
- 造语、中文、英文三套键盘的行高各自独立，默认 46 dp，范围 20–120 dp。
- 长按预览时间默认 360 ms，范围 20–5000 ms。
- 布局与数据的恢复、清空集中在「重置」屏，见更新记录 3.9.6。

### 5.4 语言键盘与添加语言（3.2 新增，3.4 改为可排序 / 可删除的列表）

设置页顶部的语言键盘框（旧称「键盘布局」，3.2 起统一叫**语言键盘**）显示当前正在编辑的语言名称（编码输入语言名称后带「（编码输入）」后缀），右侧是 `▾`。点击它弹出**自绘的语言键盘列表弹窗**（3.4 起不再使用系统 `Spinner` 浮层）：

- 每行：左侧语言名称（当前编辑的那一行后面标「· 当前」）、右侧灰色 **`≡`（三条杠，按住拖动调整顺序）**、最右红色 **`×`（删除语言，二次确认）**；
- 点一行即切换为当前编辑语言并关闭弹窗；
- 按住 `≡` 上下拖动：被拖行套淡绿底 + 强调色描边，落点行套强调色描边，松手后语言顺序生效并提示「已调整「名称」的顺序（第 N 位）」，弹窗自动按新顺序重新打开；**语言键（Lang）的循环顺序、配置导出的语言顺序、`currentLanguageId` 全部同步跟随**；
- 红色 `×`：只对新增语言显示（内置的造语 / 中文 / 英文不可删，至少保留一种语言）；点它弹出确认框「删除语言」，确认后删除该语言及其布局与行高设置并回到设置页；若是编码输入语言，编码表文件 `codes_<语言id>.txt` 保留在数据目录里，不会一起删除；
- 列表末尾用分隔线隔开一项 **「＋ 添加语言」**（强调色）。

点「＋ 添加语言」进入与首次启动相同的四模板选择页（标题为「添加语言 · 选择模板」，见「首次启动模板」小节），流程分两步：

1. **选模板**：拉丁字母 / 西里尔字母 / 希腊字母 / 阿拉伯字母（`assets/templates/*.csv`）。
2. **选输入方案**：弹出自绘圆角选择框，下面两个按钮 ——
   - **① 字符输入**：按键直接上屏，和内置英文键盘一样，不组成 composing；
   - **② 编码输入**：逐字符键入编码，候选栏列出匹配的「上屏符号」，下方小灰字显示「中文释义」，选候选后上屏的是符号。

   弹窗左下角（与「取消」同一行）有一个灰色圆圈内带 `?` 的图标，点它弹出「输入方案说明」，解释两种方案各自怎么打字、编码表怎么写（3.3 起问号键为灰色、无旁边的说明文字）。

选好后新语言**追加到语言列表末尾并立即切换为当前语言**（旧语言原样保留，互不影响），id 自动取 `L1`、`L2`……，名称取模板名并在重名时自动加序号；行高默认 46 dp，可在「键盘高度」里和其他语言一起分别调节。

- **语言键盘框与列表（3.2 修复显示，3.4 改为自绘列表）**：输入框式圆角盒（`inputBg` + `inputStroke`，左内边距 14 dp、右侧 `▾` 箭头 `Theme.textMuted`），文字不再贴边、箭头不再缺失；展开后的列表是自绘圆角弹窗（`dialogBg` + `dialogStroke`），行内 `≡` 拖动排序、红色 `×` 删除、末尾「＋ 添加语言」，亮色 / 深色样式一致。
- **无限语言并存**：`KeyboardConfig.languages` 是 `List<Language>`，语言数量没有上限；语言键按列表顺序循环，`currentLanguageId` 记录当前语言。
- **设置页四屏结构（3.9.6 起）**：页面底部有一个带晕影的悬浮导航岛，把设置分成四屏——「语言」（语言键盘、当前语言名称、键盘编辑与预览、打词模式、编码表、造语词库、数据存储、配置导入导出）、「数字」（数字与符号页编辑、符号大全顺序编辑）、「其他」（词频统计、击键统计、字体、自定义强调色）、「重置」（各类重置与清除，每项两次确认）。平时当前屏用强调色的浅色药丸（与键盘功能键同色）加页名表示，药丸上的图标与文字用更深的强调色，其余项只显示黑白图标。**按住导航岛时四项的图标都显示出来，但只有药丸所在（重叠超过 50%）的那一项露出页名**，其余三项仍只有图标，不再出现四个页名同时展开的杂乱感。药丸位置代表当前进度，既能点按也能按住拖动：按住后药丸落在手指按下的那一项，随后手指移动时药丸**无级跟随手指**（不吸附到页中心）；拖动中只要药丸与某一项标签的重叠面积超过药丸面积的 50%，那一项立即以更深的强调色显示并露出页名，作为预选中提示；松手后吸附到这一项并切换，若始终没有超过 50% 则回到原来的屏。悬浮岛外围有一圈向外渐隐的晕影。编码输入语言时「打词模式与中文释义」区块显示在「编码表」上方，其余情况区块顺序不变。打词模式开关、释义大小 / 间距滑杆和造语词库是作用于内置「造语」的全局设置，任何语言下都显示（编码输入语言下词库按「上屏符号串 含义」的规则参与候选，见 6 节编码输入）；只有「编码表」区随当前语言是否为编码输入而变化。
- **打词模式适用范围（3.7）**：不再限定内置「造语」，任何字符输入语言在开启打词模式后，键入字母都会组码并在造语词库里做前缀匹配；拼音与编码输入不受影响。
- **向下兼容**：旧版（≤3.1）的 JSON 配置与 CSV 配置导入后自动还原为内置三语言（造语 / 中文 / 英文），布局、行高、打词模式、数字与符号页、字母变体全部保留。

<a id="sec-6"></a>

## 6. 造语输入

造语键盘是项目的核心。每个字符键都可以改成任意 Unicode 字符，因此不局限于拉丁字母：自造字母、国际音标、数学符号、标点、特殊组合字符都可以直接上键。

- 普通点击输出 `normal`；
- Shift 状态输出 `shifted`；
- 长按字符键：若该键配置了字母变体，按键上方弹出变体条（**2.9 起同时保留 Shift 预览气泡**：气泡贴按键上方，变体条排在气泡上方，上方放不下时改放按键下方），滑到变体条选变体、上滑到气泡则进入 Shift 就绪；未配置变体时只显示 Shift 后字符预览；
- 按住上滑后松手，直接输出 Shift 后字符（变体键同样适用）；
- 没有单独设置 Shift 后字符时，回退为普通字符。

Shift 为三态：单击一次为单次 Shift，双击为锁定 Shift，再按一次关闭。

### 造语词条格式

用户词库文件为 `conlang_dict.txt`，每行一条，支持两种写法混写：

```text
abc 吃饭
ghi   洗碗
asd
```

- `造语词 + 1~5 个空格或 Tab + 中文释义`；
- 只写造语词、不写释义也可以；
- `#` 开头的行视为注释；
- 释义为空时，候选以 `○` 占位；
- 点选候选一律上屏造语词本身。

### 编码输入（3.2 新增输入方案）

编码输入是给「有编码体系的语言」准备的输入方案（例如汉字式编码、音节码）：键盘上敲的是编码字母，上屏的是对应符号。

- 每个编码输入语言有自己的一份编码表：数据目录下的 `codes_<语言id>.txt`（如 `codes_L1.txt`）；内置三语言不需要编码表。
- 行格式规范：

```text
<编码><1~5 个空格或 tab><上屏符号>[<1~5 个空格或 tab><中文释义>]
```

  - 编码与上屏符号之间必须是 1~5 个空格或 tab，超过 5 个视为无效行；
  - 中文释义可省略；`#` 开头的行是注释；自动跳过 BOM 与空行；全角空格按半角空格处理。
  - 示例：

```text
wq    我    第一人称
ni    你
hm    们
```

- 输入体验类似**逐字符输入的打词模式**：键入的 ASCII 字母进入 composing（统一转小写），每次键入都按编码前缀在编码表里查；候选格显示「上屏符号」，候选上方的小灰字显示「中文释义」（无释义时按「显示空白占位符」开关显示 `○` 或留空），候选格同样受 46–128 dp 限宽与横向滑动约束。
- **编码模式的词库（4.0 新增）**：编码模式下不再套用字符输入模式的词语逻辑，词库条目改成「编码对应的上屏符号串 + 空格 + 含义」，例如编码表是 `ni 1 你`、`hao 2 好` 时，词库写成 `12 你好`（中文含义可省略，同造语词库）。键入编码字母时，先按编码表把字母串解析成上屏符号串（贪心最长匹配，如 `nihao` → `1`+`2` = `12`），再用这个符号串去词库做前缀匹配；命中的词条以「上屏符号串」为候选、含义为灰字释义，追加在编码表候选之后，选中后上屏整个符号串（如 `12`）。
- **词条没填含义时的默认释义（4.0 新增）**：词库条目只写符号串、不写中文释义时，候选栏不再留空，而是把**词条本身**按编码表逐段拆开，用各段的中文释义拼成默认释义。例如编码表 `ni 1 你`、`hao 2 好`、`ma 3 吗`，词库条目 `12` 的默认释义是「你好」，`123` 是「你好吗」，`1212` 是「你好你好」；拆不开（某段在编码表里找不到）时仍按「显示空白占位符」开关显示 `○` 或留空。词条自己写了含义的，以写的为准。
- 候选排序：完全匹配优先，其次按编码短者优先，最多 30 条（词库候选追加在后）。
- 空格提交首候选；删除键先退 composing 再退输入框；点击候选直接上屏「上屏符号」。
- 编码输入不套用打词模式的大小写变换与词频统计，Shift 后的字母也会被转成小写再进 composing。
- **APP 端「编码表」区（3.2 新增，3.3 调整位置与快捷写入）**：选中编码输入语言时，设置页「字体」下方、造语词库之前出现「编码表」块，其他语言自动收起：
  - 状态行：`编码表（语言名）：N 条｜每行「<编码> <上屏符号> <中文释义>」，分隔用 1~5 个空格或 Tab｜文件：…/codes_<语言id>.txt`；
  - 按钮行：**导入编码表**、**导出编码表**（导入在前）——导出为 `codes_<语言id>.txt`（UTF-8，一行一条 `编码 上屏符号 中文释义`），导入按行解析、合并进当前语言的编码表（同编码覆盖、新编码追加），单文件上限 8 MiB，完成后提示新增条数与总条数；
  - **快捷写入编码**：与造语词库「快捷加造语词」同款的多行输入框（行数 2–8 行随内容自适应），每行写一条 `编码 上屏符号 中文释义`，点下方「添加编码条目」一次写入并提示「已加入 N 条新编码」，写错的无效行会被跳过；
  - 切换语言时输入框自动清空，避免把上一个语言的编码写到当前语言里。

<a id="sec-7"></a>

## 7. 中文输入

中文键盘使用 QWERTY 布局，默认使用全拼，可切换到小鹤双拼：

- 全拼：直接输入完整拼音，如 `zhong`；
- 小鹤双拼：按小鹤键位输入，如 `vs`；
- 内置词库同时包含全拼与双拼索引，切换方案不需要换词库；
- 词库按精确匹配优先，再按前缀匹配；
- 前缀匹配最多扫描 400 个键，候选总数上限 30 个；
- 词库在后台线程加载，使用 64 KiB 缓冲读取，不阻塞键盘首屏。

全拼模式下，设置页只显示「拼音：全拼」，不再提示小鹤双拼；只有切到双拼后才显示「拼音：小鹤双拼」。

输入行为：

- ASCII 字母进入 composing；
- 非字母字符先提交首候选，再提交该字符；
- 空格提交首候选；
- 点击候选直接上屏；
- 删除键先退 composing，再退输入框。

中文词库为本地资源，不依赖网络，也不做云端联想。

<a id="sec-8"></a>

## 8. 英文与符号输入

英文键盘为 QWERTY，行为与常规英文输入法一致：Shift、空格、换行、`123` 数字与符号页。

数字与符号页包含：

- 数字键；
- 一列可自定义快捷符号；
- 删除、回车等操作键；
- 长按快捷符号可删除，拖动可调整顺序；
- 快捷符号会持久化保存。

符号大全由 `SymbolPanelView` 绘制，分类包括：

常用、中文、英文、角标、网址、数学、竖标符号、序号全、箭头全、俄文、希腊文、音标全、平片假名全、拉丁、制表、藏文、土音、特殊。

**4.0 符号大全排序**：分类顺序与每个分类内的符号顺序都可以在设置页「数字」屏里调整（长按拖动），顺序改动立即作用于键盘。符号在键盘上屏时累计使用次数；打开「符号按使用频率排序」开关后，每个分类内的符号按次数从高到低排列，关闭则恢复手动顺序。

符号面板有两种用法：

- 直接点选，上屏到输入框；
- 从数字与符号页进入「选取」模式，点选后把符号固定到数字与符号页快捷列。

<a id="sec-9"></a>

## 9. 候选、Shift 与手势

### 候选栏

- 顶部显示 composing 文本与候选；打词模式开启时状态字样后带「·词」后缀（如「造语·词」），不再有单独的「词语输入」药丸；3.6 起已敲入的字母同时以带下划线的 composing 文本先上屏显示在输入框里，候选栏下方列出可替换它的词语，点词即替换；
- 中文模式显示中文候选；
- 打词模式在造语词上方显示缩小灰字的中文释义，无释义显示 `○`；
- **3.1 限宽 + 横向滑动**：每个候选格宽度按文字长度自适应但夹在 46–128 dp 之间（超出缩字不截断），候选总宽超过可视宽度时候选行可**按住左右拖动**翻看后续候选，左右边缘显示 `‹` / `›` 提示，拖动过程中松手不会误选；候选数量与字号随键盘高度自适应。
- **4.0 两端留白**：候选行左右各留 16 dp 内边距，首尾候选不再贴着屏幕边缘，滚动时也在留白内侧裁切。
- **4.0 向下箭头与展开面板**：候选总宽超过可视宽度时，候选行最右侧出现一个向下的小箭头（`⌄`）；点它把键盘区域整个换成候选面板——4 列候选格按行平铺（超过一屏可**上下滑动**），最右一列是操作栏，从上到下为「返回」（收起面板）、退格、重输（清空当前组码）、回车。选中候选、退格删空或清空组码后自动回到键盘；系统返回键也会先收起面板。
- **4.0 候选栏设置键**：没有预输入时（候选栏左侧显示语言名称的时候）候选栏最右侧有一个圆形设置键，底色与键盘功能键的浅强调色一致（`Theme.keyFunc`），没有描边，齿轮图标用强调色文字色；点它直接打开设置页。一旦开始输入、语言名称被组码替换，设置键同步隐藏，与语言名称同进同退。

### 手势

| 手势 | 行为 |
|---|---|
| 点击字符键 | 输出普通字符 |
| 长按字符键（已配置字母变体，未开 Shift） | 弹出字母变体条，**同时显示 Shift 预览气泡**；拖动到变体条选择后松手上屏所选变体，松手在变体条外默认上屏第一个变体 |
| 长按字符键（已配置字母变体，Shift 已激活且有 Shift 后变体） | 变体条直接显示 **Shift 后变体**（为空的项沿用普通变体），不再显示气泡；松手上屏所选 Shift 后变体，单次 Shift 用后复位 |
| 长按字符键（已配置字母变体）后上滑到气泡 | 气泡高亮，松手输出 Shift 后字符（2.9 起恢复） |
| 长按字符键（未配置变体） | 在按键上方预览 Shift 后字符 |
| 长按后上滑 | 输出 Shift 后字符 |
| 长按删除键 | 连续删除 |
| 删除键上滑 | 清空当前输入框（先确认） |
| 单击语言键 | 造语 / 中文 / 英文循环 |
| 长按语言键 | 打开系统输入法选择器 |
| 单击 Shift | 单次 Shift |
| 双击 Shift | 锁定 Shift |
| 再按 Shift | 关闭 Shift |

<a id="sec-10"></a>

## 10. 打词模式与词库

打词模式是造语键盘的词语输入方案：

- **开关已做进功能键（3.1）**：在编辑按键里把任意键设为功能键 → 功能选「打词模式开关」，该键单击即在打词模式 / 单字母模式之间切换，开启时键帽高亮、候选栏状态字样带「·词」后缀；原来占在候选栏里的「词语输入」药丸已移除（候选栏不再被它挤占一行），设置页「打词模式与中文释义」小节里也保留了一个同名开关可切换；
- **已打字母先上屏（3.6）**：开启打词模式后敲入的字母会先以带下划线的组码文本显示在输入框里，下方候选栏列出匹配的词语，点词语就把这串字母替换成选中的词（空格 / 回车同样提交首候选）；退格逐字母删掉组码，切换语言或关闭打词模式会丢弃没选完的字母。拼音与编码输入共用同一套上屏逻辑；
- 开启后按造语词库做前缀匹配；
- 候选上屏造语词；候选格限宽（最大 128 dp），候选多时按住候选条左右滑动查看；
- **Shift 适配大小写（3.1）**：打词模式下第一个字母前单击 Shift → 候选与上屏为词首大写（`abc` → `Abc`）；双击锁定 Shift → 全大写（`abc` → `ABC`）；不按 Shift 则保持词典原样。词频仍记到词库里的原始词形上；
- 中文释义以缩小灰字显示在词上方；
- 选择会被记住，下次启动继续生效（保存在 `KeyboardConfig.wordMode` → `conlang_ime_prefs / keyboard_config_json`；2.9 起改为同步 `commit()` 落盘，并在设置页 `onResume` 重新读取最新配置，避免设置页里的旧副本在保存时把开关状态覆盖回去）；
- **打词模式的适用范围（3.7 起）**：所有**字符输入**语言都可以组码查词，不再限定内置「造语」；拼音（中文）与编码输入各自走自己的词库 / 编码表，不受打词模式影响；
- **词频优先**：每次上屏的造语词会累计使用次数，前缀候选按词频从高到低优先推送。例如多次输入 `ābcd` 后，再输入 `a`，`ābcd` 会排在最前；词频保存在应用私有目录 `word_freq.txt`，不上传、不联网。

词库管理：

- 支持导入 TXT 词库，单文件上限 32 MiB；
- 支持在设置页快捷加词，每行一条；
- 支持查看与删除已有词条；
- 词库文件保存在当前数据目录，切换存储模式时会随之迁移。

### 语言名称与候选显示

- **语言名称**：设置页「当前语言名称」输入框修改的是**语言键盘下拉框里当前选中的那一种语言**的显示名称（3.2 起；此前只能改造语一种），默认内置三语言为「造语」「中文」「英文」，新增语言默认取模板名；保存后语言键盘下拉、键盘候选栏状态字样与行高预览同步更新。
- **空白占位符**：胶囊开关控制无释义时是否显示 `○`；关闭后候选与预览留空。
- **释义间距**：汉字与词语间距使用 0.1 dp 级滑杆连续调节，键盘顶部留白高度随字号与间距自动同步。3.0.1 起支持**负间距**：滑杆以 400（即 0 dp）为中点，向左最远 −40 dp、向右最远 +40 dp，与正间距上下限对称；负值会让释义与词语在竖直方向交叠，滑杆默认停在 0 dp（旧默认 8 dp 取消）。3.2 起整段负值都有效：候选栏总高先压到 32 dp 下限，再继续把释义行向下压进词语区（`cnRowOverlapDp`），−40 dp 也不会再出现「调到底不动」。
- 全拼为默认方案；全拼模式下不显示双拼提示。

### 首次启动模板

- 全新安装首次进入时显示全屏模板选择：拉丁字母、西里尔字母、希腊字母、阿拉伯字母。
- 选完模板后进入第二步「选择输入方案」：① 字符输入 ② 编码输入，与「＋ 添加语言」完全一致（3.8 起恢复）。首次生成的配置默认开启打词模式（3.9.6 起，可在「打词模式与中文释义」里关闭；已有配置里保存过的设置不受影响）。
- 四套模板内置在 `assets/templates/*.csv`，两级选择完成后静默写入本机配置，键盘立即生效，不联网、不上传。
- 拉丁模板使用标准 QWERTY；西里尔使用 ЙЦУКЕН；希腊使用标准希腊布局；阿拉伯使用标准阿拉伯布局，均带 Shift 大小写与常用功能键。
- 从旧版本升级的用户不会看到该页面，原有布局与数据保持不变。
- 设置页最下方「清除所有配置重新开始」需两次确认，清除后重新进入模板选择。

<a id="sec-11"></a>

## 11. 配置导入导出

配置 CSV 包含：

- 当前语言（3.2 起为当前语言 id）；
- 拼音方案；
- 每个语言各一套行高（内置三语言 + 3.2 新增的全部语言）；
- 长按预览时间；
- 打词模式、释义字号、释义与词间距；
- 每个语言布局的全部按键：普通字符、Shift 后字符、类型、功能、宽度、字母变体、Shift 后变体、假面（3.9.4）；
- 数字与符号页的全部按键（`lang=NUMBER` 的 `LAYOUT` / `KEY` 行，3.1 新增）；
- 3.2 新增语言 / 改名 / 当前语言为新增语言时，额外写 `languageOrder`、`currentLanguageId`、`lang.<id>.*` 扩展行（见下）。

CSV 列（3.1 起第 12 列 `variants_shifted`、3.9.4 起第 13 列 `mask` 为**可选扩展列**）：

```text
kind,lang,name,row,col,normal,shifted,key_type,func,weight,value,variants_shifted,mask
```

`value` 列在 `KEY` 行保存字母变体（`|` 分隔），`variants_shifted` 保存按同一下标对齐的 Shift 后变体，`mask`（3.9.4）保存假面。**向下兼容**：旧版 CSV（表头只有 11 列、没有 `variants_shifted`、没有 `NUMBER` 行）照常导入——列数按表头列数校验，缺列时 Shift 后变体 / 假面视为空、数字与符号页保留导入前的那一份；3.9.4 导出的 CSV 导入 3.1 – 3.9.3 时多出来的 `mask` 列会被忽略（只有假面丢失，其它内容照常导入）；导入只认 11 列的 3.0 及更早版本会因列数不符被拒绝，需要时删掉第 12、13 列。

**3.2 起多语言与编码输入（向后兼容的扩展行）**：

- `LAYOUT` / `KEY` 行的 `lang` 列就是语言 id（`CONLANG` / `CHINESE` / `ENGLISH`，新增语言为 `L1`、`L2`……），所以**纯内置三语言的配置导出内容与 3.1 完全一致**（不会多出任何行）。
- 只有存在新增语言、内置语言被改名、或当前语言不是内置三语言时，才额外追加以下行：
  - `SETTING, , languageOrder, , , , , , , , CONLANG|CHINESE|ENGLISH|L1`（`|` 连接的语言顺序）；
  - `SETTING, , currentLanguageId, , , , , , , , L1`（当前语言 id）；
  - 每个语言的 `SETTING,<id>, lang.<id>.name / .mode / .heightDp / .template` 四行，其中 `.mode` 为 `char`（字符输入）或 `code`（编码输入），`.template` 为 0–3 的模板序号（内置三语言不写模板行）。
- 导入时：先按 `languages` 顺序建语言，`KEY` / `LAYOUT` 行按 `lang` 归入对应语言并逐排逐列校验（新增语言缺少键会报「语言 L1 第 r 排缺少第 c 键」，不会静默生成空键盘）；旧版 3.1 CSV 里已带着新增语言的记录，导入后会保留其布局与行高（缺省的方案信息按字符输入补齐）。
- **导出配置会把全部语言一起导出**：所有语言的布局、行高、名称、输入方案和数字与符号页都在同一份 CSV 里。

导入前会做完整校验；存在错误时不会改动现有配置，并给出行号与错误原因。

<a id="sec-12"></a>

## 12. 数据存储

支持两种数据目录：

| 模式 | 路径 | 说明 |
|---|---|---|
| 应用私有目录 | 应用 `filesDir` | 无需存储权限，默认模式 |
| 外部目录 | `/sdcard/ConlangKey` | 可用系统文件管理器直接访问 |
| 诊断日志 | `/sdcard/zaoyu_trace.log`、`/sdcard/zaoyu_crash_log.txt` | 崩溃堆栈与启动打点，见 12.1 |

- 切换到外部目录时，会请求存储权限，并把已有文件迁移过去；
- Android 11+ 使用 `MANAGE_EXTERNAL_STORAGE`；
- 外部目录不可写时，自动回退到应用私有目录；
- 设置页内置文件浏览器，可直接查看与编辑私有目录下的文本文件；
- 配置本身保存在 SharedPreferences 的 JSON 中，不写入 CSV；
- 编码输入语言的编码表存放在数据目录下，每种语言一份 `codes_<语言id>.txt`（3.2 起；语言 id 中的非字母数字字符会替换成 `_`），随数据目录切换一起迁移，导入 / 导出编码表都读写这个文件。

### 12.1 诊断日志

- 3.9.3 起由 `CrashLogApp`（Application）接管全局异常，崩溃堆栈与启动打点写入外部存储根目录：`/sdcard/zaoyu_trace.log`（启动打点）与 `/sdcard/zaoyu_crash_log.txt`（崩溃堆栈）。
- 这两个文件**不包含输入内容**，但会暴露设备路径与运行环境，不需要排查问题时可以自行删除。
- 路径硬编码为 `/storage/emulated/0/`，在多用户设备或存储路径不同的机型上可能写不进去；写失败不影响正常使用。
- 词频（`word_freq.txt`）与击键统计（`key_stats.txt`）同样只保存在本机数据目录，不联网。

<a id="sec-13"></a>

## 13. 字体与界面

- 支持导入 TTF、OTF、TTC 字体；
- 导入时校验文件头与可解析性，失败不会替换当前字体；
- 字体同时应用于键盘与应用界面；
- 缺字时自动回退系统字体；
- 支持一键恢复系统字体；
- 设置页提供 1:1 键盘预览，点击预览中的按键即可编辑。

### 深色模式（2.8.1 新增，2.9 完善）

- 设置页右上角有一个**圆形切换按钮**：强调色圆底，亮色模式下显示 ☀️，深色模式下显示 🌕，点一下立即切换（过渡为圆形扩散：旧界面快照从按钮圆心向外被圆形擦除，露出新主题界面；3.9.3 起切换在同一窗口内完成，滚动位置保持不变）；
- 深色模式是**全局**的：造语 / 中文 / 英文三套键盘、候选栏、Shift 预览、变体面板、数字与符号页、符号大全面板、设置页、编辑对话框与实时预览全部同步换色；
- 深色模式的强调色为**深绿 `#1B5E20`**（Shift 激活键、候选药丸、符号面板强调、下拉与控件高亮一致）；设置页按钮为深绿底 + 浅绿描边与浅字；
- 选择保存在 `conlang_ime_prefs` 的 `dark_mode` 布尔项中，重启应用后保持；首次启动模板选择页同样带有该圆形按钮；
- 亮色模式的基础色板与原 2.8 一致；3.9.4 起亮色模式的**默认强调色改为玫瑰粉 `#FF699F`**（派生规则见「自定义强调色」），3.9.5 起输入框、下拉框的底色与描边也随强调色一起变化，不再是旧的浅绿色。
- **弹窗与输入控件统一主题（3.0.1）**：编辑按键、键盘高度、长按预览、管理用户词条、数据文件浏览、编辑文件、导入失败、清除配置确认等全部弹窗，不再使用系统原生灰底方角 `AlertDialog`，改为统一的圆角卡片弹窗（18 dp 圆角、主题底色 + 描边、18sp 加粗标题、圆角主按钮）；弹窗内输入框、下拉框、开关也改为主题圆角样式（`themedEditText / themedSpinnerBox / themedSwitch`），设置主页里的语言下拉、语言名称框、显示空白占位符开关、快捷加词框与所有滑动条同样换成了主题样式，亮色 / 深色两套配色一致。

### 自定义强调色（3.6 新增）

- 设置页「美术」屏的「自定义强调色」按钮，点开弹出自定义强调色弹窗：**左边控制并预览浅色模式、右边控制并预览深色模式**；
- 弹窗从上到下：两个颜色转盘（角度 = 色相、半径 = 饱和度，点按或拖动取色）、两个十六进制颜色输入框（如 `#FF699F`，只接受 0–9 / a–f / #，也支持 3 位缩写 `#2E7`）、两个预览界面 —— 每个预览按当前编辑的强调色把 APP 主界面渲染一遍（窗口底、顶部按钮、语言键盘框、键盘高度按钮、打词模式开关、候选栏与键盘按键），拖转盘或改输入框时实时刷新；
- 保存后立即生效并全局统一：强调色同步到设置页按钮 / 开关 / 文案高亮 / 右上角圆钮、所有弹窗与主按钮、键盘功能键与 Shift 激活键、候选栏组码与高亮、符号面板强调色、Shift 预览气泡字色、输入框与下拉框的底色描边（3.9.5 起）；亮色模式下按钮仍是「白底 + 强调色描边 / 字」风格，深色模式下仍是「强调色实底按钮」风格，文字对比度不足时会自动加深 / 提亮强调色文字；
- 弹窗左下角「恢复默认」一键清除自定义颜色，回到默认配色（浅色 `#FF699F`、深色 `#1B5E20`）；未设置自定义强调色时，深色配色与 3.5 完全一致，浅色配色自 3.9.4 起以 `#FF699F` 为默认强调色；
- 两个颜色分别保存在 `conlang_ime_prefs` 的 `accent_light` / `accent_dark`（各存 RGB，0 表示使用默认色），不写入 `keyboard_config_json`，也不影响配置 CSV 的导出导入。

2.3–2.4 对主页做了精简与补充：

- 删除大段使用说明与重复解释，主页只保留状态、操作与必要参数；
- 统一使用「键盘」「按键」「键盘高度」「长按预览」「候选释义」等术语；
- 拼音方案按钮移到语言选择下方，并且只在编辑中文键盘时显示；
- 内容顺序调整为：键盘编辑 → 字体 → 打词 → 词库 → 数据存储 → 配置导入导出 → 恢复默认；
- 新增语言名称输入框与「保存名称」按钮；
- 新增「显示空白占位符」胶囊开关；
- 汉字与词语间距改为 0.1 dp 连续调节，键盘顶部留白同步。

<a id="sec-14"></a>

## 14. 兼容与性能

- 最低 Android 7.0（API 24），目标 API 34；
- 纯 Java 实现，无 native 库，不区分 CPU 架构；
- 中文词库 525,103 行，后台线程加载，首屏不阻塞；
- 安装包 4.92 MiB 中约 97% 是这份词库（压缩后 4.78 MiB），APK 体积基本等于词库体积；
- 前缀查询使用排序键 + 二分查找，候选有数量上限；
- 造语词库使用 `LinkedHashMap` + 排序键，支持前缀查询与快速增删；
- 无网络权限，不发起任何网络请求；
- 不申请无关权限；除用户选择的词库、字体与数据文件外，不读取其他内容。

<a id="sec-15"></a>

## 15. 工程与构建

### 15.1 工程信息

- 包名：`com.conlang.ime`
- 主要代码：`com.conlang.ime`
- 最低 SDK：24
- 目标 SDK：34
- 当前发布包：4.0（versionCode 36）
- 签名：AOSP testkey（公开测试密钥），APK Signature Scheme v1 + v2 + v3

### 15.2 发布包的命名与内容

每个版本把 APK 与本 README 一起打成 tar.gz。当前版本的实际文件名是 `zaoyu-v4.0.tar.gz`，解压后是平铺的两个文件：

```text
zaoyu-v4.0.tar.gz
├── README.md
└── 造语输入法-4.0.apk
```

3.7 起改用 `zaoyu-v<版本号>.tar.gz` 的平铺结构；更早的版本（≤3.6）用的是中文目录名，例如 `conlang_ime_3.6.tar.gz` 内含 `造语输入法V3.6/README.md` 与 `造语输入法-3.6.apk`。

### 15.3 已知问题与注意事项

- **签名是 AOSP testkey**：这是公开测试密钥，任何人都能用它重新签出同包名的应用，方便自测与分发，但没有防篡改能力，也无法直接上架应用商店。正式发布前应换成自有密钥并启用 v3+ 密钥轮转。
- **存储权限偏重**：为了支持「外部 ConlangKey 目录」这个可选模式，应用声明了 `MANAGE_EXTERNAL_STORAGE`。只用默认的应用私有目录时并不需要它。
- **诊断日志写在公共外部存储**：`/sdcard/zaoyu_trace.log` 与 `/sdcard/zaoyu_crash_log.txt` 会被其它应用看到，不需要排查问题时可以自行删除。
- **重装前请备份**：外部目录 `ConlangKey` 中的词库、编码表、词频与字体不随应用卸载清理，也可能被系统清理策略回收，建议重装 / 换机前自行备份。

<a id="sec-16"></a>

## 16. 更新记录

本节自 3.2 起逐版记录；3.2 之前的功能演进与踩坑复盘见 [17. 实现细节](#sec-17)。

### 4.0（versionCode 36）

- 候选栏两端各留 16 dp，首尾候选不再顶到屏幕边缘，滑动时也不会被边缘切掉半个字。
- 底部导航岛左右内边距由 4 dp 加到 12 dp，指示药丸在选中项左右各留 4 dp、距岛边各留 8 dp，并关闭 `clipToPadding`，药丸贴到最左 / 最右一项时外侧不再被岛边裁掉一部分。
- 候选多到一屏放不下时，候选行最右侧显示一个向下箭头；点开后面板把键盘区域换成 4 列候选网格，可上下滑动，右侧一列是「返回 / 退格 / 重输 / 回车」操作栏，效果见发布稿。
- 没有预输入（候选栏显示语言名称）时，候选栏最右侧新增圆形设置键，点一下直接进设置页；底色与键盘功能键的浅强调色相同、没有描边，有预输入时与语言名称一起隐藏。
- 「数字」屏新增「符号大全」编辑区：按键盘里符号大全的样式渲染，长按分类标签左右拖动可调整分类顺序，长按符号拖动可调整同一分类内的符号顺序；下方新增「符号按使用频率排序」开关，开启后每个分类内的符号按上屏次数从高到低排列（此时手动拖动的顺序暂不生效），关闭则按手动顺序。顺序、开关与上屏次数都会保存，升级保留。
- 编码输入模式的词库改成独立规则：词库条目写成「编码对应的上屏符号串 + 空格 + 含义」，例如编码表 `ni 1 你`、`hao 2 好` 时词库条目为 `12 你好`（含义可省略）；键入编码字母时先按编码表把字母串解析成上屏符号串（`nihao` → `12`），再用符号串前缀匹配词库，命中的词条作为候选追加在编码表候选之后，选中上屏符号串。词条没写含义时，候选栏的灰字释义自动由编码表各段的含义拼成（`12` → 你好，`123` → 你好吗）。
- 导航岛按住时四项的图标全部显示，但只有药丸所在（重叠超过 50%）的那一项露出页名，其余三项只显示图标；拖动时药丸无级跟随手指、不再吸附到页中心，药丸与某一项标签的重叠面积超过药丸面积的 50% 时该项立刻高亮并露出页名（预选中），松手吸附到这一项并切换，未超过 50% 则回到原来的屏。
- 修复松手时页面闪烁：页面切换不再先把新页设成全透明再淡入，也不在目标页已经显示时把页面视图整个移除重建，松手后页面直接完整显示。
- 老版本升级无感：配置、词库、编码表全部原样保留，向下兼容 100%。
- 版本号提升到 4.0（versionCode 36）。

### 3.9.9（versionCode 35）

- 设置页新增「其他」屏（原「美术」），里面新添两项统计：词频统计——把打词模式上屏过的词画成柱状图，双指捏合放大、拖动查看；击键统计——渲染出当前语言的键盘，每个字符键上标着历史点击次数。
- 悬浮导航岛按设计稿重做：药丸用强调色的浅色版（键盘功能键同款），图标与页名用更深的强调色，未选中项是纯黑白图标；四周换成向外渐隐的晕影，不再是描边；药丸上下加了留白，不再顶到岛边。
- 老版本升级无感：配置、词库、编码表全部原样保留，向下兼容 100%。
- 版本号提升到 3.9.9（versionCode 35）。

### 3.9.8（versionCode 34）

- 修好了导航岛的变形：指示药丸此前以 `MATCH_PARENT` 高度放进自适应高度的容器，测量时取到全屏高度，把整个岛撑成竖贯屏幕的柱子；改为从行高推导的显式像素高度。
- emoji 图标换成自绘矢量图形（`IconView` 用 Canvas 画环球 / 网格 / 画笔 / 循环箭头），可着色、跨设备一致，实现真正的黑白极简。
- 晕影改为紧贴岛边的三层渐隐描边。
- 更新了一些美美的ui，然后打死了一只智谱。
- 版本号提升到 3.9.8（versionCode 34）。

### 3.9.7（versionCode 33）

- 悬浮导航岛按设计稿还原：药丸用加深的强调色（深色模式用强调色本身），激活项显示页名、其余项只显示黑白图标。
- 药丸支持点按与按住拖动（跟随手指，松手吸附到最近的一屏并动画归位）。
- 整岛外围由 `HaloDrawable` 画多层渐隐描边形成晕影。
- 第一屏由「键盘」改名「语言」。
- 更新了一些美美的ui，然后打死了一只智谱。
- 版本号提升到 3.9.7（versionCode 33）。

### 3.9.6（versionCode 32）

- 设置页大改版：底部新增悬浮导航，分成「键盘」「数字」「美术」「重置」四屏，配置导入导出挪到了「键盘」屏。（3.9.7 起第一屏改名「语言」，3.9.9 起「美术」改名「其他」。）
- 新增「重置」屏：重置所选键盘、重置所有键盘、重置所有编码、重置所有词条、清除所有配置重新开始，每一项都要两次确认。
- 「恢复当前布局」「恢复全部布局」按钮取消，功能并进了「重置」屏。
- 编码输入语言时，打词模式区块整体挪到编码表上方。
- 新用户装好后默认开启打词模式，已有配置不受影响。
- 版本号提升到 3.9.6（versionCode 32）。

### 3.9.5（versionCode 31）

- 浅色模式下输入框、下拉框与弹窗描边改为跟随强调色派生（`inputBg` 与白 0.94 混色、`inputStroke / dialogStroke` 0.74 混色），深色模式保持固定配色。
- 更新了一些美美的ui，然后打死了一只智谱。
- 版本号提升到 3.9.5（versionCode 31）。

### 3.9.4（versionCode 30）

- 修复了深浅色切换：向外扩散的过渡动画回来了，切到页面最底部再切换也不会跳回顶部；词语表和编码表恢复成点右侧红 × 删除。
- 阿拉伯语模板的标题这次真正换成了「字母 · 阿拉伯字母」的顺序。
- 浅色模式的默认强调色改为玫瑰粉 #FF699F，深色模式保持不变。
- 「编辑按键」弹窗新增「假面」按钮：可以单独设置一个按键在键盘上显示的样子，实际输入的内容不变。
- 版本号提升到 3.9.4（versionCode 30）。

### 3.9.3（versionCode 29）

- 修复了打开 APP 直接闪退的问题。
- 深色模式下，打开 APP 时启动画面不再白底刺眼。
- 深浅色切换更顺滑了：不再闪一帧底色，切换后界面也不会跳回顶部。
- 阿拉伯语模板的标题换了顺序：先字母后名字。
- 「编辑按键」弹窗里的按钮排得更开了，不再挤成一团。
- 版本号提升到 3.9.3（versionCode 29）。

### 3.9.2（versionCode 28）

- 修复组码入口过窄：`onCharKey` 去掉「仅 ASCII 字母」门槛，改调新增的 `appendComposingText(String)`。
- 删除键改为按 Unicode 码点删除，代理对（emoji 等）整对删除，不会删出半个字符。
- 按键文本整段 `toLowerCase(Locale.ROOT)` 后再进组码缓冲，避免非 ASCII 的大小写问题。
- 修复了一些要命的bug，然后殴打了一条鲸鱼。
- 版本号提升到 3.9.2（versionCode 28）。

### 3.9.1（versionCode 27）

- 新用户选完模板、选完输入方案之后，不会再闪退了。这一次是真的修好了。
- 编码输入模式下新增「查看已有编码」，可以随时翻看当前语言的全部编码条目。
- 「管理造语词条」和「查看已有编码」不再点一下条目就删掉——每行右侧加了红色的 ×，点 × 才删，条目本身可以放心点。
- 版本号提升到 3.9.1（versionCode 27）。

### 3.9（versionCode 26）

- 模板应用改为与「＋ 添加语言」相同的构造路径（`loadTemplateLayout` + `Language` 构造），整段加了 `Throwable` 兜底。
- 打词组码范围改为「造语语言或模板语言」，内置英文不再被误吸进组码。
- 修复了一些要命的bug，然后殴打了一条鲸鱼。
- 版本号提升到 3.9（versionCode 26）。

### 3.8（versionCode 25）

- 恢复了首次启动的二级选择：选完模板后会再问一次「字符输入还是编码输入」。
- 输入方案弹窗的文案改成了通用的「请选择输入方案：」。
- 版本号提升到 3.8（versionCode 25）。

### 3.7（versionCode 24）

- 打词模式不再只认英文字母——西里尔、希腊、阿拉伯模板下键入字母同样能组码查词，也不再限于造语语言。
- 设置页把「字体」和「自定义强调色」挪到了最末尾。
- 版本号提升到 3.7（versionCode 24）。

### 3.6（versionCode 23）

- 打词、拼音、编码三种输入，已打的字母会先带下划线显示在输入框里，点候选或空格直接替换上屏；退格逐字母回删。
- 新增「自定义强调色」：浅色、深色各一个颜色转盘，支持十六进制输入和实时预览，全界面按钮、键盘、候选栏一起变色；可以一键恢复默认绿色。没自定义时配色与 3.5 完全一致。
- 版本号提升到 3.6（versionCode 23）。

### 3.5（versionCode 22）

- 修复「打词模式与造语词库」整块消失的问题：3.3 起的自适应显隐把这两节**全局设置**跟着「当前编辑语言」一起藏了起来，切到中文 / 英文时看起来像功能被删；现在这两节常驻显示，只有「编码表」区随语言变化。
- 修复了一些要命的bug，然后殴打了一条鲸鱼。
- 版本号提升到 3.5（versionCode 22）。

### 3.4（versionCode 21）

- 语言列表换成了更好用的自绘弹窗：按住三条杠拖动排序，右侧红色 × 删除语言（内置语言不可删，至少保留一种）。
- 删除语言有二次确认，会提醒你这会删掉该语言的布局设置。
- 语言数量不再受限，想加多少加多少。
- 版本号提升到 3.4（versionCode 21）。

### 3.3（versionCode 20）

- 设置页的区块顺序会跟着输入方案变，无关的区块自动收起。
- 导入类按钮统一排在导出类前面了。
- 编码表新增「快捷写入编码」，一次贴多行批量写入。
- 输入方案弹窗的问号键挪到了左下角，变成灰色。
- 版本号提升到 3.3（versionCode 20）。

### 3.2（versionCode 19）

- 修复中文释义间距调到负值后半段失灵的问题，−40 到 +40 每一格都有变化。
- 修复「语言键盘」下拉框文字贴边、箭头消失的显示问题。
- 新增「＋ 添加语言」：选模板、选输入方案，新语言追加在列表末尾，旧语言原样保留。
- 版本号提升到 3.2（versionCode 19）。

<a id="sec-17"></a>

## 17. 实现细节（2.8.1 起）

这一节是全文唯一的「实现」分类，写给想继续改代码的人：每个功能落在哪个类、哪个方法、用了什么状态，以及各版本为什么这么改。

### 17.1 主题系统与深色模式

- 调色板集中在 `Theme`（静态类）：`apply(boolean dark)` 一次写入两套常量字段——亮色与原 2.8 完全一致（`accent #2E7D32`、`kbBg #F3F5F1`、`keyNormal` 白色、`keyFunc #CFE8CF` 等），深色以深绿 `#1B5E20` 为强调色（`accent / symbolAccent / keyShiftOn / toggleBg`），键帽 `keyNormal #1E2A21`、`keyFunc #26382C`、键盘底 `kbBg #111913`、候选栏 `candBg #18231B`、窗口 `windowBg #0F1411`、按钮 `btnBg #1B5E20 / btnStroke #2E7D32 / btnText #E8F5E9`；3.0.1 另加弹窗与输入控件色板：`dialogBg`（亮 `#FFFFFF` / 深 `#16221B`）、`dialogStroke`（亮 `#C9DCC9` / 深 `#2E4736`）、`inputBg`（亮 `#F4F8F3` / 深 `#1E2A21`）、`inputStroke`（亮 `#C9DCC9` / 深 `#2E4636`）、`btnPrimaryBg`（亮 `#2E7D32` / 深 `#1B5E20`）、`btnPrimaryText`（亮 `#FFFFFF` / 深 `#E8F5E9`）。3.9.5 起浅色模式下 `inputBg / inputStroke / dialogStroke` 由强调色派生（见 17.15），不再固定绿色；深色仍为固定值。（上面这段描述的是 2.8 起的基础色板；3.9.4 起浅色模式的**默认强调色**是 `#FF699F`，常量 `DEFAULT_ACCENT_LIGHT` 仍是 `#2E7D32` 并继续用作深色模式的描边色，详见 17.15。）
- 持久化：SharedPreferences `conlang_ime_prefs` 的布尔键 `dark_mode`（3.6 起另有自定义强调色的 `accent_light` / `accent_dark` 两个整型键）；`Theme.sync(Context)` 读盘并应用，`Theme.setDark/toggle` 写入后立即生效（`apply()` 即可，主题是 UI 状态，丢了也只是回到亮色）。
- 两个入口都先 `Theme.sync`：`SettingsActivity.onCreate` 在 `super.onCreate` 之前 `setTheme(Theme.isDark() ? R.style.Theme_ConlangIME_Dark : R.style.Theme_ConlangIME)`；`ConlangImeService.onCreateInputView / onStartInputView` 同步并把根布局背景设为 `Theme.symbolBg`，同时 `symbolPanel.invalidate()`、`keyboardView` 重新取色重绘（IME 与设置页同进程，静态字段立即可见）。
- 设置页圆形切换按钮：`SettingsActivity.wrapWithToggle()` 把页面内容包进竖向 `LinearLayout`，顶部一行右对齐放 `darkToggleButton()`：`GradientDrawable` 设 `OVAL`、填充 `Theme.toggleBg`、描边 `Theme.toggleStroke`，文字用 `Theme.toggleEmoji`（亮色 `☀️` / 深色 `🌕`），固定 48dp×48dp、`minWidth/minHeight` 清零；点击走 `toggleDarkWithReveal(view)`（3.0 起，详见 17.7，旧版是直接 `Theme.toggle(this); recreate();`）。按钮放在 `ScrollView` 之外，`applyFontToTree(scrollView)` 不会把用户字体套到 emoji 上。
- 资源侧：`res/values/colors.xml` 增加 `dark_accent / dark_accent_outline / dark_dialog_bg / dark_text_primary / dark_text_secondary / dark_window_bg`（固定 ID `0x7f01000b`–`0x7f010010`），`res/values/styles.xml` 增加 `Theme.ConlangIME.Dark`（`Theme.Material.NoActionBar` 父级：windowBackground、alertDialogTheme、colorAccent、colorControlActivated、colorControlNormal、状态栏/导航栏）与 `Theme.ConlangIME.Dark.Dialog`（`Theme.Material.Dialog.Alert` 父级，强调色 `dark_accent_outline`）。3.0.1 起应用内弹窗不再使用 `AlertDialog.Builder`，而是 `SettingsActivity.showThemedDialog()` 自绘的透明窗口 + 圆角卡片（详见 17.8），主题资源仍保留用于 Activity 窗口底色、状态栏与系统控件兜底。
- 自绘部分（`KeyboardView`、`SymbolPanelView`、`PreviewView`、`WordPreviewView`）的 `Color.rgb(...)` 与 `setBackgroundColor(...)` 全部换成 `Theme.*` 字段；符号面板原来的 `COLOR_KEY` 哨兵值改为 `NO_CELL = -1`，避免与颜色值混用。

### 17.2 字母变体 + Shift 预览（长按状态机）

`KeyboardView` 用 `touchMode` 区分触摸意图：`0 NONE / 1 HINT / 2 CAND / 3 KEY / 4 BACKSPACE / 5 LANG / 6 PREVIEW / 7 WORDMODE / 8 VARIANT`。

- `handleDown`：命中变体键 → `touchMode = TOUCH_VARIANT`，`previewRow/previewCol/previewDownX/previewDownY` 记录按下点，`postDelayed(variantLongPressRunnable, previewDelayMs())`；命中没变体但 `shifted` 与 `normal` 不同的字符键 → `TOUCH_PREVIEW`，`postDelayed(previewLongPressRunnable, ...)`。
- `variantLongPressRunnable`（2.8.1 修复点）：原条件写成 `if (touchMode != 8) startVariantPreview()`，条件写反导致长按永远不弹，现为 `touchMode == TOUCH_VARIANT` 才 `startVariantPreview()` + 震动 + `invalidate()`。
- `startVariantPreview()`：`variantItems = def.variants.split("\\|")`、`variantCount`、`variantSel = 0`；2.9 新增 `variantShiftBubble = shiftAvailable(def)`（`type == CHAR && shifted 非空 && shifted != normal`），同时把 `shiftPreviewShown` 置为同一值并清 `shiftPreviewReady`。
- 布局 `variantPanelRect(RectF)`：Shift 气泡贴按键上方（`keyTop - 5dp - 36dp`，最小 2dp）；有气泡时变体条排在气泡上方 4dp（`bubbleTop - 4dp - panelH`），上方放不下（`< 2dp`）就落到按键下方 4dp；无气泡时保持原来的「按键上方 10dp」逻辑。宽度 = `variantCount * 44dp + 8dp`，左右夹在屏幕内。
- `hitVariant(x, y)`：只有手指真正落在变体条矩形内才按横向位置（`(x - (left + 4dp)) / 44dp`，clamp）返回索引，否则返回 `-1` 交给 Shift 预览判断。
- `handleMove`（case 8，2.8.1 修复方向 + 2.9 加入 Shift）：`hitVariant >= 0` → 选中该变体、清 Shift 就绪；未命中且存在气泡 → `previewDownY - y > 20dp` 视为到 Shift 预览区，`shiftPreviewReady = true`、`variantSel = -1`；退回按键附近则恢复默认选中第一个变体。
- `handleUp`（case 8）：先取 `findHit` 与 `hitVariant`，再整体清状态；松手点在变体条上 → 上屏 `parts[hitVariant]`；否则若气泡就绪（`shiftPreviewReady || variantSel < 0`）→ 上屏 `def.shifted`；否则 → 上屏第一个（或当前选中的）变体；若长按从未触发（`variantPreviewShown == false`）→ 当普通单击走 `performKeyDef`。Shift 单次态用完按 `resetShiftAfterChar()` 复位。
- 绘制：`onDraw` 先画 Shift 预览气泡（`drawShiftPreview`，就绪时高亮为强调色），再画 `drawVariantPanel`（变体条盖在最上层，含按下描边与选中填充 `Theme.accent`）。
- **3.1 的 Shift 后变体**：`startVariantPreview()` 先看 `shiftState != 0` 且 `def.variantsShifted` 至少有一个非空项——满足时把 `variants` 与 `variantsShifted` 用 `split("\\|", -1)` 按下标合并（Shift 项为空则回退普通项）写入 `variantItems`，置 `variantShiftedMode = true`、`variantShiftBubble = false`（已经开着 Shift，不再显示气泡）；否则走旧逻辑。`handleUp` 不再从 `def.variants` 重新切分，而是直接输出预先解析好的 `variantItems[...]`，并把 `this.shiftState` 一并交给 `onCharKey(normal, shifted, true, shiftState)`，单次 Shift 输出后由 `resetShiftAfterChar()` 复位、锁定 Shift 保持；`cancelAllTimers / handleDown / handleUp` 都会清 `variantShiftedMode`。

### 17.3 打词模式开关的持久化路径

1. **3.1 起候选栏不再画药丸**（原 `TOUCH_WORDMODE` / `wordModeRect` 路径成了死代码，保留无害）；`statusText()` 在造语且 `wordMode` 为真时返回「名称·词」。
2. 开关由功能键承担：`KeyboardConfig.Func.WORDMODE`。`KeyboardView.onDraw` 对 `def.func == WORDMODE && config.wordMode` 的键传 `active=true` 给 `drawKey`（走 `Theme.keyShiftOn` 高亮）；`handleFunction → listener.onFunctionKey(WORDMODE)` → `ConlangImeService.onFunctionKey` 的 case 14 调 `onToggleWordMode(!config.wordMode)`；设置页也有一个 `themedSwitch("造语 · 打词模式")` 直接写 `config.wordMode` 并保存。
3. `ConlangImeService.onToggleWordMode(z)`：`config.wordMode = z` → `configStore.save(config)` → `clearComposing()` → `updateCandidatesView()` → `keyboardView.requestLayout() + invalidate()`。
4. `ConfigStore.save`：`keyboardConfig.toJson().toString()` 写入 `conlang_ime_prefs / keyboard_config_json`。**2.9 改为 `.commit()` 同步落盘**，避免输入法服务进程刚切走就被回收导致 `apply()` 尚未写完。
5. `onStartInputView` 每次显示键盘都 `configStore.load()` 后 `setKeyboardConfig`，所以下次自动恢复开关。
6. `SettingsActivity.onResume` 也重新 `load()` 一份最新配置并刷新预览/释义预览（**2.9 新增**）：此前设置页可能拿着打开时的旧副本，用户在键盘上切了打词模式再回设置改任意滑杆，保存旧副本会把 `wordMode` 覆盖回 false。

### 17.4 设置页按键编辑与预览点击（卡死根因）

- `PreviewView`：`onMeasure` 按 `rows.size() * rowHeightDp` 定高；`onDraw` 遍历每个键算 `RectF` 与 `hits`，画键帽与 `⇧` 角标；`onTouchEvent` 在 `ACTION_UP` 时遍历 `rects`，命中即 `listener.onKeyClick(row, col)` → `performClick()` → **`break`（2.9 补回）**。此前缺少 `break` 且命中分支不递增 `i`，`while (true)` 永不结束，一按预览键就 ANR/卡死——这正是「点按键卡死」的原因。
- `SettingsActivity.editKey(row, col)`：3.0.1 起改用 `showThemedDialog("编辑按键（第 R 排第 C 键）", …)` 的圆角卡片弹窗，内容依次是「普通符号 / Shift 后符号」（`themedEditText`）、「类型」（`themedSpinnerBox`：普通字符键 / 功能键）、「功能」（`themedSpinnerBox`：`Func.values()`）、「宽度权重」（`themedEditText`，inputType 8194 小数）、以及「字母变体」`themedSwitch`；勾选后 `buildVariantsUi()` 生成变体行 `EditText`（同样是 `themedEditText`）列表，底部「＋ 添加字母变体」按钮（2.8.1 起统一圆角描边样式）每点一次追加一行；保存时 `collectVariants` 按顺序 trim、去空、`String.join("|", ...)` 写回 `def.variants`。整个内容装在 `MaxHeightScrollView` 里滚到屏幕 62% 封顶；弹窗用 `final Dialog[] dialogHolder = {null}` 持有，供各操作按钮在监听器里 `dismiss()`；「右侧加一键」（3.0 前叫「末尾加键」）把新的 `KeyDef("·","·")` 插到 `rowList` 的 `min(i2 + 1, size)` 位置，原键右侧的键自动右移。**3.1 扩展**：新增「左加一键」（插到 `min(i2, size)`）、同排交换的「← 左移 / 右移 →」、跨排的「↑ 上移 / ↓ 下移」（从本排 `remove(i2)` 后插到相邻排的 `min(i2, 相邻排大小)`，随后 `editKey(新排, 新列)` 重新打开弹窗）、「删除本排」（至少留一排）；「字母变体」区改为每组「普通 / Shift 后」两个 `EditText`，`collectVariants / collectVariantsShifted` 按同一非空普通行顺序对齐收集。弹窗标题在编辑数字与符号页时是「编辑数字符号页（…）」。**3.9.4 假面**：`showThemedDialog()` 建好按钮行后调用 `KeyMask.decorate()`，若 `editKey()` 刚用 `KeyMask.arm()` 登记了当前键，就在按钮行最左插入圆形 🎭 按钮和一个 weight=1 的占位 View（取消 / 保存靠右）；🎭 打开 `KeyMask.showEditor()` 的二级弹窗，确定后把文本暂存起来，「保存」时经 `KeyMask.takePending()` 写入新 `KeyDef.mask`。键盘（`KeyboardView.onDraw`、`numberRows`）与设置页预览（`PreviewView`）画键帽文字前都先过 `KeyMask.label(def, 原文本)`。
- 选完立即 `ConfigStore.save(config)` 并刷新预览。

### 17.5 CSV 配置导入导出的解析实现

- `ConfigCsv.toCsv(config)`：写 UTF-8 BOM + 表头 `kind,lang,name,row,col,normal,shifted,key_type,func,weight,value,variants_shifted,mask`（3.9.4 起 13 列，末列为假面）；行类型 `SETTING`（currentLang、pinyinMode、三套高度、longPressPreviewMs、wordMode、wordChineseSizeDp、wordCnWordGapDp；3.2 在需要时再写 languageOrder、currentLanguageId、`lang.<id>.name/.mode/.heightDp/.template`，纯内置三语言配置不写这些扩展行）、`LAYOUT`、`KEY`；字段含 `,`、`"`、换行或首尾空格时用双引号包裹、内部 `"` 双写、换行转义为 `\n` 两个字符；`LAYOUT` / `KEY` 行的 `lang` 就是语言 id，3.2 起按 `config.languages` 逐个语言、再按数字与符号页输出。
- `readRecords(content)`（逐字符状态机）：跳过 BOM；`#` 到行尾为注释；字段首字符是 `"` 才进入引号态，`""` 还原为 `"`，引号内换行累积成 `\n` 并让行号 +1；未闭合抛 `第 N 行：双引号未闭合`；支持 `\r\n / \r / \n` 换行并维护行号；整行空白记录跳过。
- `parse(content, base)`：没有记录 → `文件为空，未找到 CSV 表头`；表头列名 trim + 小写去重映射，缺任一列（`variants_shifted` 除外，可选）→ `CSV 表头缺少列：X`；在 `base != null ? base.copy() : DefaultLayouts.createDefault()` 上改，保证失败不污染现有配置；每条记录的列数必须等于表头列数（旧 11 列 / 12 列、新 13 列都能过），否则报列数错误；3.2 起先扫 `languageOrder` 与 `lang.<id>.*` 建立语言顺序、名称、输入方案、行高、模板，再按 `lang` 分派 `parseLayout / parseKey`，遇到不认识的 `lang` 自动用该语言第一套模板布局补底（`loadTemplateLayout`），并在结束时逐语言逐排逐列校验。按 `kind` 分派 `parseSetting / parseLayout / parseKey`，未知 kind 报错并回显原值；`processed == 0` 报 `CSV 中没有可导入的配置记录`；最后按语言检查完整性：缺排报 `语言 X 缺少第 r 排（row=r，排号从 0 开始）`、缺键报 `语言 X 第 r 排缺少第 c 键（row=r, col=c，列号从 0 开始）`（是逐排逐列从 0 到最大 row/col 全量校验，所以**不能有洞**），通过后 `config.setLayoutOf(lang, layout)`。
- 导入流程：先 `parse` 成功，再 `store.save` 并重建界面；模板选择也是同一套 parse，只是 base 固定为默认布局。

### 17.6 字体、存储、词库、符号

- `FontManager`：`importFont(uri)` 把选择器返回的流复制到缓存临时文件 → 校验（文件头/可解析）→ `AtomicFile` 写入私有目录 `fonts/` → 清缓存 → `bumpRevision()` 触发界面重建；`applyFontToTree` 递归给文本 View 设 `Typeface`；字体没有的字形由系统回退；恢复系统字体即删掉用户字体并清缓存。
- `DataStorage`：两种模式——应用私有 `filesDir` 与外部 `/sdcard/ConlangKey`；切换时若目标目录不存在就复制文件（8 KiB 缓冲）、外部不可用自动回退私有目录；词库、词频、字体都放在该目录下，切模式自动迁移。
- `DictEngine`：后台线程用 64 KiB 缓冲读 `assets/dict.txt`（`词\t候选1|候选2|...`），按键排序成数组 + 二分查找做前缀查询；未加载完先返回空，加载完回调刷新。
- `ConlangDictEngine`：造语词库 `conlang_dict.txt`，一行 `词` + 1~5 个空格/制表符 + 中文释义；`LinkedHashMap` 存词→释义，另存排序键数组用于前缀二分；`recordUsage` 累计词频写 `word_freq.txt`（`次数\t词`），`queryPrefix` 先取前缀命中再按词频降序稳定排序；增删词同步重排键数组并落盘。
- 数字与符号页和快捷符号：`KeyboardView` 的 `numberPage` 模式单独走 `drawNumberPage / handleNumberTouch`；快捷符号列存在 SharedPreferences，长按数字与符号页符号可删除、拖动可排序（`loadQuickSymbols / saveQuickSymbols`）。

### 17.7 深色模式无缝切换的实现（3.0）

旧版 `recreate()` 会让画面白闪一下；3.0 用「旧界面快照 + 圆形挖洞」把过渡藏起来：

1. `toggleDarkWithReveal(toggleBtn)`：取 `android.R.id.content`，`Bitmap.createBitmap(w, h, ARGB_8888)` + `content.draw(canvas)` 给当前界面拍快照；按钮圆心 = `toggleBtn.getLocationInWindow()` 减去 `content.getLocationInWindow()` 再加重心偏移；然后 `Theme.toggle(this)`（写 `dark_mode` 并刷新静态调色板）再 `recreate()`。
2. 快照与圆心暂存到 `static pendingRevealBitmap / pendingRevealCx / pendingRevealCy`，跨 `recreate()` 交给新 Activity。
3. 新 Activity 的 `onCreate`：`setContentView(buildSettingsView())`（或模板页的 `buildTemplateView()`）之后调 `playPendingReveal()`——构造 `RevealOverlay`（继承 `View`，持有旧快照）并以 `FrameLayout.LayoutParams(-1,-1)` 加到 content 最上层。`buildSettingsView()` / `buildTemplateView()` 是从原来的 `onCreate` / `showTemplateChooser` 里抽出来的纯构建方法，便于二次重建。
4. `RevealOverlay.onDraw`：`Path` 先 `addRect(0,0,w,h)`，再 `op(addCircle(cx, cy, radius), Path.Op.DIFFERENCE)` 得到「圆外区域」，`canvas.clipPath()` 后把旧快照缩放到当前视图大小画出来；圆内没有内容 → 直接露出下面的新主题界面。
5. 动画：`ValueAnimator.ofFloat(0, maxRadius)`，`maxRadius = hypot(max(cx, w-cx), max(cy, h-cy))` 即按钮到最远角的距离；时长 480 ms，`DecelerateInterpolator(1.5f)`；`onAnimationEnd` 里 `parent.removeView(this)` 并 `bitmap.recycle()`；`onDetachedFromWindow` 里取消动画、回收位图防泄漏。
6. 因为最终还是 `recreate()`，Activity 主题（AlertDialog、Spinner、Switch、EditText 的默认文字色、状态栏）都会正确切到 `Theme.ConlangIME.Dark`；动画只负责盖住换主题那一帧，所以看不到闪白。截图/重建失败时自动退化为直接切换，不影响功能。3.9.3 起切换改为在同一窗口内完成：不再 `recreate()`，直接重建界面并恢复滚动位置，旧快照仍做圆形揭开（见 17.16）；`recreate()` 只作为异常兜底。

### 17.8 3.0.1 的实现：统一弹窗框架与负间距

**统一弹窗（为什么原生 `AlertDialog` 看起来格格不入）**：`AlertDialog` 的窗口、标题、内容底色、`EditText` 下划线、`Spinner`、`Switch` 全都由平台主题决定，`Theme.ConlangIME` 只改了 `colorAccent` 的几个色值，框体/圆角/文字色仍是系统原生灰底方角，所以弹窗里只有自己 `setBackground` 过的两个按钮像「同一个应用」。

3.0.1 的处理方式是完全绕开 `AlertDialog`：

- `showThemedDialog(title, message, content, negativeText, positiveText, ThemedDialogAction)`：用 `android.app.Dialog` + `requestWindowFeature(Window.FEATURE_NO_TITLE)`，`setContentView(themedDialogRoot(title)…)`；`getWindow()` 里 `setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT))` 去掉系统窗口底、`setGravity(Gravity.CENTER)` 居中、`setLayout(widthPixels * 0.92f, WRAP_CONTENT)` 定宽；`setCanceledOnTouchOutside(true)`。
- `themedDialogRoot(title)`：竖向 `LinearLayout`，`GradientDrawable` 设 18 dp 圆角、`dialogBg` 填充、1 dp `dialogStroke` 描边、18 dp 内边距；标题是 18sp `DEFAULT_BOLD` 的 `textPrimary`。
- `dialogButtonRow() / dialogButton(text, primary, listener)`：右对齐按钮行，左起 8 dp 间距；主按钮用 `btnPrimaryBg` 实心圆角（10 dp、同色描边）+ `btnPrimaryText`，次按钮用 `Theme.buttonBg(this, btnBg, btnStroke, 10, 1)` + `btnText`，都不再用 `Button` 默认的 Material 阴影与 allCaps。
- `ThemedDialogAction.onAction(Dialog)`：返回 `true` 才 `dialog.dismiss()`；校验失败（长按预览毫秒数不在 20–5000、保存文件异常）时 `Toast` 提示并返回 `false`，弹窗留在原地，替代了旧代码的 `AlertDialog.setOnShowListener { getButton(-1).setOnClickListener { … } }` 写法。
- `themedEditText(hint, text, inputType, singleLine)`：去下划线，换成 `inputBg` 填充 + `inputStroke` 描边的 10 dp 圆角 `GradientDrawable`，文字 `textPrimary`、提示 `textMuted`、16sp、内边距 12/10 dp；`setInputType(0)` 表示不指定（文本），8194 = 小数，2 = 数字。
- `themedSpinnerBox(items, selected, Spinner[] holder)`：`Spinner.setBackground(null)` 放进一个圆角 `inputBg` 盒子 + 右侧「▾」箭头，盒子的点击转发到 `holder[0].performClick()`；匿名 `ArrayAdapter` 的 `getView / getDropDownView` 把文字设成 `textPrimary` 15sp，下拉项背景 `dialogBg`；`spinner.setPopupBackgroundDrawable` 给弹出列表也套上圆角 `dialogBg` + `dialogStroke`，避免深色模式下弹出白色菜单。
- `themedSwitch(text)`：`setThumbTintList`（`switchKnob`）/ `setTrackTintList`（开 `btnPrimaryBg`、关 `switchOff`），用 `ColorStateList` 双态着色，替换平台默认紫/灰开关。
- `MaxHeightScrollView extends ScrollView`：`onMeasure` 用 `getResources().getDisplayMetrics().heightPixels * 0.62f` 作为 `AT_MOST` 上限，编辑按键（含展开的字母变体行）与词条管理、文件浏览、文件编辑都不会顶出屏幕。
- 调用点改写：`editKey`（重写为上述组合，`Dialog[] dialogHolder`）、`showHeightDialog`、`showGestureDialog`（内含 `themedEditText`）、`showDictManager` / `showFileBrowser` / `editTextFile`（各自把内容包进 `MaxHeightScrollView`，文件编辑用 `themedEditText(..., singleLine=false)`）、`showImportError`、`confirmReset`、`requestReset`（`message` 版单行文案）。设置主页里的 `langSpinner`（`styleThemedSpinner`）、语言名称框、`显示空白占位符` 的 `Switch`、快捷加词框、以及高度/字号/词距三个 `SeekBar`（`styleSeekBar` 把 progress/thumb 染成 `accentText`、轨道底 `switchOff`）也一并对齐。

**负间距**：

- `KeyboardConfig.wordCnWordGapDp` 默认值 `8.0f → 0.0f`，`fromJson` 缺省 `optDouble("wordCnWordGapDp", 0.0d)`；`safeWordCnWordGapDp` 改为 NaN/Infinite 返回 `0.0f`，范围对称夹紧到 `[-MAX_WORD_CN_WORD_GAP_DP, +MAX_WORD_CN_WORD_GAP_DP]`（`MAX = 40.0f`，常量原本就有于 `KeyboardConfig`）。
- `ConfigCsv` 的 `case "wordCnWordGapDp"` 校验改为 `parseFloat < -MAX || parseFloat > MAX`，两条错误文案改为「应为 -40.0–40.0 之间的数值（单位 dp）」。
- 设置页滑杆：`seekBar2.setMax(800)`、`setProgress(round(safe * 10) + 400)`、读数 `progress2 = (getProgress() - 400) / 10.0f`，读数继续经 `safeWordCnWordGapDp` 夹紧后显示；因此 0 dp 对应 400，负半轴与正半轴完全对称。
- `KeyboardView.candHeightDp()`：`base + cn + gap` 的结果若小于 `base`（46 dp）就取 `base`，保证负间距不会把候选栏压到画不出字；栏内汉字基线（顶 + 5 dp + 字号）与词基线（底 − 5 dp − descent）位置不变，间距为负时二者自然交叠，就是「负距离」的观感。
- `SettingsActivity.WordPreviewView`：两处 `8.0f` 缺省值改为 `0.0f`；`onMeasure / onDraw` 里 `extra = max(0, cnDp + gapDp)`，实时预览与键盘实际高度保持一致下限。

### 17.9 3.1 的实现：按键移动、候选滑动、大小写、可编辑数字与符号页

- **顶部加排与按键移动**：`SettingsActivity.addRowAtTop()` 用 `rows.add(0, 新排)` 插到第 0 排（`addRow()` 仍是 `rows.add(...)` 追加到底部）；编辑弹窗的移动按钮只改 `rows` 的列表顺序（同排 `set` 交换、跨排 `remove + add`），然后 `store.save(config)` → `refreshEditPreview(layout)` → `dismiss()` → `editKey(新坐标)`。`refreshEditPreview` 依据 `editingNumber` 决定刷新主预览还是数字与符号页预览，`editTargetLayout()` 同理返回 `config.numberLayout` 或 `currentLayout()`，所以同一套编辑弹窗同时服务主键盘与数字与符号页。
- **打词模式开关做进功能键**：`KeyboardConfig.Func` 末尾追加 `WORDMODE / SYMBOLS / PAGE_BACK / QUICK_COL`（枚举按 `name()` 持久化，追加不影响旧配置）；`AnonymousClass2 / AnonymousClass35` 两张 switch 映射表分别补上 ordinal 14 / 13–16；`drawKey` 的第 8 个参数从「是否 Shift 高亮」泛化为「是否激活高亮」，`WORDMODE` 键在 `config.wordMode` 为真时套用 `Theme.keyShiftOn`。
- **候选条限宽与横向滑动**：`drawCandidateBar` 先按 19sp 文本宽度 + 24dp 内边距算出每个候选格的目标宽度并夹在 `[46dp, 128dp]`；若总和小于可视宽度则均分填满（保持旧观感），否则 `candContentW = sum`、`candViewW = availW`，绘制起点 `textRight - candScroll`，`canvas.clipRect(textRight, barTop, width, barBottom)` 裁剪；完全不可见的格子在 `candHits` 里放一个空 `RectF` 占位，保证 `hitCandidate` 返回的下标仍等于 `candidates` 下标；可滚动时在两侧画 `‹ / ›`。触摸侧：`TOUCH_CAND` 下按记录 `candDownX`，`ACTION_MOVE` 横向超过 8dp 进入 `candDragging`，`candScroll = clamp(candScroll - dx, 0, maxScroll)` 并更新 `candDownX` 跟随手指；`ACTION_UP` 若拖过则只清按压不选中。数字与符号页的 `NUM_CAND` 用 `numCandDownX / numCandDragging` 做同样的事。`setCandidates` 每次更新候选时把 `candScroll` 归零。
- **Shift 适配大小写**：`OnKeyActionListener.onCharKey` 增加第 4 个参数 `shiftState`，`KeyboardView` 在 `performKeyDef` / Shift 气泡 / 变体选中处传入当前 `shiftState`；`ConlangImeService` 新增 `wordCaseMode`（0 / 1 词首 / 2 全大写）：打词模式下 `shiftState == 2` 置 2，`shiftState == 1` 且正在打第一个字母（`composing.length() == 0` 且输入是大写字母）置 1，随后仍只把**小写**字母追加进 `composing` 参与前缀匹配；`refreshCandidates` 输出前用 `applyWordCase(entry.word, wordCaseMode)` 变换词形（mode 1 只大写首字符、mode 2 全部大写），因此候选显示与上屏一致；`clearComposing` 归零。`ConlangDictEngine.recordUsageNorm` 记录词频时若原词不在词库则回退小写查找，保证词频仍落在词典原词上。
- **可编辑数字与符号页**：`KeyboardConfig.numberLayout`（默认 `DefaultLayouts.numberPage()` 复刻原 4×5 网格：前三排为「快捷符号列 QUICK_COL + 数字 + ⌫」，底排「符 SYMBOLS / 返回 PAGE_BACK / 0 / 空格 / CR」）；`KeyboardView.numberRows()` 改为从 `config.numberLayout` 逐键翻译成 `NumKey`（CHAR→`ACTION_CHAR`，FUNC 按 `BACKSPACE/SPACE/ENTER/SYMBOLS/PAGE_BACK/QUICK_COL` 映射到原 ACTION 常量），不再硬编码。设置页新增「数字与符号页」标题、说明与第二个 `PreviewView`（`numberPreview`），点击按键时置 `editingNumber = true` 再调 `editKey`；`onResume / applyConfigToUi / resetAll` 与语言切换会同步刷新 `numberPreview` 的行高与布局。
- **兼容**：`KeyDef.fromJson` 的 `variantsShifted` 用 `optString(..., "")`；`KeyboardConfig.fromJson` 用 `optJSONObject("numberLayout")`，缺失或解析失败时保留默认数字与符号页；`ConfigCsv.parse` 以**表头列数**作为每行列数校验基准（旧文件 11 列、3.1 – 3.9.3 的 12 列都能过（3.9.4 起为 13 列，多出 `mask`）），`variants_shifted` 列缺失时取空串，`NUMBER` 的 LAYOUT/KEY 行缺失时保留 `base` 里原有的 `numberLayout`（模板 CSV 与旧导出文件均属此列）；`ConfigCsv.toCsv` 固定写 12 列（3.9.4 起为 13 列，新增 `mask`），数字与符号页以 `lang=NUMBER` 的 `LAYOUT` + `KEY` 行导出。

### 17.10 3.2 的实现：间距两段几何、语言列表、编码输入

- **汉字与词语间距为什么之前会「调到底不动」**：3.0.1 的公式是 `barH = max(46, 46 + cn + gap)`，释义字号 `cn` 默认 9 dp 时，`gap < -9` 就已经贴到 46 dp 的下限，之后无论拉到 −40 都不再变化。3.2 把「间距」拆成两段（`KeyboardConfig` 静态方法）：
  1. `candBarHeightDpFor(cfg)`：`46 + cn + gap`，夹下限 `CAND_BAR_MIN_DP = 32`（词语那一行仍完整）；`candBarHeightDp(cfg)` 是它的外层，当前语言 `currentShowsGloss()` 为假（中文 / 英文 / 普通造语未开打词模式）时直接返回 46，不浪费释义行高度。
  2. `cnRowOverlapDpFor(cfg)`：`max(0, 32 - (46 + cn + gap))`，表示释义行还能继续往下压多少；`KeyboardView.drawCandidateBar` 的释义基线按 `barTop + 5dp + cnOverlap + cn` 绘制，所以负间距越深，释义行越压在词语上方（交叠），整段 −40..+40 连续有效。
  - 设置页 `WordPreviewView` 用 `candBarHeightDpFor / cnRowOverlapDpFor` 同步算预览高度与释义 y 偏移（预览始终按打词模式的样子展示）。
- **语言键盘下拉框的绘制**：`SettingsActivity.buildSettingsView()` 里 `langSpinner` 设 `setBackground(null)` 放进一个 `GradientDrawable` 圆角盒（`Theme.inputBg` 填充 + `Theme.inputStroke` 1dp 描边、12dp 圆角、左右 14dp / 上下 12dp 内边距），盒子右侧放 `TextView("▾")`（16sp、`Theme.textMuted`），盒子点击 `langSpinner.performClick()`；`buildLangAdapter()` 的 `getView / getDropDownView` 用 `Theme.dialogBg` 作项背景、`Theme.textPrimary` 15sp 作文字，编码输入语言在名称后拼「（编码输入）」，末项「＋ 添加语言」用 `Theme.accentText` 高亮；`langSpinner.setPopupBackgroundDrawable(...)` 给下拉列表也套圆角盒。`onItemSelected` 里选中末项时不改 `editingLang`，而是把 selection 复位到当前语言再 `startAddLanguage()`。
- **语言列表配置模型**：`KeyboardConfig` 新增内部类 `Language{ id, name, inputMode, layout, heightDp, template }` 与 `List<Language> languages`、`int currentIndex`；常量 `ID_CONLANG / ID_CHINESE / ID_ENGLISH`（向后兼容的 JSON / CSV 键）与 `INPUT_CHAR / INPUT_CODE`（`inputMode`）。`toJson()` 写 `languages[]` + `currentLanguageId`，同时按内置三语言回填 `currentLang / conlang / chinese / english / conlangName / *HeightDp` 等旧字段（永不写空，旧版读得到）；`fromJson()` 先看 `languages`，没有就按旧字段组装三语言，当前语言依次取 `currentLanguageId → currentLang → 0`。判定方法：`currentIsComposing() = isPinyin || isWordComposing || isCode`、`currentShowsGloss() = isWordComposing || isCode`、`isCode() = inputMode == INPUT_CODE && !isConlang && !isPinyin`。
- **添加语言流程**：`ADD_LANGUAGE_LABEL = "＋ 添加语言"`；`startAddLanguage()` 复位下拉选择后 `showTemplateChooser`（`addingLanguage = true`，标题「添加语言 · 选择模板」，按钮来自 `DefaultLayouts.TEMPLATE_TITLES`，多一个「返回设置」）；选模板 → `showInputModeChooser(templateIndex)`（`showThemedDialog` 自绘圆角框：两枚按钮「① 字符输入」「② 编码输入」+ 居中 36dp 圆形 `?` 图标（`GradientDrawable.OVAL`、`Theme.accent` 描边）→ `showInputModeHelp()` 说明两种方案与编码表格式）→ `finishAddLanguage(templateIndex, inputMode)`：解析 `assets/templates/*.csv` 得到模板布局（`loadTemplateLayout`）、`nextLanguageId()` 生成 `L1/L2…`、`uniqueLanguageName()` 重名加 2/3、`languages.add(新 Language)`、`currentIndex = 最后一个`、`store.save`、`setContentView(buildSettingsView())` 并 Toast。
- **编码输入引擎 `CodeDictEngine`**：每种语言一个实例（`get(ctx, langId)` 静态池，`reload()`），文件 `DataStorage.codeFile(ctx, langId) = dir/codes_<id>.txt`；`Entry{ code, symbol, chinese }`；`parseLine()` 把全角空格换半角、去 BOM，`#` 注释跳过，先读编码（读到空白），再要求 1~5 个空白分隔符读出上屏符号，后面若还有内容同样要求 1~5 个空白分隔符，否则视为无效行；行尾只有空白视作无释义。内部用 `code.toLowerCase()` 做 key，`queryPrefix(prefix)` 完全匹配优先、短码优先、最多 30 条；`addLines(list)` 同码覆盖、新码追加并写盘；`exportText()` 输出 `code + " " + symbol + (" " + chinese)?`。
- **输入链路**：`ConlangImeService.onCharKey` 用 `currentIsComposing()` 决定是否进 composing、用 `currentIsWordComposing()` 决定是否套打词模式 Shift 大小写；编码输入时 `wordCompose = false`，所以只做 `toLowerCase` 后 `appendComposing`。`refreshCandidates()` 三支：打词模式 → `ConlangDictEngine.queryPrefix` + `applyWordCase`；编码输入 → `currentCodeEngine().queryPrefix`，`candidates = entry.symbol`、`candidateChinese = entry.chinese`；中文 → `DictEngine`。`reloadCurrentCodeEngine()` 在 `onStartInputView` 与 `switchLanguage` 时调用；`switchLanguage()` 改成 `currentIndex = (currentIndex + 1) % languages.size()`。`KeyboardView` 的打词键高亮改为 `def.func == WORDMODE && config.currentIsConlang() && config.wordMode`，`statusText()` 由 `currentLanguage()` 决定后缀（中文 → 全拼/小鹤双拼、造语 → `·词`、编码 → `·编码`）。
- **设置页其它联动**：`editingLanguage()` 取当前编辑语言，`applyLanguageName()` 改当前语言名并 `refreshLangSpinner()`；`languageModeSummary()` 在语言键盘下方显示「编码输入 · 编码表 N 条」或「打词模式」「拼音输入」等状态；`codeRow / codeStatus` 由 `updateCodeSection()` 控制显隐与文案（3.3 起编码表被做成独立「编码表」区块并排到造语词库之前、按输入方案自适应显示，详见 17.11），`startExportCode()` 用 `ACTION_CREATE_DOCUMENT`（`codes_<id>.txt`）导出，`startImportCode()` 用 `ACTION_OPEN_DOCUMENT` 读入（上限 8 MiB）→ `addLines` → Toast 新增/总数；`showHeightDialog()` 改为遍历 `languages` 生成每个语言一条滑杆，回写各自 `heightDp`；`resetCurrentLayout()` 对新增语言按 `template` 重新解析模板布局、对内置三语言恢复默认；`ConfigCsv` 的 `SETTING` 解析新增 `languageOrder / currentLanguageId` 与 `lang.<id>.name|mode|heightDp|template` 四类键。
- **术语统一落地**：`funcDisplayName` 改为「打词模式开关 / 符号大全（打开字符表）/ 返回上一页（关闭数字与符号页）/ 快捷符号列（数字与符号页）」；`buildWordModeSection` 标题「打词模式与中文释义」、开关「造语 · 打词模式」；`buildDictSection` 标题「造语词库」、按钮「导入造语词库 / 管理造语词条 / 快捷加造语词… / 添加造语词条」；说明文案里的词库行格式统一为 `<造语词> … <中文释义>`；设置页下拉标题改为「语言键盘」、名称框改为「当前语言名称」。

### 17.11 3.3 的实现：自适应区块、快捷写入编码、左下角灰色问号键

- **区块容器化**：`buildWordModeSection / buildDictSection / buildCodeSection` 都先把内容装进各自的竖向 `LinearLayout`（`wordModeSection / dictSection / codeSection`），再 add 到主页；`buildCodeSection` 新建「编码表」区块（标题 + 状态行 `codeStatus` + 按钮行 `codeRow`（导入编码表 / 导出编码表）+ 多行 `codeQuickEdit` +「添加编码条目」按钮），调用位置放在 `buildWordModeSection` 之前，于是编码输入时它天然出现在造语词库之前。
- **显示规则集中在 `updateCodeSection()`**（3.2 就有、3.3 扩展）：按 `editingLanguage()` 算 `isCode / isConlang` → `codeSection` 仅编码输入显示；`wordModeSection` 造语与编码输入显示（并把标题 `wordModeTitle` 在「打词模式与中文释义」与「中文释义样式」间切换，`wmSwitchView` 只在造语时显示）；`dictSection` 仅造语显示；再刷新编码表状态行，并在语言 id 变化时清空 `codeQuickEdit`。`buildSettingsView()` 末尾、`onEditingLanguageChanged()`、`onResume()`、导入编码表与添加编码条目后都会调它。
- **快捷写入编码**：`codeQuickEdit` 用 `themedEditText`，`TextWatcher` 里按换行数把 `minLines / maxLines` 调到 2–8；「添加编码条目」把文本按 `\r?\n` 拆行交给 `CodeDictEngine.addLines()`（内部逐行 `parseLine`，无效行直接跳过；同编码覆盖），返回新增条数并用 Toast 提示，随后 `updateCodeSection()` 刷新状态行并清空输入框。
- **问号键**：`showThemedDialog` 新增带 `leading` 视图的 7 参重载——按钮行（`dialogButtonRow`，右对齐）先放 `leading`，再放一个 `weight=1` 的 `View` 占位把按钮推到右侧，于是问号键与「取消」同行且靠左下角。问号键本身改为 `Theme.textMuted` 文字 + `Theme.switchOff` 1.5dp 描边（灰），去掉 `helpLabel`；`showInputModeChooser` 改调 7 参版本；`showInputModeHelp` 文案同步为「字体下方、造语词库之前的编码表区」。
- **按钮顺序**：配置导入导出按钮行改为先「导入配置（CSV）」后「导出配置（CSV）」。

### 17.12 3.4 的实现：自绘语言列表、拖动排序、删除语言

- **为什么换掉 `Spinner`**：`Spinner` 的下拉浮层由系统 `ListView` 承载，行内再嵌可点 / 可拖的控件时事件会被条目点击吞掉，弹窗宽度也不受控（右侧大片空白）。3.4 去掉 `langSpinner / langAdapter / spinnerUpdating`，语言键盘框里只放一个 `TextView langBoxLabel`（weight=1、超出省略号）+ `▾` 箭头，点击调 `showLanguageMenu()`；`refreshLangSpinner()` 简化为刷新框上的文字（`langDisplayLabel()` 拼「（编码输入）」后缀），所有原调用点（改名、添加、导入、恢复默认）不用改。
- **弹窗结构**：`showLanguageMenu()` 用 `showThemedDialog("语言键盘", null, content, "关闭", null, null)`，内容是一个 `MaxHeightScrollView` 包着竖向 `LinearLayout list`——每个语言一行 `row`（水平 `LinearLayout`：名称 `TextView` weight=1 + `≡` 把手 + `×` 删除），全部 `rows[i]` 存进 `LinearLayout[] rows` 供拖动时计算位置；行尾一条分隔线 + 强调色「＋ 添加语言」。行点击：关弹窗 → `editingLang = index` → `refreshLangSpinner()` → `onEditingLanguageChanged()`；「＋ 添加语言」点击：关弹窗 → `startAddLanguage()`。
- **拖动排序**：`≡` 的 `OnTouchListener`——`DOWN` 记录 `dragFrom / dragTarget / dragStartY(rawY)` 并 `requestDisallowInterceptTouchEvent(true)`（防止弹窗里的 `ScrollView` 把手势当滚动拦截）；`MOVE` 用 `rows[dragFrom].getTop() + height/2 + dy` 算被拖行中心，遍历所有行中心找最近的一行作为 `dragTarget`，变化时 `applyRowHighlight(rows, dragFrom, dragTarget)`（被拖行 `Theme.keyFunc` 底 + `Theme.accent` 1dp 描边，落点行透明底 + 1.5dp 强调色描边）；`UP` 时若 `dragFrom != dragTarget` 调 `moveLanguage(from, to)`：`languages.remove(from)` → `add(to, moved)`，`config.currentIndex` 与 `editingLang` 用 `remapLanguageIndex()` 随动（被移动项跟着走到 `to`，区间内其它下标 ±1），`store.save` → `refreshLangSpinner()` → `onEditingLanguageChanged()`，然后关掉旧弹窗按新顺序重开 `showLanguageMenu()` 方便继续调整。语言键的 `switchLanguage()` 本来就是 `currentIndex = (currentIndex + 1) % languages.size()`，CSV 导出的 `languageOrder` 也是遍历 `languages`，所以排序天然同步。
- **删除语言**：`×` 只在 `!isBuiltinLanguage(lang) && languages.size() > 1` 时可见（否则 `INVISIBLE` 占位保持对齐），颜色亮色 `#D32F2F` / 深色 `#FF6B6B`；点击先关列表弹窗再 `confirmDeleteLanguage(index)` → `showThemedDialog("删除语言", msg, null, "取消", "删除", action)`；确认后 `languages.remove(index)`、`currentIndex` 若大于被删下标则 -1、等于则夹到 `min(index, size-1)`，`editingLang = min(index, size-1)`，`store.save`，`setContentView(buildSettingsView())` 整页重建，Toast 提示。编码表文件故意不删（避免误删用户词条），文案里已写明。

### 17.13 3.5 的实现：打词模式与造语词库常驻显示

- **根因**：3.3 在 `updateCodeSection()` 里写了 `wordModeSection.setVisibility((isCode || isConlang) ? 0 : 8)`、`wmSwitchView.setVisibility(isConlang ? 0 : 8)`、`dictSection.setVisibility(isConlang ? 0 : 8)`，把只作用于造语的全局设置跟着「当前编辑语言」藏了起来；默认语言被切到中文 / 英文 / 新增语言时，这两节整块不显示，看起来像打词模式被删了。输入侧 `KeyboardConfig.currentIsWordComposing() = currentIsConlang() && wordMode`、`ConlangDictEngine` 前缀匹配、功能键「打词模式开关」（`Func.WORDMODE`）均保持原样，未做改动。
- **改法**：`updateCodeSection()` 中 `wordModeSection / wmSwitchView / dictSection` 一律 `setVisibility(0)`，`wordModeTitle` 固定显示「打词模式与中文释义」；`codeSection` 仍按 `isCode` 显隐，编码表状态行、`codeQuickEdit` 清空逻辑不变。由于 `buildWordModeSection / buildDictSection` 的说明文案已写明「打词模式仅作用于内置的『造语』语言」，编辑其他语言时也能一眼看出这套设置属于造语。

### 17.14 3.6 的实现（一）：组码字母先上屏、候选替换组码

- **改在哪里**：`ConlangImeService` 新增布尔字段 `composingOnScreen` 与方法 `pushComposingToEditor()`：`appendComposing(char)` 追加字母后先 `ic.setComposingText(composing, 1)`（字母带下划线显示在输入框），再 `refreshCandidates()` 刷新候选栏；`handleBackspace()` 删掉组码末字母后同样调 `pushComposingToEditor()`，组码删空时 `ic.commitText("", 1)` 把屏幕上的组码文字一并去掉。
- **为什么点候选就是「替换」**：`commitText(str)` 走 `InputConnection.commitText(str, 1)`，按 Android 输入法约定会把当前 composing 区整体替换成提交文本并结束 composing，所以不需要额外的删字步骤；`commitText` 里顺手把 `composingOnScreen` 置 false，随后 `clearComposing()` 就不会再删一次。
- **丢弃未选完的组码**：`clearComposing()` 拆成三种情况 —— `composingOnScreen == true` 时 `commitText("", 1)` 丢弃屏幕上带下划线的组码（切语言、关打词模式、切换输入框时不再把半截字母留在输入框里）；否则若 composing 非空仍 `finishComposingText()`；最后统一清空 composing / 候选 / `wordCaseMode` / `composingOnScreen`。`onClearAllText()` 清空输入框前也复位该标记（它原本就会 `finishComposingText()` 后再整段删除）。
- **覆盖范围**：打词模式（造语）、拼音（中文）、编码输入三种 composing 模式共用一个 composing 缓冲区与 `appendComposing`，因此一并生效；非 composing 语言（英文 / 字符输入新语言）直接 `commitText`，不受影响。候选栏状态文字、候选限宽与横向滑动、中文释义行、Shift 大小写适配均未改动。

### 17.15 3.6 的实现（二）：自定义强调色与实时预览

- **数据与读取**：`Theme` 新增静态字段 `customAccentLight / customAccentDark`（RGB，0 = 默认）与常量 `KEY_ACCENT_LIGHT / KEY_ACCENT_DARK / DEFAULT_ACCENT_LIGHT(#2E7D32) / DEFAULT_ACCENT_DARK(#1B5E20)`；`Theme.sync(Context)` 同时读 `dark_mode` 与两个强调色键；`saveCustomAccent(ctx, light, dark)` 写盘并立即 `apply(dark)`；`resetCustomAccent(ctx)` 即写 0。`apply(boolean d)` 先按旧逻辑写完整套基础色板，末尾调 `applyCustomAccent(d)` —— 该模式为 0 时直接 return，所以深色的**默认配色与 3.5 逐字段一致**；3.9.4 起浅色模式为 0 时改用 `#FF699F` 走同一套派生，作为浅色默认强调色（`DEFAULT_ACCENT_LIGHT` 常量仍是 `#2E7D32`，深色模式的描边继续用它，因此深色不变）。
- **派生规则**：`applyAccentToPalette(Palette p, int c)` 用纯函数派生：浅色保留「白底 + 强调色描边 / 字」（`btnBg` 白、`btnStroke = btnText = c` 经 `readableOn()` 调到对白底对比度 ≥ 3.0），深色保留「强调色实底按钮」（`btnBg = c`、`btnText = contrastText(c)`）；其余派生 `accent / accentText / onAccent / btnPrimaryBg / toggleBg / toggleStroke / keyFunc（白或 kbBg 与 c 混色）/ keyShiftOn / hintBg / hintText / composing / previewKeyFunc / previewShift / previewWord / symbolAccent / symbolBtnText`；浅色分支另派生输入控件配色——`inputBg` 与白 0.94 混色、`inputStroke / dialogStroke` 0.74 混色（3.9.5 起），`applyCustomAccent` 把这三个字段写回全局色板。颜色工具：`mix(a,b,r)` 线性混色、`darken(c,f)` 通道缩放、`contrastText(bg)` 按相对亮度选深 / 白字、`readableOn(c,bg)` 逐步加深或提亮直到对比度 ≥ 3.0。
- **新增 `Theme.onAccent`**：「强调色底上的字色」，浅色默认白、深色默认 `accentText`；`KeyboardView.drawShiftPreview` 的 Shift 气泡字色与描边从硬编码白 / `accentText` 改为 `Theme.onAccent`，亮强调色下不会出现白字白底。
- **预览色板 `Theme.Palette` + `previewPalette(dark, rawAccent)`**：把预览需要的字段（窗口底、描边、文字、输入框、键盘、候选、开关、强调角色等）装进一个静态结构体，按「浅 / 深 + 强调色」各算一份，左右两个预览可同时用两套配色绘制而不改全局静态字段；`applyCustomAccent()` 也是把当前静态字段装进 `Palette` → `applyAccentToPalette()` → 写回，规则只有一份。
- **界面**：`SettingsActivity.showAccentDialog()` —— `MaxHeightScrollView` 内从上到下为标题行（浅色模式 / 深色模式）、转盘行、输入框行、预览行；`ColorWheelView` 用 `SweepGradient`（红→黄→绿→青→蓝→品红→红）画色相、`RadialGradient` 叠加白色→透明画饱和度，触摸取 `atan2(dy,dx)` 得色相、`dist / radius` 得饱和度，明度取 1，圆点标记跟随 `setColor()` 同步；`hexColorEdit()` 用 `InputFilter` 只放行 0–9 / a–f / # 并限长 7 位，`parseHexColor()` 支持 6 位与 3 位缩写，非法值不更新预览、保存时提示；两列由 `syncing[]` 标志防止「转盘 → 输入框 → 转盘」循环回调。
- **预览绘制**：`AccentPreviewView` 按 `Theme.Palette` 画一张主界面缩略图（圆角裁切 + 窗口底、右上圆钮、启用 / 切换按钮、语言键盘标题与下拉框、键盘高度按钮、打词模式开关、候选栏（组码色 + 强调色高亮候选格）、三排键盘（功能键 `keyFunc`、Shift 激活键 `keyShiftOn/accentText`））；每次转盘或输入框变化都重建两份 `Palette` 并 `invalidate()`。
- **保存 / 恢复默认**：保存时把等于默认色的值折算成 0 存储，`Theme.saveCustomAccent` + `Theme.sync` 后 `setContentView(buildSettingsView())` 整页重建（沿用 3.0 的整页重建方式）；「恢复默认」是 `showThemedDialog` 的 `leading` 按钮，点击后 `Theme.resetCustomAccent` 并重开页面。转盘放在 `MaxHeightScrollView` 里，`ACTION_DOWN` 时 `requestDisallowInterceptTouchEvent(true)` 防止拖动取色被滚动截走。

### 17.16 3.7 – 3.9.5 的实现细节补充

- **3.7**：进入组码的判定由「仅 ASCII 字母」放宽为「任意单个字母」，并解除「仅造语语言」限制；组码条件为「造语语言或模板语言」且非拼音、非编码。
- **3.8**：模板选择后重新弹出输入方案选择，按所选方案写入配置后再进设置页，与「＋ 添加语言」共用同一套逻辑。
- **3.9**：模板应用改为与「＋ 添加语言」相同的构造路径（`loadTemplateLayout` + `Language` 构造），整段 `Throwable` 兜底；打词组码范围改为「造语语言或模板语言」，内置英文不再被吸进组码。
- **3.9.1**：修复手写粘合方法 `access$5` 用 `invoke-direct` 调用 public 方法导致的 `IncompatibleClassChangeError`（新用户选输入方案必闪退的真正根因）；选「编码输入」时按「＋ 添加语言」路径处理（内置造语语言 `isCode()` 恒为 false，直接写 `inputMode=code` 不生效）；「查看已有编码」与红 × 删除由新增类 `EntryLists` 提供（`classes2.dex`），经公开入口复用应用的自绘弹窗，原有方法可见性一律不动；模板应用保存后直接 `setContentView(buildSettingsView())`，不再 `recreate()`。
- **3.9.2**：`ConlangImeService.onCharKey` 去掉 `isAsciiLetter` 门槛并改调新增的 `appendComposingText(String)`；`handleBackspace` 重写为按 Unicode 码点删除（代理对整对删除）；按键文本整段 `toLowerCase(Locale.ROOT)` 后进入组码缓冲。
- **3.9.3**：manifest 主题新增 `windowSplashScreenBackground`（Android 12+ 冷启动深色不再白底）；深浅色切换改为同一窗口内完成（截图 → 翻转主题 → 重建界面 → 旧截图盖顶做圆形揭开动画并恢复滚动位置，新增 `ThemeToggle`，失败自动回退 recreate）；「编辑按键」按钮改用 `addButtonSmall`（13sp/8dp）并加大行距。
- **3.9.3 修复（打开闪退）**：`SettingsActivity` 引用了未打包的 `EntryLists` / `ThemeToggle` 类，`editKey` 里还有按虚方法方式调用私有方法的指令，ART 校验不过，一打开就闪退；修复为补入缺失类并改正调用方式。
- **3.9.3 修复（诊断设施）**：新增 `CrashLogApp`（Application）全局异常捕获，崩溃堆栈与启动打点写入 `/storage/emulated/0/zaoyu_trace.log` 与 `zaoyu_crash_log.txt`；`onCreate` 全流程 `Throwable` 兜底，异常时清配置、提示并回模板页，不再直接闪退。
- **3.9.4**：删除 3.9.3 热修包里与 `classes2.dex` 同名的 `ThemeToggle` / `EntryLists` 占位类——同名类只能有一份，系统只加载第一个 dex 里的那份，导致切换退回了重建页面；同时清掉无人引用的 `EntryManagerDialog`。揭开动画半径按窗口尺寸计算；模板按钮与输入方案提示固定从左到右排；浅色默认强调色改为 `#FF699F`（深色不变）；新增「假面」`KeyDef.mask`：`KeyMask` 负责编辑与键帽显示，`SettingsActionBridge` 把它的回调适配成弹窗动作，JSON 键名 `mask`，CSV 第 13 列 `mask`（可选）。
- **3.9.5**：`applyAccentToPalette` 浅色分支补上输入控件配色派生（`inputBg` 与白 0.94 混色、`inputStroke / dialogStroke` 0.74 混色），`applyCustomAccent` 同步写回：浅色的输入框、下拉框与弹窗描边跟随强调色（默认粉或自定义色），深色保持固定配色。
- **3.9.6**：设置页由新增类 `SettingsPages` 重建为四屏结构（当前屏在进程内记忆、主题切换重建后保持）；原有区块构建器与相关字段经 `SettingsActivity` 新增的公开包装复用；根视图挂一个零尺寸的 `storage_status` 标记视图，任何屏下深浅色切换仍能识别设置页。重置动作：布局走原有 `resetCurrentLayout / resetAll`，清空编码表 / 词库 / 词频直接写空文件后 `reload()`，「清除所有配置重新开始」沿用原有两次确认流程。`KeyboardConfig` 默认 `wordMode = true`（新配置与缺省键的旧 JSON 都生效，已显式保存的值不变）。
- **3.9.7**：导航岛按设计稿还原：`IslandBar` 自绘指示药丸（浅色用加深的强调色，深色用强调色本身），激活项显示页名、其余项仅黑白图标；药丸支持点按与按住拖动（跟随手指、松手吸附最近页并动画归位）；整岛外围由 `HaloDrawable` 画多层渐隐描边形成晕影；第一屏由「键盘」改名「语言」。
- **3.9.8**：修复导航岛变形：指示药丸此前以 MATCH_PARENT 高度放进自适应高度的容器，测量时取到全屏高度，把整个岛撑成竖贯屏幕的柱子；改为从行高推导的显式像素高度。emoji 图标换成自绘矢量图形（`IconView` 用 Canvas 画环球 / 网格 / 画笔 / 循环箭头），可着色、跨设备一致，实现真正的黑白极简；药丸保持当前主题色、图标与页名用加深后的主题色（深色模式相应提亮），晕影改为紧贴岛边渐隐的三层描边。
- **3.9.9**：药丸配色按设计稿重做——背景 `Theme.keyFunc`（键盘功能键的浅强调色，浅深两态各自取值），图标与页名浅色模式用 `darken(accent, 0.55)`、深色用 `accentText`；岛加 4/7dp 内边距让药丸留白；晕影改为 22 层细描边按 `exp(-d²/2σ²)` 衰减（σ=3dp），`setElevation` 保持 0。「美术」屏改名「其他」，图标改为自绘三点；新增 `KeyStats`（`key_stats.txt`，`次数	键文本`，`onCharKey` 入口处对最终键文本计数，防抖写盘）与两个统计视图——`WordBarChart`（读 `word_freq.txt`，打包 long 排序代替比较器类，双指捏合缩放、拖动平移，放大后显示词名与次数）、`KeyStatsBoard`（每次绘制时读当前语言布局，逐键显示 `KeyStats.countKey(normal, shifted)`）。

### 17.17 4.0 的实现：候选栏扩展

- **整体做法**：4.0 不重写原有类，新增 `CandUI` 一个类，单独编译成 `classes3.dex` 并入 APK；`KeyboardView` 只做四处挂接——`drawCandidateBar` 改为转调 `CandUI.drawBar`，`onDraw` 开头先问 `CandUI.drawExpanded`（返回 true 就跳过键盘绘制，整块画布交给候选面板），`onTouchEvent` 在数字页判定前先交给 `CandUI.onTouch`（只吃设置键、箭头与展开面板的触摸，其余照旧交给原逻辑）。`setCandidates` 末尾通知 `CandUI.onCandidatesChanged`，候选清空或组码清空时自动收起面板。
- **候选栏**：`drawBar` 复刻原绘制流程（组码 / 语言名称、候选格 46–128 dp 限宽、释义行、`candHits` 命中区、按下高亮、`‹` / `›` 滑动提示），把左右内边距从 10 dp / 0 dp 改为各 16 dp；候选总宽超出时在右侧预留 26 dp 给箭头并记录 `chevronRect`，箭头用 1.8 dp 圆头折线画。状态文字过长时等比缩字，给右侧设置键让位。设置键直径 34 dp、距右 12 dp，可见条件与语言名称一致（`composing` 为空）；圆底取 `Theme.keyFunc`，8 齿 + 圆环 + 中心镂空画成齿轮，颜色取 `Theme.accentText`，不画描边。
- **展开面板**：`CandUI.State` 以 `WeakHashMap<KeyboardView, State>` 挂在键盘视图上，记录展开状态、纵向滚动量、按下格与拖动起点。面板按 4 列切格（`cellW = (w - actionW) / 4`，`cellH = h / 4`），右侧操作栏宽取 62 dp 与 19% 宽的较大值；绘制时只画可见行，分隔线、按下高亮与释义灰字沿用候选栏配色。触摸：纵向位移超过 8 dp 判为拖动、只滚不选；未拖动时按落点分派——网格内选中候选，操作栏四格依次为收起、退格、`onRetype()`、回车。`OnKeyActionListener` 为此新增 `onRetype()`，服务侧实现为清空组码并刷新候选；`onKeyDown` 的返回键先调 `CandUI.collapseExternal` 收起面板。
- **设置键跳转**：`openSettings` 用 `setClassName` 显式指向 `com.conlang.ime.SettingsActivity` 并带 `FLAG_ACTIVITY_NEW_TASK`，从输入法服务上下文也能拉起；整段 `Throwable` 兜底，失败不影响输入。
- **导航岛留白**：`SettingsPages$IslandBar` 构造函数的水平内边距由 4 dp 改为 12 dp；`place()` 与拖动时的药丸定位（4.0 起为 `dragMove()`）计算指示药丸 `leftMargin` 时再减去 `getPaddingLeft()`（原先 `tabLeft()` 已含父容器内边距、又按 4 dp 偏移一次，导致药丸左侧与岛边只隔 4 dp、右侧超出 4 dp 被裁掉），现在药丸在选中项左右各留 4 dp，距岛边左右各 8 dp，与上下 7 dp 的留白基本对称。
- **符号大全编辑（4.0 追加）**：`SymbolOrder` 只做数据，用 `symbol_panel` 这组 SharedPreferences 存 `category_order`（分类名列表）、`symbol_order`（分类 → 符号顺序）、`freq`（开关）与 `usage`（符号 → 上屏次数）；`categories(Context)` 按分类顺序和分类内手动顺序还原出 `SymbolData.Category` 列表，开启 `freq` 时再按 `usage` 做稳定降序排序，结果带版本号缓存，设置页改完下一次键盘重绘即生效。`SymbolPanelView.onDraw` 原来直接读 `SymbolData.CATEGORIES`，改为读 `SymbolOrder.categories(getContext())`；`ConlangImeService.onSymbolCommit` 在提交前调 `SymbolOrder.record` 累加次数（延迟写盘）。`SymbolEditor` 负责在 `SettingsPages.numberPage` 里追加「符号大全」标题、说明与编辑区：`SymbolEditorView` 复刻键盘里符号面板的标签条与符号格，长按分类标签左右拖动重排分类，长按符号拖动重排同一分类内的符号，改动即时写回 `SymbolOrder`；`SymbolEditor.createSwitch` 生成「符号按使用频率排序」开关，切换后写盘并刷新预览。`SettingsPages.numberPage` 只在原有「数字与符号页预览」之后追加这一块，其余页面未动。导航岛的裁切修复是在 `IslandBar` 构造函数 `setPadding` 之后补一句 `setClipToPadding(false)`，药丸及其晕影画到内边距区域时不再被 View 边界裁掉。
- **编码模式词库（4.0 追加）**：新增 `CodeWords.fill(ctx, langId, composing, candidates, chinese)`，`ConlangImeService.refreshCandidates` 的编码分支改为调用它。它先用 `CodeDictEngine.queryPrefix(composing)` 给出原有编码表候选，再把 composing 按编码表做贪心最长匹配解析成上屏符号串（`CodeDictEngine.allEntries()` 构建 code→symbol 映射，逐位取最长可匹配编码，解析不动即停），用解析结果调 `ConlangDictEngine.queryPrefix(符号串)`，命中词条按「word=符号串、chinese=含义」追加到候选末尾（去重、上限 30）。词库文件仍是 `conlang_dict.txt`，条目 `12 你好` 由现有 `parseLine` 解析为 word=`12`、chinese=`你好`。**默认释义**：词条没写中文时调 `CodeWords.meaning(engine, composing, word)`——用 `allEntries()` 建 symbol→chinese 映射（最长符号优先），把词条本身逐段切开拼接各段中文，如 `12` → 你+好 = 你好、`123` → 你+好+吗 = 你好吗、`1212` → 你好你好；某段切不开就返回空串（候选栏按「显示空白占位符」开关显示 `○` 或留空）。词条自带含义时不调用 `meaning`。
- **导航岛无级拖动与预选中（4.0 追加）**：`IslandBar` 新增 `dragStart()`、`dragMove(float)` 与 `downRawX / dragBaseL / dragReady / dragPillW / dragPre / dragTabL / dragTabR / expanded / pendingStart / pressRawX / tapIdx / noAnimPlace` 等字段。按下（`ACTION_DOWN`）时记录 `downRawX`、清 `dragReady` 与 `pendingPlace`、取消归位动画，用 `nearest(getX())` 记下按下的项 `tapIdx`，置 `expanded=true` 调 `style(tapIdx)` 并请求重排（`style` 在按住时把未选中项的页名设为 `INVISIBLE`——保留占位、宽度不变，所以拖动中药丸和标签不会因文字显隐而抖动，只有被选中那项 `VISIBLE`；松手后未选中项恢复 `GONE`，岛缩回常规宽度）；下一次 `onLayout` 里 `pendingStart` 触发 `dragStart()`：药丸宽度取 `tab0.width + 8 dp`，缓存四个 tab 的左右边界，`place(tapIdx,false)` 把药丸放到按下项，记 `dragBaseL = tabLeft(tapIdx) - 4 dp` 后置 `dragReady=true`。之后每次 `ACTION_MOVE` 调 `dragMove(rawX)`：`left = dragBaseL + (rawX - downRawX)`（夹在首尾 tab 外扩 4 dp 的范围内），直接写 `indicator` 的 `leftMargin / width / topMargin / height` 并重排，药丸连续跟手、宽度不变；再逐个算药丸与各 tab 的重叠宽度，取重叠最大的下标 `best`，与 `dragPre` 不同就更新 `dragPre` 并 `style(best)`（非当前项 → 黑白图标且页名隐藏；当前项 → 更深的强调色图标 + 页名；未达 50% 的原项保持药丸色）。`ACTION_UP` 时置 `noAnimPlace` 跳过归位动画、清展开状态，切到 `dragPre`（没拖动过则用 `tapIdx`），由 `switchTo` 触发 `place(page,false)` 吸附到目标项；未超过 50% 时 `dragPre` 仍是原页，于是回到原来的屏。`ACTION_CANCEL` 恢复原页样式。`onSizeChanged` 只调 `super`，拖动中或初始化时不会把药丸拉回原位；`Place.run` 在 `pendingPlace` 期间直接返回，避免旧动画抢位置。**页面切换与防闪烁**：`switchTo` 先 `setPage`（刷样式并安排药丸归位），若 `holder` 里已经是目标页（例如松手后没换页）就直接返回，不再 `removeAllViews` 重建；确实要换页时移除旧页、加上新页后把新页 `alpha` 直接设为 1，不再先设 0 再跑 140 ms 淡入，所以松手和点按切换都不再有空白闪烁。

<a id="sec-18"></a>

## 18. 致谢

本应用未引入第三方运行时库；键盘绘制、输入逻辑、词库解析、CSV、配置与字体导入均为项目内实现。感谢 Android Open Source Project 提供平台基础。

- **小鹤双拼**（何海峰 / 散步的鹤）：双拼键位方案。

在代码整理、文档撰写与测试辅助过程中，以下模型提供了帮助：

- DeepSeek-V4.1-Flash
- 豆包（Doubao）
- GLM-5.4
- GLM-5.3-Flash
- hy4
- hy4-Flash
- Microsoft Copilot
- MiniMax-M3.1-Flash
- TRAE Auto Model

感谢以上项目、社区与模型；若有遗漏或署名不准确之处，欢迎指出并补充。

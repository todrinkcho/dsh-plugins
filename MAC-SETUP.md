# 在 macOS 上安装 todrink 的 DSH 插件

适用对象：用 Mac 的 DSH 用户。  
验证基线：DSH **0.2.2-rc.5**（`@deepseek-ai/dsh@0.2.2-rc.5`），插件版本见下表。  
结论先给：**10 个插件里 9 个可以在 macOS 装，`@todrink/dsh-chime` 是 Windows 专用，Mac 不要装**。

---

## 0. 先确认三件事

1. **DSH 版本**：DSH → 设置 → 通用 → 更新通道，看当前版本；或让 DSH 自己报 `package.json` 里的 `version`。本批插件按 `0.2.2-rc.5` 验证；`0.2.3-alpha.x` 属于另一条预览线，UI 内部结构可能已变，装了以后界面错位属正常，见第 6 节让 DSH 提 PR。
2. **芯片**：Apple Silicon（M 系列）用官方桌面版最省事；Intel Mac 若没有对应 dmg，用 `npx @deepseek-ai/dsh web`（Node 22.19+）。
3. **DSH_HOME**：默认 `~/.dsh`。插件装在 `~/.dsh/profiles/desktop/`，不是 App 安装目录里。

> 桌面版第一次打开如果被 Gatekeeper 拦：右键 App → 打开；仍不行再执行  
> `xattr -dr com.apple.quarantine "/Applications/DeepSeek Harness.app"`。

---

## 1. 安装（三种方式，选一种）

### 方式 A：图形界面（最稳）

侧栏 **插件** → **添加插件** → 包名填 `@todrink/dsh-http` → 安装。  
要固定版本就写 `@todrink/dsh-http@0.1.5`。逐个装完后再 **Cmd+Q 完全退出**、重新打开。

### 方式 B：让 DSH 自己装（推荐给不熟悉命令行的朋友）

把下面这段直接发给 DSH：

```text
请帮我安装 todrink 的 DSH 插件。规则：
1) 用 plugin_manager 的 install_bundle 逐个安装以下 9 个 npm 包，不要安装 @todrink/dsh-chime（它仅支持 Windows，macOS 上会报平台不支持）：
@todrink/dsh-http @todrink/dsh-usage @todrink/dsh-session-delete @todrink/dsh-better-titles @todrink/dsh-recents @todrink/dsh-folders @todrink/dsh-better-topbar @todrink/dsh-shortlong @todrink/dsh-better-sidebar-fold
2) 每装一个告诉我结果（application 字段），失败就停下来说明原因，不要跳过。
3) 全部装完后提示我完全退出 DSH 再重开；不要自己重启 DSH。
4) 重开后逐项验证：插件列表里 9 行是否都在、侧栏是否出现「最近会话」、顶栏入口是否搬到了窗口顶部、设置里是否出现「用量账本」、项目文件夹入口是否可打开。
```

### 方式 C：命令行

> 下面以桌面端的 `desktop` profile 为例。若你用的是 `npx @deepseek-ai/dsh web`，把 `--profile desktop` 换成 `--profile web`；不确定就先 `dsh --dump-config` 看 profile 名。

先确认 `dsh` 在不在 PATH：

```bash
which dsh && dsh --version
```

在就用：

```bash
dsh plugin --profile desktop add \
  @todrink/dsh-http \
  @todrink/dsh-usage \
  @todrink/dsh-session-delete \
  @todrink/dsh-better-titles \
  @todrink/dsh-recents \
  @todrink/dsh-folders \
  @todrink/dsh-better-topbar \
  @todrink/dsh-shortlong \
  @todrink/dsh-better-sidebar-fold
```

不在 PATH 时，可以用 DSH 桌面端自带的 CLI（先确认路径存在）：

```bash
DSH="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"
"$DSH" plugin --profile desktop add @todrink/dsh-http
```

> 一次装 9 个时，pnpm 会一起解析；任何包失败整条命令都会失败。所以**不要把 `dsh-chime` 混进来**。

---

## 2. 本批插件与 Mac 状态

| 包 | 版本 | Mac 状态 | 说明 |
|---|---|---|---|
| `@todrink/dsh-http` | 0.1.5 | ✅ 静态检查通过 | 纯 Node `http/https`，与平台无关 |
| `@todrink/dsh-usage` | 1.3.6 | ✅ 静态检查通过 | `os.loadavg()` 在 macOS 可用；Windows 才走的空值分支不影响 |
| `@todrink/dsh-session-delete` | 1.0.3 | ✅ 静态检查通过 | 删除 `~/.dsh/sessions` 下的会话目录，路径用 `path.join` |
| `@todrink/dsh-better-titles` | 1.0.1 | ✅ 静态检查通过 | 优先从 `process.resourcesPath/app.asar/dsh` 解析内置包，macOS 正确；`execPath` 那条是 Windows 形状的兜底，不会先命中 |
| `@todrink/dsh-recents` | 0.2.1 | ✅ 静态检查通过 | 纯 Web 客户端插件 |
| `@todrink/dsh-folders` | 0.3.4 | ✅ 已有 darwin 适配 | 自带 `[data-platform='darwin']` 顶部留白；大小写策略见 3.4 |
| `@todrink/dsh-better-topbar` | 0.1.2 | ⚠️ 需实机确认 | 用侧栏实测坐标定位，理论上跟随标题栏；Mac 红绿灯可能压住最左侧图标 |
| `@todrink/dsh-shortlong` | 1.1.1 | ✅ 静态检查通过 | 纯 Web 客户端插件 |
| `@todrink/dsh-better-sidebar-fold` | 0.6.1 | ✅ 静态检查通过 | 源码 fork 的官方工作区列表，Web 层同一套；强耦合 rc.5 |
| `@todrink/dsh-chime` | 1.0.3 | ❌ 不可用 | `package.json` 的 `os` 只有 `win32`，安装直接失败；实现依赖 `powershell.exe` + `ITaskbarList3` |

「静态检查通过」= 代码里没有 Windows 专属路径/命令/API 假设；**不等于在 Mac 上实机跑过**。第一次在 Mac 上使用时按第 5 节验证一遍。

---

## 3. macOS 上要注意的地方

### 3.1 不要装 `dsh-chime`
`os: ["win32"]` 会让 pnpm 直接报 `ERR_PNPM_UNSUPPORTED_PLATFORM`（npm 是 `EBADPLATFORM`）。它不是配置问题，是包声明不允许。想要 Mac 版铃声/角标，走第 6 节提 PR，不要在本地硬改 `os` 后装作能用——`index.js` 在非 win32 会直接 `return`，装了也什么都不做。

### 3.2 Registry 用官方 npm
本机默认 registry 可能是国内镜像，刚发布的版本会有同步延迟，表现为「找不到包」。装之前或失败后执行：

```bash
npm config set registry https://registry.npmjs.org/
```

DSH 的插件安装器走 pnpm，读的是同一份 `~/.npmrc`。

### 3.3 文件与文件夹权限
macOS 的 TCC 会拦 `~/Documents`、`~/Desktop`、外接盘。第一次让 DSH 打开项目文件夹时如果弹权限框就允许；没弹但读不到，去 **系统设置 → 隐私与安全性 → 文件与文件夹 / 完全磁盘访问权限** 里给 DeepSeek Harness 打勾，然后重启 App。

### 3.4 大小写敏感卷
`dsh-folders` 默认把 macOS 卷当大小写不敏感（APFS 默认如此）。如果你的盘是格式化时选了 **Case-sensitive**，路径比较会误判，设环境变量：

```bash
launchctl setenv DSH_FOLDERS_CASE_SENSITIVE 1
```

然后 **完全退出并重开 DSH**。注意：GUI 启动的 App **不读** `~/.zshrc`，所以 `export` 写进 shell 配置对桌面版无效，必须用 `launchctl setenv`（重启 Mac 后失效，需要重新设）。

### 3.5 顶栏与红绿灯
`dsh-better-topbar` 把入口画在窗口最顶部、侧栏左缘。macOS 的窗口左上角是红黄绿三个按钮，如果图标被压住或点不到：

1. 先截图保存；
2. 让 DSH 按第 6 节的第 2 项提 PR（加 `[data-platform='darwin']` 的左侧安全区）；
3. 临时规避：在插件页把 `dsh-better-topbar` 禁用，重启。

### 3.6 侧栏收拢插件的风险
`dsh-better-sidebar-fold` 会把官方 `ui-workspace` 行 `disabled: true` 并完整接管 `sidebar.workspaces`。它加载失败时**没有官方后备 UI**，表现为左侧栏空白，严重时 Web 起不来。出问题：

1. 插件页移除 `@todrink/dsh-better-sidebar-fold`；
2. 检查 `~/.dsh/profiles/desktop/cordis.patch.yml` 是否残留 `ui-workspace` 的 `disabled: true`，有就删掉；
3. 重启 DSH。

另外它和社区的 `dsh-better-sidebar` 互斥，同一个 profile 只能留一个。

### 3.7 重启才算安装完成
DSH 的插件是启动时组装的。关窗口不算退出，必须 **Cmd+Q** 或菜单里 Quit，再重新打开。

### 3.8 卸载
插件页移除 → 重启。`link:` 方式装的还要清 `~/.dsh/profiles/desktop/node_modules/@todrink/` 下对应条目（junction/symlink）。不要直接删 profile 的 `package.json` 手写依赖。

---

## 4. 装完的自检清单

在 DSH 里逐项确认（或让 DSH 自己跑）：

- [ ] 插件列表里 9 个 `@todrink/*` 都是 enabled，没有红色报错
- [ ] 侧栏「新会话」下方出现「最近会话」，默认 3 条
- [ ] 设置 → 通用 里出现「最近对话」条数步进器
- [ ] 设置里能看到「用量账本」页/卡片，数字不是 0 或 NaN
- [ ] 窗口顶栏出现 首页/插件/项目文件夹/自动化/更多/设置/账户 图标（顶栏导航）
- [ ] 项目文件夹页能打开，能建一个测试文件夹
- [ ] 会话右键菜单里有「删除会话」，且有二次确认
- [ ] 会话标题在第二轮人类消息后会变化（标题跟进）
- [ ] 新会话输入框旁有「短考 / 长考」开关
- [ ] 侧栏工作区默认折叠，只展开最近 3 个，折叠行上有状态点

任何一项不对：先看 DSH 的插件日志/控制台报错，再按第 6 节整理成 issue 或 PR。

---

## 5. 给朋友的 DSH：遇到 Mac 问题怎么提 PR

目标仓库都在 `https://github.com/todrinkcho/dsh-<名字>`。请**一个仓库一个 PR**，不要混在一起。

### 5.1 准备

```bash
gh auth login                      # 登录自己的 GitHub 账号
gh repo fork todrinkcho/dsh-chime --clone
cd dsh-chime
git checkout -b mac/chime
```

### 5.2 改动与自测

- 只改源码/清单/文档，**不要手改 `lib/client.js`**（`dsh-better-sidebar-fold` 的构建产物必须由 `node scripts/build.mjs` 生成）。
- 不要改 `rowId`、`export const name`、`cordis.patch.yml` 的 `name`——配置按这些键存，改了等于换插件。
- 提交前跑：

```bash
node --check index.js          # 有 client.js 的也跑一遍
npm pack --dry-run             # 看会发出去哪些文件
```

`dsh-better-sidebar-fold` 额外跑：

```bash
npm install
node scripts/build.mjs
node scripts/test-hidden-dots.mjs
```

### 5.3 提 PR

```bash
git add -A
git commit -m "mac: <一句话说明>"
git push -u origin mac/chime
gh pr create --repo todrinkcho/dsh-chime --base main --fill
```

PR 描述里请写清：

1. macOS 版本、芯片（Apple Silicon / Intel）、DSH 版本；
2. 现象 + 复现步骤 + 截图/录屏；
3. 改了哪些文件、为什么这样改；
4. 自测结果（命令 + 输出摘要）；
5. 已知未覆盖的情况。

### 5.4 建议优先做的 5 个 Mac 改动

| 优先级 | 仓库 | 改什么 | 验收标准 |
|---|---|---|---|
| P0 | `dsh-chime` | ① `package.json` 的 `os` 加 `darwin`；② `index.js` 按平台分流：macOS 用 `afplay assets/done.wav`/`ask.wav`；③ 角标用 Electron `app.dock.setBadge('●')`（宿主能拿到 `app` 时）或先只做声音；④ 新增 `helper/taskbar-helper.sh` 或纯 Node 的 `osascript` 实现 | Mac 上装得上；一轮结束有声音；无 PowerShell 依赖；Windows 行为不变 |
| P1 | `dsh-better-topbar` | 加 `[data-platform='darwin']` 的左侧安全区（红绿灯宽度 + 间距），或读取 DSH 暴露的 frame inset | 顶栏图标不被红绿灯遮挡、可点击 |
| P2 | `dsh-better-titles` | 把 `installationAnchors()` 的 `execPath` 兜底改成 `process.resourcesPath` 优先的跨平台写法，删掉 Windows 形状的路径猜测 | Mac 上标题生成不报 `cannot resolve` |
| P3 | `dsh-http` | 只改文案：工具说明和 README 里「PowerShell 会乱码」改成「Windows PowerShell / 各平台 shell 都可能踩引号坑」 | 功能不变，Mac 用户不困惑 |
| P3 | 全部仓库 | README 增加 `## macOS` 小节，注明已验证版本与已知限制 | 文档与第 2 节状态表一致 |

> `dsh-folders` 的 darwin 顶部留白已经写了，不需要重复加；如果实测仍偏，再按 topbar 同样方式补。

### 5.5 不要把这些问题当 PR 提
- 「帮我发 npm / 改版本号」——发布权在作者；
- 把 `private` 改掉、把 `os` 硬改成 `darwin` 却没有任何 Mac 实现；
- 为了跑起来直接改 `lib/client.js`（下次构建会被覆盖）；
- 一次性重排目录、改格式化、升级依赖的「顺手重构」。

---

## 6. 给 DSH 的一页任务卡

```text
你在 macOS 上协助我使用 todrink 的 DSH 插件。请按顺序做：
1) 检查 DSH 版本（期望 0.2.2-rc.5）与芯片；报告结果。
2) 安装 9 个包：@todrink/dsh-http、dsh-usage、dsh-session-delete、dsh-better-titles、dsh-recents、dsh-folders、dsh-better-topbar、dsh-shortlong、dsh-better-sidebar-fold。
   不安装 @todrink/dsh-chime（Windows-only，会报平台不支持）。
3) 装完提醒我 Cmd+Q 重启，不要自己重启。
4) 重启后按上面的自检清单逐项验证，输出「项 / 结果 / 证据」表格。
5) 发现 macOS 特有问题时：先复现、抓日志、给出最小补丁方案；等我确认后再 fork + 分支 + 提交 + 提 PR。
   PR 必须单仓库、带截图和自测输出，不要改 rowId，不要手改 lib/client.js。
```

---

## 7. 参考

- DSH：<https://github.com/deepseek-ai/deepseek-harness>
- 本组插件落地页：<https://github.com/todrinkcho/dsh-plugins>
- npm：`https://www.npmjs.com/package/@todrink/dsh-http`（把包名换掉即可）

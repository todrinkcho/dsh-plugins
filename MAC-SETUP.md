# 在 macOS 上安装 todrink 的 DSH 插件

适用对象：用 Mac 的 DSH 用户。  
验证基线：DSH **0.2.2-rc.5**（`@deepseek-ai/dsh@0.2.2-rc.5`），插件版本见下表。  
结论先给：**当前 npm 版本里 9 个可以直接装，`@todrink/dsh-chime` 1.0.3 是 Windows 专用；macOS 版按 5.4 改造后直接提 PR**。另外 5 个第三方配套插件（会话迁移、记忆、凭据扫描、自动归档、市场）见 [`COMPANIONS.md`](COMPANIONS.md)，建议一起装。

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
请帮我安装 todrink 的 DSH 插件和配套第三方插件。规则：
1) 用 plugin_manager 的 install_bundle 逐个安装以下 9 个 npm 包，不要安装 @todrink/dsh-chime（它仅支持 Windows，macOS 上会报平台不支持）：
@todrink/dsh-http @todrink/dsh-usage @todrink/dsh-session-delete @todrink/dsh-better-titles @todrink/dsh-recents @todrink/dsh-folders @todrink/dsh-better-topbar @todrink/dsh-shortlong @todrink/dsh-better-sidebar-fold
2) 再装 5 个配套第三方包：dsh-workspace-mover@2.4.5、dsh-plugin-memory@0.22.0、dsh-leak-guard@0.1.1、dsh-session-autarchive@0.1.9、dshmarket@1.85.2。
   不要装 dsh-better-sidebar（和 sidebar-fold 抢同一个侧栏 slot）；这批第三方只装不改，不要提 PR。
3) 每装一个告诉我结果（application 字段），失败就停下来说明原因，不要跳过。
4) 全部装完后提示我完全退出 DSH 再重开；不要自己重启 DSH。
5) 重开后逐项验证：插件列表 9 行是否都在、侧栏是否出现「最近会话」、顶栏入口是否搬到了窗口顶部、设置里是否出现「用量账本」、项目文件夹入口是否可打开；再按 COMPANIONS.md 的自检项验证第三方插件。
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

### 方式 D：配套第三方插件（推荐一起装）

```bash
dsh plugin --profile desktop add \
  dsh-workspace-mover@2.4.5 \
  dsh-plugin-memory@0.22.0 \
  dsh-leak-guard@0.1.1 \
  dsh-session-autarchive@0.1.9 \
  dshmarket@1.85.2
```

- `dsh-workspace-mover`：会话跨工作区迁移，`dsh-folders` 搬会话依赖它；
- `dsh-plugin-memory`：长期记忆；
- `dsh-leak-guard`：发布前本地凭据扫描；
- `dsh-session-autarchive`：闲置会话自动归档；
- `dshmarket`：界面里的插件市场。

**不要装 `dsh-better-sidebar`**（和 `@todrink/dsh-better-sidebar-fold` 抢同一个侧栏 slot）。`dsh-univer-office`、`@xmanrui/dsh-im` 按需装，注意事项见 [`COMPANIONS.md`](COMPANIONS.md)。

> 这一组是第三方插件：只装、不改、不提 PR；有 bug 去各自仓库开 issue。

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
| `@todrink/dsh-chime` | 1.0.3 | ❌ 当前版本不可用 | `package.json` 的 `os` 只有 `win32`，安装直接失败；macOS 自适应改造见 5.4，改完直接提 PR |

「静态检查通过」= 代码里没有 Windows 专属路径/命令/API 假设；**不等于在 Mac 上实机跑过**。第一次在 Mac 上使用时按第 5 节验证一遍。

---

## 3. macOS 上要注意的地方

### 3.1 先不要装 `dsh-chime` 1.0.3
`os: ["win32"]` 会让 pnpm 直接报 `ERR_PNPM_UNSUPPORTED_PLATFORM`（npm 是 `EBADPLATFORM`）。它不是配置问题，是包声明不允许。**不要把本地 `os` 硬改后就当它能用**——1.0.3 的 `index.js` 在非 win32 会直接 `return`，装了也什么都不做。

macOS 版由 5.4 的改造 PR 提供；改完先在本地按 bundle 装起来验证，再装正式版。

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
- [ ] 文件夹页能把一个会话「移动到其他工作区」（`dsh-workspace-mover` 生效）
- [ ] 设置里有记忆相关配置，新会话能读到上一次的记忆（`dsh-plugin-memory`）
- [ ] agent 能调用 `leak_guard` 扫一个测试文件（`dsh-leak-guard`）
- [ ] 设置里能改自动归档天数（`dsh-session-autarchive`）
- [ ] 侧栏能打开插件市场（`dshmarket`）
- [ ] 没有同时出现两个侧栏实现（`dsh-better-sidebar` 与 `dsh-better-sidebar-fold` 只能留一个）

任何一项不对：先看 DSH 的插件日志/控制台报错。自研插件的故障按第 6 节整理成 PR；**第三方配套插件的故障去各自仓库开 issue，不要向 todrink 提 PR**。

---

## 5. 给朋友的 DSH：直接修、直接提 PR

> 本节只适用于 todrink 的 10 个仓库。`dsh-workspace-mover`、`dsh-plugin-memory`、`dsh-leak-guard`、`dsh-session-autarchive`、`dshmarket` 等第三方配套件**只装不改**，不要提 PR；有问题去 [`COMPANIONS.md`](COMPANIONS.md) 里对应的仓库开 issue。

目标仓库都在 `https://github.com/todrinkcho/dsh-<名字>`。**不用等作者确认，也不用先来对话**：fork → 改 → 自测 → 提 PR，最后把链接汇总给作者 review。一个仓库一个 PR。

### 5.1 准备与分支

```bash
gh auth login
gh repo fork todrinkcho/dsh-chime --clone
cd dsh-chime
git checkout -b mac/chime
```

每个仓库单独 fork、单独分支；不要在同一个分支里混多个仓库的改动。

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

直接提普通 PR（不用 draft，也不用先问作者）。

PR 描述里请写清：

1. macOS 版本、芯片（Apple Silicon / Intel）、DSH 版本；
2. 现象 + 复现步骤 + 截图/录屏；
3. 改了哪些文件、为什么这样改；
4. 自测结果（命令 + 输出摘要）；
5. 已知未覆盖的情况。

### 5.4 必须做的 Mac 改造（按优先级）

| 优先级 | 仓库 | 改什么 | 验收标准 |
|---|---|---|---|
| P0 | `dsh-chime` | macOS 自适应改造，见下方专节 | Mac 上装得上、一轮结束有声音、Windows 行为不变 |
| P1 | `dsh-better-topbar` | 加 `[data-platform='darwin']` 的左侧安全区（红绿灯宽度 + 间距），或读取 DSH 暴露的 frame inset | 顶栏图标不被红绿灯遮挡、可点击 |
| P2 | `dsh-better-titles` | 把 `installationAnchors()` 的 `execPath` 兜底改成 `process.resourcesPath` 优先的跨平台写法，删掉 Windows 形状的路径猜测 | Mac 上标题生成不报 `cannot resolve` |
| P3 | `dsh-http` | 只改文案：工具说明和 README 里「PowerShell 会乱码」改成「Windows PowerShell / 各平台 shell 都可能踩引号坑」 | 功能不变，Mac 用户不困惑 |
| P3 | 全部仓库 | README 增加 `## macOS` 小节，注明已验证版本与已知限制 | 文档与第 2 节状态表一致 |

#### `dsh-chime` 的 macOS 自适应改造（P0，直接做）

参照仓库现有结构改，不要另起一套：

1. **`package.json`**：`os` 改成 `["win32", "darwin"]`；`files` 加上新增的 helper 脚本；版本按作者会在合并后统一发，PR 里不要改版本号。
2. **`index.js`**：保留现有 Windows 分支不动，在 `apply()` 里按 `process.platform` 分流：
   - `win32`：走原来的 `powershell.exe` + `taskbar-helper.ps1`；
   - `darwin`：只用 Node + `afplay`（`spawn('afplay', [wavPath], { stdio: 'ignore' })`）播 `assets/done.wav` / `assets/ask.wav`，不 import 任何 PowerShell 相关代码；
   - 其它平台：保持现在的 no-op。
3. **helper 结构对齐**：Windows 用 `helper/taskbar-helper.ps1`，mac 可以加 `helper/chime-macos.sh`（或纯 Node 的 `helper/macos.js`），职责同样只有「读命令文件 → 播声音 / 维护状态」，随宿主退出而退出，不要留孤儿进程。
4. **Dock 角标**：能做就做（Electron 的 `app.dock.setBadge('●')`，前提是能从宿主拿到 `app`）；**拿不到就只做声音**，并在 README 明确写「macOS 只有声音、无角标」，不要用 `osascript` 假装能改 Dock 角标。
5. **文档**：`README.md` / `README.zh-CN.md` 的平台说明从「Windows only」改成「Windows = 声音 + 任务栏角标；macOS = 声音」；配置项、`locale` 文案保持双语一致。
6. **自测**：改完先把仓库目录当 bundle 装到当前 profile（`plugin_manager install_bundle <绝对路径>`），跑一轮对话听到声音；确认 `process.platform` 分支没有碰 `powershell.exe`；测完 `remove_bundle` 清掉，不要覆盖 npm 上的 1.0.3。
7. **PR 标题**：`mac: chime sound support on macOS`，描述里按 5.3 的要求附环境、截图/录屏、自测输出。

> `dsh-folders` 的 darwin 顶部留白已经写了，不需要重复加；如果实测仍偏，再按 topbar 同样方式补。

### 5.5 不要把这些问题当 PR 提
- 「帮我发 npm / 改版本号」——发布权在作者；
- 把 `private` 改掉、把 `os` 硬改成 `darwin` 却没有任何 Mac 实现；
- 为了跑起来直接改 `lib/client.js`（下次构建会被覆盖）；
- 一次性重排目录、改格式化、升级依赖的「顺手重构」。

---

## 6. 给 DSH 的一页任务卡

```text
你在 macOS 上帮我把 todrink 的 DSH 插件装好，并把 macOS 不兼容的地方直接修成 PR。
不需要每一步都问我；只有涉及删除数据、改我 GitHub 账号设置时才停。

1) 先读：
   https://github.com/todrinkcho/dsh-plugins/blob/main/MAC-SETUP.md
   https://github.com/todrinkcho/dsh-plugins/blob/main/COMPANIONS.md
2) 报我的 DSH 版本与芯片；不在 0.2.2-rc.5 就注明“未验证”。
3) 用 plugin_manager 的 install_bundle 逐个装这 9 个包，每装一个报 application 结果：
   @todrink/dsh-http @todrink/dsh-usage @todrink/dsh-session-delete
   @todrink/dsh-better-titles @todrink/dsh-recents @todrink/dsh-folders
   @todrink/dsh-better-topbar @todrink/dsh-shortlong
   @todrink/dsh-better-sidebar-fold
   先不要装 @todrink/dsh-chime 1.0.3（os 只声明 win32，装不上）。
4) 再装 5 个配套第三方包：
   dsh-workspace-mover@2.4.5 dsh-plugin-memory@0.22.0 dsh-leak-guard@0.1.1
   dsh-session-autarchive@0.1.9 dshmarket@1.85.2
   不要装 dsh-better-sidebar（和 sidebar-fold 抢侧栏 slot）。
   这批第三方只装不改，不要提 PR；有问题去各自仓库开 issue。
5) 装完提醒我 Cmd+Q 完全退出再打开；不要自己重启 DSH。
6) 重启后按指南第 4 节自检，输出「项 / 结果 / 证据」表格。
7) 发现 macOS 问题：不用问我，直接复现 → fork 对应仓库 → mac/<问题> 分支 → 修 →
   自测 → gh pr create 提到 todrinkcho/<仓库>。
   只对 todrink 的 10 个仓库提 PR；单仓库单 PR；不改 rowId；不手改 lib/client.js；
   PR 附 macOS 版本、芯片、DSH 版本、复现步骤、截图、自测输出。
8) dsh-chime 按指南 5.4 做 macOS 自适应改造：os 加 darwin，index.js 保留 Windows 分支、
   macOS 走 afplay 播 assets 里的声音，helper 结构对齐，README 双语更新。
   改完先在本地当 bundle 装起来听声音，验证后再提 PR，最后 remove_bundle 清掉。
9) 最后给我：已装包清单、每个 PR 的链接 + 一句话说明、没做成的项和原因。
```

---

## 7. 参考

- DSH：<https://github.com/deepseek-ai/deepseek-harness>
- 本组插件落地页：<https://github.com/todrinkcho/dsh-plugins>
- npm：`https://www.npmjs.com/package/@todrink/dsh-http`（把包名换掉即可）

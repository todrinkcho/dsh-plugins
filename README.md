# todrink 的 DSH 插件

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）用的一组自研插件，全部是标准 bundle，装完重启 DSH 生效。

作者：[todrink](https://github.com/todrinkcho) · 全部 MIT · 适用 DSH `>= 0.2.2-rc.5`（`dsh-better-sidebar-fold` 为 `>= 0.2.2-rc.5 < 0.3.0`）
版本状态更新于 2026-12-02。

> **macOS 用户**：直接看 [`MAC-SETUP.md`](MAC-SETUP.md)（安装步骤、9 个可装 / `dsh-chime` 仅 Windows、以及让 Mac 上的 DSH 提 PR 的方法）。
> **配套第三方插件**：会话跨工作区迁移、长期记忆、凭据扫描、自动归档、插件市场等，见 [`COMPANIONS.md`](COMPANIONS.md)。这些不是本仓库作者所写，**只装不提 PR**。

## 安装

**图形界面**：侧栏 **插件** → **添加插件** → 包名填 `@todrink/dsh-http`（要指定版本就 `@todrink/dsh-http@0.1.5`）→ 安装。

**让 agent 装**：让 agent 调 `plugin_manager`，`install_bundle` + 包名。

**命令行**：

```bash
dsh plugin --profile <profile> add @todrink/dsh-http
```

**一次装全套**（9 个，不含仅 Windows 的 `dsh-chime`）：

```bash
dsh plugin --profile <profile> add \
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

**从 git 装**：`git clone` 对应仓库，再按上面任一方式把目录当 bundle 装上。

> 装完要 **完全退出 DSH 再打开** 才会加载。卸载时除了移除 bundle，`link:` 装法还要手工清 `node_modules` 里的 junction。
> 国内网络若提示找不到包，是镜像同步延迟，把 Registry 切成官方 npm 重试。

## 配套第三方插件

10 个自研插件之外，还有一组从插件市场装的配套件，建议一起装：

| 包 | 作用 |
|---|---|
| `dsh-workspace-mover` | 会话跨工作区真迁移；`dsh-folders` 搬会话依赖它 |
| `dsh-plugin-memory` | 跨会话长期记忆 |
| `dsh-leak-guard` | 发布前本地凭据扫描 |
| `dsh-session-autarchive` | 闲置会话自动归档 |
| `dshmarket` | 界面里的插件市场 |

版本、Mac 状态、安装命令和「按需装 / 不要装」的清单见 [`COMPANIONS.md`](COMPANIONS.md)。这些不是本仓库作者所写，**只装不提 PR**；出问题去各自仓库开 issue。


## 插件一览

| 包 | 版本 | 中文名 | 干什么 | 类型 | 平台 |
|---|---|---|---|---|---|
| [`@todrink/dsh-http`](https://github.com/todrinkcho/dsh-http) | 0.1.5 | 直连请求 | 给 agent 一个 `http_request` 工具：任意方法/头/体/超时/重定向，大响应存盘。绕开 shell 传中文和 JSON 的编码/引号坑 | 新增 | 全平台 |
| [`@todrink/dsh-usage`](https://github.com/todrinkcho/dsh-usage) | 1.3.6 | 用量账本 | 真实 token 用量、本月各模型占比、成本估算、预算与 CPU 监控 | 新增 | 全平台 |
| [`@todrink/dsh-session-delete`](https://github.com/todrinkcho/dsh-session-delete) | 1.0.3 | 会话删除 | 会话菜单里加「删除」，永久删掉一段会话及其本地历史（官方只有归档） | 新增 | 全平台 |
| [`@todrink/dsh-better-titles`](https://github.com/todrinkcho/dsh-better-titles) | 1.0.1 | 标题跟进 | 会话标题跟着最新的人类消息刷新，而不是永远停在第一句 | 优化 | 全平台 |
| [`@todrink/dsh-recents`](https://github.com/todrinkcho/dsh-recents) | 0.2.1 | 最近会话 | 新建会话按钮和工作区列表之间，镜像出最近动过的会话（默认 3 条，可调） | 新增 | 全平台 |
| [`@todrink/dsh-folders`](https://github.com/todrinkcho/dsh-folders) | 0.3.4 | 文件夹桌面 | 把项目文件夹铺成桌面网格：建嵌套目录、登记工作区、开会话、在文件夹间搬会话，并提醒目标文件夹没开记忆注入 | 新增 | 全平台 |
| [`@todrink/dsh-better-topbar`](https://github.com/todrinkcho/dsh-better-topbar) | 0.1.2 | 顶栏导航 | 把侧栏顶部那排入口（首页/插件/项目文件夹/自动化/更多/设置/账户）挪到窗口顶栏，侧栏只留工作区 | 优化 | 全平台 |
| [`@todrink/dsh-shortlong`](https://github.com/todrinkcho/dsh-shortlong) | 1.1.1 | 短考 / 长考 | 会话级的工作模式开关：短考=人在旁边，该问就问、先给结论；长考=人已离开，自主推进、不弹选择题、回来一次性汇报 | 新增 | 全平台 |
| [`@todrink/dsh-better-sidebar-fold`](https://github.com/todrinkcho/dsh-better-sidebar-fold) | 0.6.1 | 侧栏收拢 | 把官方工作区列表换成折叠版：默认只展开最近 3 个工作区、每个 3 条会话，置顶会话/工作区，折叠掉的状态点上浮 | 优化 | 全平台 |
| [`@todrink/dsh-chime`](https://github.com/todrinkcho/dsh-chime) | 1.0.3 | 跑完叫我 | 一轮结束时响一声，任务栏按钮亮个小圆点（绿=跑完，琥珀=等你答）；看了才消失 | 新增 | **仅 Windows 桌面端** |

### 类型说明

- **新增**：官方没有这个能力，纯增量，不改官方组件。
- **优化**：改 DSH 既有的组件/行为，视觉与交互会被接管，升级大版本后可能需要跟进。
- `dsh-better-sidebar-fold` 与社区的 `dsh-better-sidebar` 都接管侧栏，**同一个 profile 只启用一个**。

## 已知限制

- `dsh-better-topbar`、`dsh-better-titles`、`dsh-folders`、`dsh-better-sidebar-fold` 会接管或调整官方 UI 的既定位置/组件；DSH 官方改版后可能需要小修。
- `dsh-chime` 依赖 Windows 任务栏 overlay API（`ITaskbarList3::SetOverlayIcon`），`package.json` 的 `os` 只声明 `win32`，**macOS 装不上**（安装器会报平台不支持）。macOS 自适应版按 [`MAC-SETUP.md`](MAC-SETUP.md) 5.4 的流程改造并提 PR。
- 所有插件的 `client.inject` 都依赖 DSH 内部服务名，跨大版本升级可能失效；升级后如果插件不显示，先看是不是这个原因。
- `dsh-folders` 的路径比较默认按「大小写不敏感」处理（Windows / macOS 默认卷）；若你的 Mac 卷区分大小写，设 `DSH_FOLDERS_CASE_SENSITIVE=1`。

## 反馈

开 issue 到对应仓库即可；改代码后想提 PR，参考 [`MAC-SETUP.md`](MAC-SETUP.md) 最后一节。许可证一律 MIT。

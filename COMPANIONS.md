# 配套插件（第三方，不用提 PR）

这些不是 todrink 写的，是从插件市场装的第三方 bundle。**只装、不改、不提 PR**；出问题去各自仓库开 issue。

版本基线：DSH **0.2.2-rc.5**，版本号为 2026-12-02 的 npm latest。第三方更新比自研快，装之前先看 `engines.dsh`。

---

## 推荐一起装（5 个）

| 包 | 版本 | 干什么 | macOS | 备注 |
|---|---|---|---|---|
| [`dsh-workspace-mover`](https://github.com/PianoPrince/dsh-workspace-mover) | 2.4.5 | 会话跨工作区**真迁移**：搬原始档案、失联会话恢复、移动历史、一键撤回、agent 工具 | ✅ 代码有 darwin 分支（用 `open` 开目录），CI 跑 macOS | `dsh-folders` 的「在文件夹间搬会话」依赖它，建议必装 |
| [`dsh-plugin-memory`](https://github.com/LittleBlackTong/dsh-plugin-memory) | 0.22.0 | 跨会话长期记忆：markdown 记忆库、启动注入、digest | ✅ README 明确 macOS / Windows / Linux | 默认存储与工作区隔离策略以它自己的配置为准 |
| [`dsh-leak-guard`](https://github.com/7gzgn/dsh-leak-guard) | 0.1.1 | 发布前本地凭据审计：API key、token、私钥、连接串 | ✅ 纯本地扫描，无平台专属代码 | 给 agent 一个 `leak_guard` 工具，不上传内容 |
| [`dsh-session-autarchive`](https://github.com/taoziliyouchong/dsh-session-autarchive) | 0.1.9 | 长期没动的会话自动归档（默认 5 天），可标记不归档 | ✅ 无平台专属代码 | 设置里可调天数 |
| [`dshmarket`](https://github.com/dsh-market/dsh-market) | 1.85.2 | DSH 里的可视化插件市场：浏览、搜索、一键安装 | ✅ README 覆盖 macOS | 装了之后在界面里逛市场更方便 |

一次装：

```bash
dsh plugin --profile desktop add \
  dsh-workspace-mover@2.4.5 \
  dsh-plugin-memory@0.22.0 \
  dsh-leak-guard@0.1.1 \
  dsh-session-autarchive@0.1.9 \
  dshmarket@1.85.2
```

> 用 `npx @deepseek-ai/dsh web` 的把 `--profile desktop` 换成 `--profile web`。

---

## 按需装（2 个，先别默认装）

| 包 | 版本 | 什么时候装 | 代价 / 注意 |
|---|---|---|---|
| [`dsh-univer-office`](https://github.com/dream-num/dsh-univer-office) | 0.6.2 | 需要 Office 文档预览/编辑（xlsx / docx / pptx） | 重；需要本机 Chrome / Chromium / Edge 做渲染；自带 gateway 端口；Mac 未实机验证 |
| [`@xmanrui/dsh-im`](https://github.com/xmanrui/dsh-im) | 5.10.0 | 想把微信/飞书/企微/钉钉/QQ/Telegram/Slack/iMessage 接进 DSH | 每个渠道都要单独配账号或 Token；iMessage 只在 macOS、要授权 Messages.app；不配等于没装 |

---

## 不要装

| 包 | 原因 |
|---|---|
| `dsh-better-sidebar`（0.33.0） | 和 `@todrink/dsh-better-sidebar-fold` 都接管 `sidebar.workspaces`，**同一个 profile 只能留一个**；本指南默认用 sidebar-fold |
| `@todrink/dsh-ops` | 本地开发包，没有发 npm，朋友那边拉不到；不要写进安装清单 |

---

## 和 10 个自研插件的关系

- `dsh-folders` 搬会话 → 需要 `dsh-workspace-mover`；
- `dsh-folders` 会提醒「目标文件夹没开记忆注入」→ 装了 `dsh-plugin-memory` 才有意义；
- 发布/外发前扫描 → `dsh-leak-guard`；
- 侧栏折叠 → 用 `@todrink/dsh-better-sidebar-fold`，不要同时装 `dsh-better-sidebar`；
- 市场里浏览更多插件 → `dshmarket`。

## 安装后自检

- [ ] 会话右键/文件夹页出现「移动到其他工作区」，移动后原工作区不再重复；
- [ ] 设置里出现记忆相关配置，新会话能读到记忆；
- [ ] agent 能调用 `leak_guard`（让它扫一个测试文件）；
- [ ] 设置里能改自动归档天数；
- [ ] 侧栏能打开市场页；
- [ ] 没有同时出现两个侧栏实现（better-sidebar 与 sidebar-fold 二选一）。

## 提 PR / 报 issue 的边界

- 这 5+2 个包**不要向 todrink 提 PR**，也不要把它们的改动混进 todrink 的仓库；
- 有 bug 去对应 GitHub 仓库开 issue（表格里有链接）；
- 如果发现它们和 todrink 插件冲突，把现象、版本、日志整理好告诉 todrink 即可，由 todrink 判断是否需要在自己插件侧适配。

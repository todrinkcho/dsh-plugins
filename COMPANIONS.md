# 配套插件（第三方，只装不提 PR）

这些不是 todrink 写的，是从插件市场装的第三方 bundle。**只装、不改、不提 PR**；出问题去各自仓库开 issue。

版本基线：DSH **0.2.2-rc.5**，版本号为 2026-12-02 的 npm latest。

---

## 装这 3 个

| 包 | 版本 | 干什么 | 和自研插件的关系 |
|---|---|---|---|
| [`dsh-workspace-mover`](https://github.com/PianoPrince/dsh-workspace-mover) | 2.4.5 | 会话跨工作区**真迁移**：搬原始档案、失联会话恢复、移动历史、一键撤回、agent 工具 | `dsh-folders` 的「在文件夹间搬会话」依赖它；不装就只能看文件夹，搬不动 |
| [`dsh-plugin-memory`](https://github.com/LittleBlackTong/dsh-plugin-memory) | 0.22.0 | 跨会话长期记忆：markdown 记忆库、启动注入、digest | `dsh-folders` 会提醒「目标文件夹没开记忆注入」，装它才有意义 |
| [`dsh-session-autarchive`](https://github.com/taoziliyouchong/dsh-session-autarchive) | 0.1.9 | 长期没动的会话自动归档（默认 5 天），可标记不归档 | 和 `dsh-recents`、侧栏折叠共存；归档后不再出现在最近会话里 |

```bash
dsh plugin --profile desktop add \
  dsh-workspace-mover@2.4.5 \
  dsh-plugin-memory@0.22.0 \
  dsh-session-autarchive@0.1.9
```

> 用 `npx @deepseek-ai/dsh web` 的把 `--profile desktop` 换成 `--profile web`。
> 三个都是第三方：只装不改，不提 PR。

---

## 按需装（先别默认装）

| 包 | 版本 | 什么时候装 | 代价 |
|---|---|---|---|
| [`dsh-univer-office`](https://github.com/dream-num/dsh-univer-office) | 0.6.2 | 需要 Office 文档预览/编辑（xlsx / docx / pptx） | 重；要本机 Chrome / Chromium / Edge；Mac 未实机验证 |
| [`@xmanrui/dsh-im`](https://github.com/xmanrui/dsh-im) | 5.10.0 | 想把微信/飞书/Telegram/iMessage 接进 DSH | 每个渠道都要配账号或 Token；iMessage 要授权 Messages.app |

---

## 和自研插件的适配点

1. **搬会话前先确认目标文件夹有记忆**：`dsh-folders` 搬会话时如果提示目标文件夹没开记忆注入，先在记忆设置里把该目录加进去，再搬；否则会话搬过去了但没有记忆。
2. **记忆插件的版本差异**：朋友装的是上游 0.22.0，**不含 todrink 本机那份「按工作区切库」补丁**，默认记忆策略可能不同；以它自己的设置面板为准。
3. **自动归档别把正在用的会话收走**：给常用会话点「不归档」；搬过家的会话也确认一下没有被自动归档。
4. **装完重启**：Cmd+Q 完全退出 DSH 再打开，三个插件才会一起进组合。

## 安装后自检

- [ ] 文件夹页能把一条会话移动到另一个文件夹，原位置不重复；
- [ ] 设置里有记忆配置，新会话能读到上一次的记忆；
- [ ] 设置里能改自动归档天数，标了「不归档」的会话不会被收走；
- [ ] 侧栏、最近会话、文件夹视图没有重复菜单或空白区域。

## 报 issue 的边界

- 这 3 个包**不要向 todrink 提 PR**，也不要把它们的改动混进 todrink 的仓库；
- 有 bug 去表格里的 GitHub 仓库开 issue；
- 如果它们和 todrink 插件冲突，把版本、现象、日志整理好告诉 todrink，由 todrink 判断要不要在自己插件侧适配。

# codewiki-cli — 项目管理文档

> Fork 项目，存储在 `projects/code-wiki/codewiki-cli/`。
> 本文件由 Hermes 自动加载。

## 基本信息

| 项目 | 值 |
|------|-----|
| 上游 | aeroxy/codewiki-cli |
| Fork | weikejia123/codewiki-cli |
| 本地 | projects/code-wiki/codewiki-cli/ |
| 主分支（纯净） | main |
| 二开分支 | wkj-dev |

## 三远程配置

```
upstream  https://github.com/aeroxy/codewiki-cli.git
origin    https://github.com/weikejia123/codewiki-cli.git
gitea     https://github.com/weikejia123/codewiki-cli.git
```

## 分支策略

- `main`：严格跟踪 `upstream/main`，禁止直接提交
- `wkj-dev`：主开发分支，所有本地修改和文档提交在此
- Fork policy：**Add-only**

## 目录结构

```
codewiki-cli/
├── AGENTS.md           ← 本文件（Hermes 自动注入）
├── README-WAKE.md      ← 项目入口文档
├── my-docs/            ← 内部文档
│   ├── 10-项目分析/
│   └── 20-二开/
├── src/                ← 源码
└── README.md
```

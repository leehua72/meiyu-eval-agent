# 美育作品评价助手 · 协作仓库

面向小学美术课堂的美育评价智能体：**不打分、不排名，只给「可观察的事实 + 维度等级 + 可执行的改进建议」**。

当前版本：`v1.0.0`（2026-12-27）

- 仓库地址：https://github.com/leehua72/meiyu-eval-agent
- 在线问答页（GitHub Pages）：https://leehua72.github.io/meiyu-eval-agent/
- 协作开关：`main` 已开启分支保护（合并必须走 PR）；`CODEOWNERS` 审核人已填 `@leehua72`

---

## 这个仓库里有什么

| 路径 | 是什么 | 谁来改 | 改完怎么生效 |
|---|---|---|---|
| `prompt/system-prompt.md` | 系统提示词正文（粘进豆包 / 扣子的人设字段） | 美术教师、教研组 | 合并后由维护者复制到平台更新 |
| `config/agent-config.json` | 结构化配置：9 个指标、四级锚点、红线、词库、精评/快评输出格式 | 维护者、教研组 | 支持 JSON 导入的平台直接导入 |
| `site/index.html` | 离线问答版页面（单文件，不依赖外部数据） | 维护者、有网页经验的老师 | 合并到 `main` 后自动部署到 GitHub Pages |
| `docs/` | 给老师的协作手册、版本记录 | 任何人 | 直接看 |
| `.github/` | 协作规则：PR 模板、Issue 模板、自动校验与自动发布 | 维护者 | 自动生效 |

---

## 协作模式：四种，按场景选

| 场景 | 用什么 | 要不要装软件 | 适合谁 |
|---|---|---|---|
| 改一段措辞、补一个维度锚点 | GitHub 网页编辑器；或按 `.` 进入 github.dev（网页版 VS Code） | 不用，浏览器即可 | 所有老师 |
| 教研会现场几个人**同屏实时**改同一份文件 | GitHub Codespaces + VS Code Live Share | 不用，浏览器即可（需登录 GitHub） | 教研组 2–5 人 |
| 非技术老师一起起草、边聊边改 | 自部署 HedgeDoc（Markdown 实时协作），定稿再贴回 `prompt/` | 由管理员部署 | 不喜欢代码界面的老师 |
| 学校没有稳定 GitHub 环境 | 自部署 Gitea（GitHub 同类，带网页编辑与 PR 审核） | 校内服务器一台 | 信息中心 / 管理员 |

> GitHub 本身不是「同屏实时编辑器」。要实时同屏，用 **Codespaces + Live Share**，或先在 HedgeDoc 起草再提交。

---

## 三条硬约定

1. **不直接改 `main`**：所有改动走分支 + Pull Request，至少 1 人审核后合并。
2. **一次 PR 只改一件事**：只改一个维度、或只修一处表述，方便逐条讨论和回滚。
3. **改提示词要带对照**：附「改动前一句 / 改动后一句」示例，审核人只看示例就能判断。

完整规范见 [CONTRIBUTING.md](CONTRIBUTING.md)；给老师的一页纸见 [docs/collab-guide.md](docs/collab-guide.md)。

---

## 角色与分工

| 角色 | 建议人数 | 权限 | 职责 |
|---|---|---|---|
| 维护者 Maintainer | 1 | `main` 合并权限、Pages 设置 | 把关标准、合并 PR、发布版本、更新平台 |
| 教研编辑 Editor | 2–5 | 建分支、开 PR | 改锚点、补维度、改措辞 |
| 初审 Reviewer | 1 | 审查 PR | 检查是否违反红线（打分、排名、写实偏差） |
| 观摩 Viewer | 不限 | 只读、可开 Issue | 提意见、看课例 |

---

## 现在怎么用（协作模式已启用）

1. 老师要提意见 → 打开仓库 **Issues → New issue**，选模板（文案修改 / 问题反馈 / 新维度或新课型）。
2. 老师要改一句话 → 打开对应文件 → 点铅笔（或按 `.` 进 github.dev）→ 提交时选 **Create a new branch for this commit and start a pull request** → 等维护者合并。
3. **main 已开启分支保护**，只能通过 PR 合并，任何人都不能直接改正式版；当前未强制审批人数，维护者可自行合并，加第二位编辑后可在 Settings → Branches 打开「Require approvals」。
4. **CODEOWNERS 审核人已填 `@leehua72`**，改动 `prompt/`、`config/`、`site/`、`docs/`、`.github/` 的 PR 会自动请求该人审核。
5. 每次合并到 `main`，`site/index.html` 自动重新发布到 GitHub Pages；改动 `config/` 或 `prompt/` 自动跑校验（JSON 能否解析、提示词两处是否同步、维度是否 9 项）。

### 如果要重建一份（备份 / 迁移用）

1. GitHub **New repository** → 仓库名 `meiyu-eval-agent` → Public（免费账号的 Pages 要求公开）。
2. **Add file → Upload files** → 把本文件夹全部内容拖进去 → Commit。
3. **Settings → Pages → Source 选 GitHub Actions** → 手动运行一次 `pages.yml`（Run workflow）→ 得到 `https://<用户名>.github.io/<仓库名>/`。
4. **Settings → Branches → Add classic branch protection rule** → 分支名 `main` → 勾选「Require a pull request before merging」→ Create。
5. 把 `CODEOWNERS` 里的用户名换成新维护者。

---

## 目录结构

```
美育评价智能体-协作仓库/
├── README.md                     ← 项目说明（本文件）
├── CONTRIBUTING.md               ← 协作规范
├── CODEOWNERS                    ← 审核人（需替换成你们 GitHub 用户名）
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── 1-文案修改.md
│   │   ├── 2-问题反馈.md
│   │   └── 3-新维度或新课型.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── pages.yml             ← 自动发布问答页
│       └── validate.yml          ← 自动校验配置 JSON
├── prompt/system-prompt.md
├── config/agent-config.json
├── site/index.html
└── docs/
    ├── collab-guide.md           ← 一页纸协作手册（教师版）
    └── changelog.md
```

---

## 版本记录

见 [docs/changelog.md](docs/changelog.md)。格式：`v主.次.修订`——提示词或配置的**规则性**改动升「次」；只改措辞、错别字、样式升「修订」。
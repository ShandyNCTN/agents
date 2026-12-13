# Open Source AI Agents for GitHub

> 5 autonomous GitHub Actions agents powered by OpenAI GPT-4o-mini to streamline open-source project management: issue triage, PR review, documentation sync, CI failure debugging, and multi-language community translation.

*基于 OpenAI GPT-4o-mini 的 5 个自主 GitHub Actions 智能体，简化开源项目管理：Issue 分诊、PR 审查、文档同步、CI 故障调试以及多语言社区翻译。*

---

## 🤖 5 大智能体 (The 5 Agents)

| 智能体 | 工作流 | 脚本 | 触发条件 | 功能特性 |
|-------|----------|--------|---------|--------------|
| **1. Issue 分诊 (Issue Triage)** | `.github/workflows/issue-triage.yml` | `scripts/issue_triage.py` | `issues: opened` | 自动分类标签（`bug`、`enhancement`、`documentation`、`question`），通过余弦嵌入相似度检测重复 Issue，使用 FAQ 链接回答问题，具有带有自动 `sla:24h` SLA 标签的**智能严重性评分**（`low`、`medium`、`high`、`critical`），以及支持一键验证的**自动化 Bug 复现脚本生成器 (MRE)**。 |
| **2. PR 审查员 (PR Reviewer)** | `.github/workflows/pr-reviewer.yml` | `scripts/pr_reviewer.py` | `pull_request: opened, synchronize` | 针对 Bug、代码风格和性能的统一 Diff 审查；**静态安全引擎**，扫描 Diff 中的硬编码密钥/Token/JWT/数据库连接 URI/SQLi/路径遍历/eval/exec；**自动测试生成器**，为未测试的更改合成完整的可运行 `pytest`/`unittest` 测试套件。 |
| **3. 文档与发布说明 (Docs & Release Notes)** | `.github/workflows/docs-release.yml` | `scripts/docs_release.py` | `push: main`, `release: published` | 从提交中检测文档漂移；从合并的 PR 生成结构化的 Markdown 变更日志，更新 `CHANGELOG.md` 和 GitHub Release 正文；**语义化破坏性变更与迁移指南**，检测删除/重命名的公共 API 以及带有“修改前/修改后”迁移指南的签名变更。 |
| **4. CI 调试器 (CI Debugger)** | `.github/workflows/ci-debug.yml` | `scripts/ci_debug.py` | `workflow_run: completed (failure)` | 从 GitHub Actions 运行压缩包中获取失败的步骤日志，通过 LLM 诊断根本原因；**真正的自动修复 PR**，可自动创建分支（`auto-fix/ci-run-<id>`）、提交针对性的文件修复，并开启包含诊断和修复解释的 Pull Request。 |
| **5. 社区与翻译 (Community & Translation)** | `.github/workflows/community-translate.yml` | `scripts/community_translate.py` | `issues: labeled ('translate')`, `schedule (weekly)`, `pull_request: opened` | 将文档翻译为 5 种语言（`id`、`zh`、`ja`、`es`、`ar`）；**贡献者 Lint 与新手引导导师**，根据常规提交规范检查 PR 提交信息，验证分支同步，并用贡献者的母语提供富有同理心的个性化指导。 |

---

## 🌟 高级超能力 (Advanced Superpowers)

### 1. 自动化 Bug 复现脚本生成器 (Issue Triage)
当提交 Bug 报告时，分诊智能体会分析堆栈跟踪和代码片段，合成一个独立的、可运行的复现脚本（`python`、`javascript` 或 `sh`）并直接发布到 Issue 中：
```bash
# 🤖 自动化 Bug 复现脚本
# 使用一条命令运行：
python repro.py
```
严重 Bug 会自动打上 `severity:critical` 和 `sla:24h` 标签，以加快事件响应速度。

### 2. 自动测试生成器与安全规则引擎 (PR Reviewer)
- **静态安全引擎**：对新增的 Diff 内容进行预先扫描，以匹配 API 密钥、OpenAI/GitHub/AWS Token、JWT 密钥、数据库连接字符串、SQL 注入字符串、目录遍历以及动态 `eval`/`exec` 的模式。
- **自动测试生成器**：如果代码更改缺少单元测试，审查员将生成一个完整的、可复制粘贴的 `pytest` 或 `unittest` 测试套件，涵盖新逻辑和边缘情况。

### 3. 语义化破坏性变更与迁移指南 (Docs & Release)
自动识别合并的 Pull Request 中的破坏性变更（重命名/删除的 API、更改的函数签名、修改的环境变量），并在 `CHANGELOG.md` 中生成专用的 `### ⚠️ Breaking Changes & Migration Guide`（破坏性变更与迁移指南），提供分步骤的修改前/修改后迁移示例。

### 4. 真正的自动修复 PR (CI Debugger)
当 CI 工作流失败时，CI 调试器会诊断失败原因——对于有针对性的、可修复的错误（依赖项版本锁定、拼写错误、语法问题、导入破坏），它会创建一个专用分支（`auto-fix/ci-run-<run_id>`），使用 GitHub API 提交修复，并开启一个等待审查的 Pull Request。

### 5. 贡献者 Lint 与新手引导导师 (Community & Translation)
- **Conventional Commits Lint**：根据常规提交规范（`feat:`、`fix:`、`docs:`、`chore:` 等）检查 PR 中的所有提交主题。
- **分支同步检查**：将 PR 分支与目标分支进行比较，如果落后则发出警告。
- **本地化指导**：从个人资料位置/简介或 PR 内容中检测贡献者的首选语言，并提供温馨、本地化的指导和新手引导。

---

## 📁 仓库结构 (Repository Structure)

```
opensource-agents/
├── .github/
│   ├── prompts/
│   │   ├── ci_debug.txt             # 系统提示词：CI 日志诊断
│   │   ├── community_translate.txt  # 系统提示词：文档翻译规则
│   │   ├── docs_release.txt         # 系统提示词：变更日志与文档分析
│   │   ├── issue_triage.txt         # 系统提示词：Issue 分类
│   │   └── pr_reviewer.txt          # 系统提示词：代码审查标准
│   └── workflows/
│       ├── ci-debug.yml             # 智能体 4 工作流
│       ├── community-translate.yml  # 智能体 5 工作流
│       ├── docs-release.yml         # 智能体 3 工作流
│       ├── issue-triage.yml         # 智能体 1 工作流
│       └── pr-reviewer.yml          # 智能体 2 工作流
├── docs/
│   └── translations/                # 由智能体 5 自动生成
│       ├── ar/
│       ├── es/
│       ├── id/
│       ├── ja/
│       └── zh/
├── scripts/
│   ├── ci_debug.py                  # 智能体 4 实现
│   ├── community_translate.py       # 智能体 5 实现
│   ├── docs_release.py              # 智能体 3 实现
│   ├── issue_triage.py              # 智能体 1 实现
│   └── pr_reviewer.py               # 智能体 2 实现
├── .env.example                     # 环境变量示例
├── CONTRIBUTING.md                  # 贡献者指南
├── requirements.txt                 # Python 依赖
└── README.md
```

---

## 🚀 设置说明 / Petunjuk Pengaturan

### 1. 存储 GitHub 仓库密钥 (Store GitHub Repo Secret)

1. 在 GitHub 上打开你的仓库。
2. 转到 **Settings** > **Secrets and variables** > **Actions**。
3. 点击 **New repository secret**。
4. 名称 (Name)：`OPENAI_API_KEY`
5. 值 (Value)：以 `sk-...` 开头的 OpenAI API 密钥。
6. 点击 **Add secret**。

> **注意：** `GITHUB_TOKEN` 会在每次运行由 GitHub Actions 自动创建和注入。你不需要手动添加它。

### 2. 启用工作流权限 (Enable Workflow Permissions)

默认情况下，GitHub Actions Token 在新仓库中只具有只读权限。请启用写权限：

1. 转到 **Settings** > **Actions** > **General**。
2. 滚动到 **Workflow permissions**。
3. 选择 **Read and write permissions**。
4. 勾选 **Allow GitHub Actions to create and approve pull requests**。
5. 点击 **Save**。

### 3. 本地测试 (Local Testing)

在推送前在本地测试脚本：

```bash
# 克隆仓库
git clone https://github.com/your-username/opensource-agents.git
cd opensource-agents

# 设置虚拟环境
python -m venv .venv
source .venv/bin/activate  # 在 Windows 上：.venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env
# 使用你的实际 OPENAI_API_KEY 和 GITHUB_TOKEN 编辑 .env 文件
```

在所有脚本上运行语法检查：

```bash
python -m py_compile scripts/*.py
```

---

## ⚙️ 配置与自定义 (Configuration & Customization)

- **模型 (Model)**：所有脚本都使用 `gpt-4o-mini` 以实现快速响应和低成本。如果需要，你可以在 `scripts/*.py` 中将 `model="gpt-4o-mini"` 更改为 `gpt-4o`。
- **提示词 (Prompts)**：编辑 `.github/prompts/` 中的提示词，以适应你项目的代码标准、语调或特定的 Issue 标签。
- **重复阈值 (Duplicate Threshold)**：在 `scripts/issue_triage.py` 中，调整 `DUPLICATE_THRESHOLD = 0.90`（0.0 到 1.0）来控制标记相似 Issue 的激进程度。
- **目标语言 (Target Languages)**：在 `scripts/community_translate.py` 中，修改 `TARGET_LANGUAGES` 以添加或删除语言代码。

---

## 📄 许可证 (License)

MIT 许可证。可免费用于任何开源或商业项目并进行修改。
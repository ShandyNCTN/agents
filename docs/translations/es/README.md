# Open Source AI Agents for GitHub

> 5 autonomous GitHub Actions agents powered by OpenAI GPT-4o-mini to streamline open-source project management: issue triage, PR review, documentation sync, CI failure debugging, and multi-language community translation.

*Sistem otomasi 5 agent GitHub Actions bertenaga OpenAI GPT-4o-mini untuk mempermudah pengelolaan proyek open-source: triage issue, review PR, sinkronisasi dokumentasi & rilis, diagnosis kegagalan CI, dan penerjemahan komunitas multi-bahasa.*

---

## 🤖 Los 5 Agents

| Agent | Workflow | Script | Trigger | Capabilities |
|-------|----------|--------|---------|--------------|
| **1. Issue Triage** | `.github/workflows/issue-triage.yml` | `scripts/issue_triage.py` | `issues: opened` | Categorise labels (`bug`, `enhancement`, `documentation`, `question`), detect duplicate issues via cosine embeddings similarity, answer questions with FAQ links, **smart severity scoring** (`low`, `medium`, `high`, `critical`) with automatic `sla:24h` SLA labels, and **Automated Bug Reproduction Harness (MRE)** synthesizer with 1-command verification. |
| **2. PR Reviewer** | `.github/workflows/pr-reviewer.yml` | `scripts/pr_reviewer.py` | `pull_request: opened, synchronize` | Unified diff review for bugs, style, and performance; **Static Security Engine** scanning diff for hardcoded secrets/tokens/JWTs/DB URIs/SQLi/path traversal/eval/exec; **Auto-Test Generator** synthesizing complete runnable `pytest`/`unittest` test suites for untested changes. |
| **3. Docs & Release Notes** | `.github/workflows/docs-release.yml` | `scripts/docs_release.py` | `push: main`, `release: published` | Detect documentation drift from commits; generate structured markdown changelogs from merged PRs, update `CHANGELOG.md` & GitHub release body; **Semantic Breaking Changes & Migration Guide** detecting deleted/renamed public APIs and signature changes with Before/After migration guides. |
| **4. CI Debugger** | `.github/workflows/ci-debug.yml` | `scripts/ci_debug.py` | `workflow_run: completed (failure)` | Fetch failed step logs from GitHub Actions run zip, diagnose root cause via LLM; **Real Auto-Heal PR** that automatically branches (`auto-fix/ci-run-<id>`), commits targeted file fix, and opens a Pull Request with diagnosis and fix explanation. |
| **5. Community & Translation** | `.github/workflows/community-translate.yml` | `scripts/community_translate.py` | `issues: labeled ('translate')`, `schedule (weekly)`, `pull_request: opened` | Translate docs to 5 languages (`id`, `zh`, `ja`, `es`, `ar`); **Contributor Lint & Onboarding Mentor** checking PR commit messages against Conventional Commits, verifying branch sync, and delivering empathetic personalized mentorship in contributor's native language. |

---

## 🌟 Superpoderes Avanzados

### 1. Automated Bug Reproduction Harness (Issue Triage)
When a bug report is filed, the triage agent analyzes stack traces and code snippets to synthesize a standalone, runnable reproduction script (`python`, `javascript`, or `sh`) and posts it directly to the issue:
```bash
# 🤖 Automated Bug Reproduction Harness
# Run with one command:
python repro.py
```
Critical bugs automatically receive `severity:critical` and `sla:24h` labels for expedited incident response.

### 2. Auto-Test Generator & Security Rule Engine (PR Reviewer)
- **Static Security Engine**: Diff additions are pre-scanned against patterns for API keys, OpenAI/GitHub/AWS tokens, JWT secrets, DB connection strings, SQL injection strings, directory traversal, and dynamic `eval`/`exec`.
- **Auto-Test Generator**: If code changes lack unit tests, the reviewer generates a complete, copy-pasteable `pytest` or `unittest` test suite covering the new logic and edge cases.

### 3. Semantic Breaking Changes & Migration Guide (Docs & Release)
Automatically identifies breaking changes across merged pull requests (renamed/deleted APIs, altered function signatures, modified environment variables) and generates a dedicated `### ⚠️ Breaking Changes & Migration Guide` in `CHANGELOG.md` with step-by-step Before/After migration examples.

### 4. Real Auto-Heal PRs (CI Debugger)
When a CI workflow fails, the CI debugger diagnoses the failure and—for targeted, fixable errors (dependency pins, typos, syntax issues, broken imports)—creates a dedicated branch (`auto-fix/ci-run-<run_id>`), commits the fix using the GitHub API, and opens a Pull Request ready for review.

### 5. Contributor Lint & Onboarding Mentor (Community & Translation)
- **Conventional Commits Lint**: Inspects all commit subjects in the PR against conventional commit standards (`feat:`, `fix:`, `docs:`, `chore:`, etc.).
- **Branch Sync Check**: Compares the PR branch against the target branch and warns if it has fallen behind.
- **Localized Mentorship**: Detects the contributor's primary language from profile location/bio or PR content and delivers warm, localized mentorship and onboarding guidance.

---

## 📁 Estructura del Repositorio

```
opensource-agents/
├── .github/
│   ├── prompts/
│   │   ├── ci_debug.txt             # System prompt: CI log diagnosis
│   │   ├── community_translate.txt  # System prompt: Docs translation rules
│   │   ├── docs_release.txt         # System prompt: Changelog & docs analysis
│   │   ├── issue_triage.txt         # System prompt: Issue classification
│   │   └── pr_reviewer.txt          # System prompt: Code review criteria
│   └── workflows/
│       ├── ci-debug.yml             # Agent 4 workflow
│       ├── community-translate.yml  # Agent 5 workflow
│       ├── docs-release.yml         # Agent 3 workflow
│       ├── issue-triage.yml         # Agent 1 workflow
│       └── pr-reviewer.yml          # Agent 2 workflow
├── docs/
│   └── translations/                # Auto-generated by Agent 5
│       ├── ar/
│       ├── es/
│       ├── id/
│       ├── ja/
│       └── zh/
├── scripts/
│   ├── ci_debug.py                  # Agent 4 implementation
│   ├── community_translate.py       # Agent 5 implementation
│   ├── docs_release.py              # Agent 3 implementation
│   ├── issue_triage.py              # Agent 1 implementation
│   └── pr_reviewer.py               # Agent 2 implementation
├── .env.example                     # Sample environment variables
├── CONTRIBUTING.md                  # Contributor guidelines
├── requirements.txt                 # Python dependencies
└── README.md
```

---

## 🚀 Instrucciones de Configuración / Petunjuk Pengaturan

### 1. Guardar el Secret del Repositorio en GitHub

1. Abre tu repositorio en GitHub.
2. Ve a **Settings** > **Secrets and variables** > **Actions**.
3. Haz clic en **New repository secret**.
4. Name: `OPENAI_API_KEY`
5. Value: Tu clave de API de OpenAI que comienza con `sk-...`
6. Haz clic en **Add secret**.

> **Nota:** `GITHUB_TOKEN` se crea e inyecta automáticamente mediante GitHub Actions en cada ejecución. No necesitas agregarlo manualmente.

### 2. Habilitar Permisos de Workflow

Por defecto, los tokens de GitHub Actions tienen permisos de solo lectura en los nuevos repositorios. Habilita el acceso de escritura:

1. Ve a **Settings** > **Actions** > **General**.
2. Desplázate hasta **Workflow permissions**.
3. Selecciona **Read and write permissions**.
4. Marca la casilla **Allow GitHub Actions to create and approve pull requests**.
5. Haz clic en **Save**.

### 3. Pruebas Locales

Para probar los scripts localmente antes de hacer push:

```bash
# Clone the repository
git clone https://github.com/your-username/opensource-agents.git
cd opensource-agents

# Set up virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your actual OPENAI_API_KEY and GITHUB_TOKEN
```

Ejecuta una verificación de sintaxis en todos los scripts:

```bash
python -m py_compile scripts/*.py
```

---

## ⚙️ Configuración y Personalización

- **Modelo**: Todos los scripts usan `gpt-4o-mini` para tiempos de respuesta rápidos y bajo costo. Puedes cambiar `model="gpt-4o-mini"` por `gpt-4o` en `scripts/*.py` si es necesario.
- **Prompts**: Edita los prompts en `.github/prompts/` para adaptarlos a los estándares de código, tono de voz o etiquetas de issues específicos de tu proyecto.
- **Umbral de Duplicados**: En `scripts/issue_triage.py`, ajusta `DUPLICATE_THRESHOLD = 0.90` (de 0.0 a 1.0) para controlar qué tan agresivamente se marcan los issues similares.
- **Idiomas Destino**: En `scripts/community_translate.py`, modifica `TARGET_LANGUAGES` para agregar o eliminar códigos de idioma.

---

## 📄 Licencia

Licencia MIT. Libre de usar y modificar para cualquier proyecto de código abierto o comercial.
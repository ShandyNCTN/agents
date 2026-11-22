# Open Source AI Agents for GitHub

> 5 autonomous GitHub Actions agents powered by OpenAI GPT-4o-mini to streamline open-source project management: issue triage, PR review, documentation sync, CI failure debugging, and multi-language community translation.

*نظام أتمتة يضم 5 وكلاء من GitHub Actions مدعومين بـ OpenAI GPT-4o-mini لتسهيل إدارة المشاريع مفتوحة المصدر: تصنيف المشكلات (Issues)، مراجعة طلبات السحب (PRs)، مزامنة التوثيق والإصدارات، تشخيص أخطاء CI، والترجمة المجتمعية متعددة اللغات.*

---

## 🤖 The 5 Agents

| Agent | Workflow | Script | Trigger | Capabilities |
|-------|----------|--------|---------|--------------|
| **1. Issue Triage** | `.github/workflows/issue-triage.yml` | `scripts/issue_triage.py` | `issues: opened` | تصنيف الوسوم (`bug`, `enhancement`, `documentation`, `question`)، اكتشاف المشكلات المكررة عبر تشابه تضمينات جيب تمام (cosine embeddings)، الإجابة على الأسئلة مع روابط الأسئلة الشائعة (FAQ)، **تسجيل درجات الخطورة الذكية** (`low`, `medium`, `high`, `critical`) مع وتصنيفات SLA التلقائية `sla:24h`، و**أداة تركيب حزم إعادة إنتاج الأخطاء الآلية (MRE)** مع التحقق بأمر واحد. |
| **2. PR Reviewer** | `.github/workflows/pr-reviewer.yml` | `scripts/pr_reviewer.py` | `pull_request: opened, synchronize` | مراجعة الفروق الموحدة (Unified diff) للأخطاء، الأنماط، والأداء؛ **محرك الأمان الثابت (Static Security Engine)** لفحص الفروق بحثاً عن الأسرار/الرموز المضمنة/JWTs/روابط قواعد البيانات/حقن SQL/اجتياز المسارات/eval/exec؛ **مولد الاختبارات التلقائي (Auto-Test Generator)** لتركيب حزم اختبارات `pytest`/`unittest` كاملة وقابلة للتنفيذ للتغييرات غير المختبرة. |
| **3. Docs & Release Notes** | `.github/workflows/docs-release.yml` | `scripts/docs_release.py` | `push: main`, `release: published` | اكتشاف انحراف التوثيق من الـ commits؛ إنتاج سجلات التغيير (changelogs) منظمة بصيغة markdown من طلبات السحب المدمجة، وتحديث `CHANGELOG.md` ونص إصدار GitHub؛ **التغييرات الجذرية الدلالية ودليل الترحيل (Semantic Breaking Changes & Migration Guide)** لاكتشاف واجهات البرمجة العامة (APIs) المحذوفة/المعاد تسميتها وتغييرات التوقيع مع أدلة ترحيل قبل/بعد (Before/After). |
| **4. CI Debugger** | `.github/workflows/ci-debug.yml` | `scripts/ci_debug.py` | `workflow_run: completed (failure)` | جلب سجلات الخطوات الفاشلة من ملف zip الخاص بتشغيل GitHub Actions، وتشخيص السبب الجذري عبر نموذج اللغات الكبير (LLM)؛ **طلب سحب الإصلاح الذاتي الحقيقي (Real Auto-Heal PR)** الذي يقوم تلقائياً بإنشاء فرع (`auto-fix/ci-run-<id>`)، وارتكاب (commit) إصلاح الملف المستهدف، وفتح طلب سحب (PR) مع التشخيص وشرح الإصلاح. |
| **5. Community & Translation** | `.github/workflows/community-translate.yml` | `scripts/community_translate.py` | `issues: labeled ('translate')`, `schedule (weekly)`, `pull_request: opened` | ترجمة المستندات إلى 5 لغات (`id`, `zh`, `ja`, `es`, `ar`)؛ **مُدقق المساهمين وموجه الإعداد (Contributor Lint & Onboarding Mentor)** لفحص رسائل commit لطلب السحب مقابل معايير الـ Conventional Commits، والتحقق من مزامنة الفرع، وتقديم توجيه إرشادي شخصي يتسم بالتعاطف بلغة المساهم الأصلية. |

---

## 🌟 Advanced Superpowers

### 1. Automated Bug Reproduction Harness (Issue Triage)
عند تقديم تقرير خطأ، يقوم وكيل التصنيف بتحليل تتبعات المكدس (stack traces) ومقتطفات الكود لتركيب نص إعادة إنتاج مستقل وقابل للتنفيذ (`python` أو `javascript` أو `sh`) ونشره مباشرة على المشكلة:
```bash
# 🤖 Automated Bug Reproduction Harness
# Run with one command:
python repro.py
```
تتلقى الأخطاء الحرجة تلقائياً وسوم `severity:critical` و `sla:24h` لتسريع الاستجابة للحوادث.

### 2. Auto-Test Generator & Security Rule Engine (PR Reviewer)
- **Static Security Engine**: يتم فحص إضافات الفروق (diff additions) مسبقاً بحثاً عن أنماط مفاتيح API، ورموز OpenAI/GitHub/AWS، وأسرار JWT، وسلاسل اتصال قواعد البيانات، وسلاسل حقن SQL، واجتياز الدلائل، و `eval`/`exec` الديناميكي.
- **Auto-Test Generator**: إذا كانت تغييرات الكود تفتقر إلى اختبارات الوحدة (unit tests)، يقوم المراجع بإنشاء مجموعة اختبار `pytest` أو `unittest` كاملة وقابلة للنسخ واللصق تغطي المنطق الجديد والحالات الحدية (edge cases).

### 3. Semantic Breaking Changes & Migration Guide (Docs & Release)
يحدد تلقائياً التغييرات الجذرية عبر طلبات السحب المدمجة (واجهات برمجة التطبيقات المعاد تسميتها/المحذوفة، توقيعات الدوال المعدلة، متغيرات البيئة المعدلة) وينشئ قسماً مخصصاً `### ⚠️ Breaking Changes & Migration Guide` في ملف `CHANGELOG.md` مع أمثلة ترحيل خطوة بخطوة من نوع قبل/بعد (Before/After).

### 4. Real Auto-Heal PRs (CI Debugger)
عند فشل سير عمل الـ CI، يقوم مُصحح أخطاء CI بتشخيص الفشل — وللأخطاء المستهدفة القابلة للإصلاح (تثبيت التبعيات، الأخطاء الإملائية، مشكلات بناء الجملة، عمليات الاستيراد المعطلة) — بإنشاء فرع مخصص (`auto-fix/ci-run-<run_id>`)، وارتكاب الإصلاح باستخدام GitHub API، وفتح طلب سحب جاهز للمراجعة.

### 5. Contributor Lint & Onboarding Mentor (Community & Translation)
- **Conventional Commits Lint**: يفحص جميع عناوين الـ commits في طلب السحب مقابل معايير conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, إلخ).
- **Branch Sync Check**: يقارن فرع طلب السحب بالفرع الأساسي المستهدف ويحذر إذا كان متأخراً عنه.
- **Localized Mentorship**: يكتشف اللغة الأساسية للمساهم من موقع الملف الشخصي/السيرة الذاتية أو محتوى طلب السحب ويقدم إرشادات توجيهية محلية ودافئة لعملية الإعداد (onboarding).

---

## 📁 Repository Structure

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

## 🚀 Setup Instructions / تعليمات الإعداد

### 1. Store GitHub Repo Secret

1. افتح مستودعك على GitHub.
2. انتقل إلى **Settings** > **Secrets and variables** > **Actions**.
3. انقر فوق **New repository secret**.
4. الاسم (Name): `OPENAI_API_KEY`
5. القيمة (Value): مفتاح OpenAI API الخاص بك والذي يبدأ بـ `sk-...`
6. انقر فوق **Add secret**.

> **ملاحظة:** يتم إنشاء وحقن `GITHUB_TOKEN` تلقائياً بواسطة GitHub Actions لكل تشغيل. لست بحاجة إلى إضافته يدوياً.

### 2. Enable Workflow Permissions

بشكل افتراضي، تمتلك رموز GitHub Actions صلاحيات للقراءة فقط في المستودعات الجديدة. قم بتفعيل صلاحيات الكتابة:

1. انتقل إلى **Settings** > **Actions** > **General**.
2. قم بالتمرير إلى **Workflow permissions**.
3. حدد **Read and write permissions**.
4. ضع علامة على **Allow GitHub Actions to create and approve pull requests**.
5. انقر فوق **Save**.

### 3. Local Testing

لاختبار السكريبتات محلياً قبل الدفع (push):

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

قم بتشغيل فحص بناء الجملة (syntax check) عبر جميع السكريبتات:

```bash
python -m py_compile scripts/*.py
```

---

## ⚙️ Configuration & Customization

- **النموذج (Model)**: تستخدم جميع السكريبتات نموذج `gpt-4o-mini` لأوقات استجابة سريعة وتكلفة منخفضة. يمكنك تغيير `model="gpt-4o-mini"` إلى `gpt-4o` في `scripts/*.py` إذا لزم الأمر.
- **التوجيهات (Prompts)**: قم بتحرير التوجيهات في `.github/prompts/` لتناسب معايير الترميز الخاصة بمشروعك، أو نبرة الصوت، أو وسوم المشكلات المحددة.
- **عتبة التكرار (Duplicate Threshold)**: في ملف `scripts/issue_triage.py`، اضبط `DUPLICATE_THRESHOLD = 0.90` (من 0.0 إلى 1.0) للتحكم في مدى شدة الإبلاغ عن المشكلات المتشابهة.
- **اللغات المستهدفة (Target Languages)**: في ملف `scripts/community_translate.py`، قم بتعديل `TARGET_LANGUAGES` لإضافة أو إزالة رموز اللغات.

---

## 📄 License

رخصة MIT. مجاني للاستخدام والتعديل لأي مشروع مفتوح المصدر أو تجاري.
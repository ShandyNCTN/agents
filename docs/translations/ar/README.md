# Open Source AI Agents for GitHub

> 5 autonomous GitHub Actions agents powered by OpenAI GPT-4o-mini to streamline open-source project management: issue triage, PR review, documentation sync, CI failure debugging, and multi-language community translation.

*نظام أتمتة يتكون من 5 وكلاء (Agents) لـ GitHub Actions مدعومين بواسطة OpenAI GPT-4o-mini تبسط إدارة مشاريع المصادر المفتوحة: فرز المشاكل (Issue triage)، مراجعة طلبات السحب (PR review)، مزامنة التوثيق والإصدارات، تشخيص أخطاء CI، والترجمة المجتمعية متعددة اللغات.*

---

## 🤖 وكلاء الذكاء الاصطناعي الخمسة (The 5 Agents)

| Agent | Workflow | Script | Trigger | Capabilities |
|-------|----------|--------|---------|--------------|
| **1. Issue Triage** | `.github/workflows/issue-triage.yml` | `scripts/issue_triage.py` | `issues: opened` | تصنيف الوسوم (`bug`, `enhancement`, `documentation`, `question`)، اكتشاف المشاكل المكررة عبر تشابه تضمينات جيب تمام (cosine embeddings)، الإجابة على الأسئلة بروابط الأسئلة الشائعة (FAQ)، **حساب درجة الخطورة بذكاء** (`low`, `medium`, `high`, `critical`) مع وسوم اتفاقية مستوى الخدمة التلقائية `sla:24h`، ومولد **أداة إعادة إنتاج الأخطاء الآلية (MRE)** مع التحقق بأمر واحد. |
| **2. PR Reviewer** | `.github/workflows/pr-reviewer.yml` | `scripts/pr_reviewer.py` | `pull_request: opened, synchronize` | مراجعة الفروق الموحدة (Unified diff) للأخطاء، الأسلوب، والأداء؛ **محرك الأمان الثابت (Static Security Engine)** لفحص الفروق بحثاً عن الأسرار/الرموز المضمنة الثابتة، رموز JWT، روابط قواعد البيانات، ثغرات حقن SQL، اجتياز المسارات (path traversal)، والدوال `eval`/`exec`؛ **مولد الاختبارات التلقائي (Auto-Test Generator)** لتركيب مجموعات اختبار كاملة وقابلة للتنفيذ `pytest`/`unittest` للتغييرات غير المختبرة. |
| **3. Docs & Release Notes** | `.github/workflows/docs-release.yml` | `scripts/docs_release.py` | `push: main`, `release: published` | اكتشاف انحراف التوثيق من الـ commits؛ توليد سجل التغييرات (changelog) المنظم بصيغة markdown من طلبات السحب المدمجة، تحديث ملف `CHANGELOG.md` ونص إصدار GitHub؛ **التغييرات الكاسحة الدلالية ودليل الهجرة (Semantic Breaking Changes & Migration Guide)** لاكتشاف واجهات برمجة التطبيقات العامة المحذوفة/المعاد تسميتها وتغييرات التوقيعات مع أدلة هجرة تفصيلية (قبل/بعد). |
| **4. CI Debugger** | `.github/workflows/ci-debug.yml` | `scripts/ci_debug.py` | `workflow_run: completed (failure)` | جلب سجلات الخطوات الفاشلة من ملف zip الخاص بتشغيل GitHub Actions، تشخيص السبب الجذري عبر نموذج لغوي (LLM)؛ **طلب سحب الإصلاح التلقائي الحقيقي (Real Auto-Heal PR)** الذي يقوم تلقائياً بإنشاء فرع (`auto-fix/ci-run-<id>`)، إجراء commit لإصلاح الملف المستهدف، وفتح طلب سحب مع التشخيص وشرح الإصلاح. |
| **5. Community & Translation** | `.github/workflows/community-translate.yml` | `scripts/community_translate.py` | `issues: labeled ('translate')`, `schedule (weekly)`, `pull_request: opened` | ترجمة التوثيق إلى 5 لغات (`id`, `zh`, `ja`, `es`, `ar`)؛ **موجه الفحص والتوجيه للمساهمين (Contributor Lint & Onboarding Mentor)** لفحص رسائل الـ commit الخاصة بطلبات السحب مقابل معايير Conventional Commits، التحقق من مزامنة الفروع، وتقديم توجيه إرشادي شخصي يتسم بالتعاطف بلغة المساهم الأم. |

---

## 🌟 القدرات الخارقة المتقدمة (Advanced Superpowers)

### 1. أداة إعادة إنتاج الأخطاء الآلية (فرز المشاكل - Issue Triage)
عند تقديم تقرير خطأ، يقوم وكيل الفرز بتحليل آثار التكدس (stack traces) ومقتطفات الكود لإنشاء نص برمجي مستقل وقابل للتنفيذ لإعادة إنتاج الخطأ (`python` أو `javascript` أو `sh`) ونشره مباشرة على المشكلة:
```bash
# 🤖 Automated Bug Reproduction Harness
# Run with one command:
python repro.py
```
تحصل الأخطاء الحرجة تلقائياً على وسوم `severity:critical` و `sla:24h` للاستجابة السريعة للحوادث.

### 2. مولد الاختبارات التلقائي ومحرك قواعد الأمان (مراجِع طلبات السحب - PR Reviewer)
- **محرك الأمان الثابت (Static Security Engine)**: تتم مسح إضافات الفروق مسبقاً بحثاً عن أنماط مفاتيح API، رموز OpenAI/GitHub/AWS، أسرار JWT، سلاسل اتصال قواعد البيانات، سلاسل حقن SQL، اجتياز الدلائل، والدوال الديناميكية `eval`/`exec`.
- **مولد الاختبارات التلقائي (Auto-Test Generator)**: إذا كانت تغييرات الكود تفتقر إلى اختبارات الوحدة، يقوم المراجع بتوليد مجموعة اختبار `pytest` أو `unittest` كاملة وقابلة للنسخ واللصق تغطي المنطق الجديد والحالات الحدية (edge cases).

### 3. التغييرات الكاسحة الدلالية ودليل الهجرة (التوثيق والإصدار - Docs & Release)
يحدد تلقائياً التغييرات الكاسحة عبر طلبات السحب المدمجة (واجهات برمجة التطبيقات المعاد تسميتها/المحذوفة، تواقيع الدوال المعدلة، متغيرات البيئة المعدلة) ويولد قسمًا مخصصًا `### ⚠️ Breaking Changes & Migration Guide` في ملف `CHANGELOG.md` مع أمثلة هجرة خطوة بخطوة (قبل/بعد).

### 4. طلبات سحب الإصلاح التلقائي الحقيقي (مصحح أخطاء CI - CI Debugger)
عند فشل سير عمل CI، يقوم مصحح أخطاء CI بتشخيص الفشل — وللأخطاء المستهدفة القابلة للإصلاح (تثبيت التبعيات، الأخطاء الإملائية، مشاكل بناء الجملة، الواردات المكسورة) — بإنشاء فرع مخصص (`auto-fix/ci-run-<run_id>`)، وإجراء commit للإصلاح باستخدام GitHub API، وفتح طلب سحب جاهز للمراجعة.

### 5. موجه الفحص والتوجيه للمساهمين (المجتمع والترجمة - Community & Translation)
- **فحص Conventional Commits**: يفحص جميع عناوين الـ commits في طلب السحب مقابل معايير conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, إلخ).
- **التحقق من مزامنة الفروع**: يقارن فرع طلب السحب بالفرع المستهدف ويحذر إذا كان متأخراً عنه.
- **التوجيه المحلي**: يكتشف لغة المساهم الأساسية من موقع الملف الشخصي/السيرة الذاتية أو محتوى طلب السحب ويقدم توجيهاً دافئاً ومحلياً وإرشادات انضمام.

---

## 📁 هيكل المستودع (Repository Structure)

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

## 🚀 تعليمات الإعداد / Setup Instructions

### 1. تخزين سر مستودع GitHub (Store GitHub Repo Secret)

1. افتح المستودع الخاص بك على GitHub.
2. اذهب إلى **Settings** > **Secrets and variables** > **Actions**.
3. انقر فوق **New repository secret**.
4. الاسم (Name): `OPENAI_API_KEY`
5. القيمة (Value): مفتاح OpenAI API الخاص بك والذي يبدأ بـ `sk-...`
6. انقر فوق **Add secret**.

> **ملاحظة:** يتم إنشاء وحقن `GITHUB_TOKEN` تلقائياً بواسطة GitHub Actions لكل عملية تشغيل. لا تحتاج إلى إضافته يدوياً.

### 2. تفعيل أذونات سير العمل (Enable Workflow Permissions)

بافتراضياً، تمتلك رموز GitHub Actions أذونات القراءة فقط في المستودعات الجديدة. قم بتفعيل صلاحية الكتابة:

1. اذهب إلى **Settings** > **Actions** > **General**.
2. قم بالتمرير إلى **Workflow permissions**.
3. حدد **Read and write permissions**.
4. حدد خانة الاختيار **Allow GitHub Actions to create and approve pull requests**.
5. انقر فوق **Save**.

### 3. الاختبار المحلي (Local Testing)

لاختبار النصوص البرمجية محلياً قبل الدفع (Push):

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

قم بتشغيل فحص بناء الجملة (syntax check) عبر جميع النصوص البرمجية:

```bash
python -m py_compile scripts/*.py
```

---

## ⚙️ الإعداد والتخصيص (Configuration & Customization)

- **النموذج (Model)**: تستخدم جميع النصوص البرمجية `gpt-4o-mini` للحصول على أوقات استجابة سريعة وتكلفة منخفضة. يمكنك تغيير `model="gpt-4o-mini"` إلى `gpt-4o` في `scripts/*.py` إذا لزم الأمر.
- **الموجهات (Prompts)**: قم بتعديل الموجهات في `.github/prompts/` لتناسب معايير الترميز في مشروعك، أو نبرة الصوت، أو وسوم المشاكل المحددة.
- **حد التكرار (Duplicate Threshold)**: في `scripts/issue_triage.py`، اضبط `DUPLICATE_THRESHOLD = 0.90` (من 0.0 إلى 1.0) للتحكم في مدى صرامة الإبلاغ عن المشاكل المتشابهة.
- **لغات المستهدف (Target Languages)**: في `scripts/community_translate.py`، قم بتعديل `TARGET_LANGUAGES` لإضافة أو إزالة رموز اللغات.

---

## 📄 الترخيص (License)

رخصة MIT. مجاني للاستخدام والتعديل لأي مشروع مفتوح المصدر أو تجاري.
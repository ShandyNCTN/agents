# Contributing Guidelines / إرشادات المساهمة

Thank you for your interest in contributing to **opensource-agents**! We welcome contributions of all kinds: bug reports, feature requests, documentation improvements, and code changes.

شكراً لاهتمامك بالمساهمة في **opensource-agents**! نرحب بجميع أنواع المساهمات: تقارير الأخطاء، طلبات الميزات، تحسينات التوثيق، وتعديلات الكود.

---

## Code of Conduct / مدونة السلوك

- Be welcoming, inclusive, and respectful to all contributors.
- Keep discussions constructive and focused on the technical work.
- Harassment or discrimination of any form will not be tolerated.

- كن مرحباً، شاملماً، ومحترماً لجميع المساهمين.
- حافظ على النقاشات بناءة وتركز على العمل التقني.
- لن يتم التسامح مع المضايقة أو التمييز بأي شكل من الأشكال.

---

## How to Contribute / كيفية المساهمة

### 1. Reporting Issues / الإبلاغ عن المشكلات
- Check existing issues before opening a new one to avoid duplicates.
- Use clear, descriptive titles.
- For bug reports, include steps to reproduce, expected vs actual behavior, and system details.

- تحقق من المشكلات الموجودة قبل فتح مشكلة جديدة لتجنب التكرار.
- استخدم عناوين واضحة وطفيفة الوصف.
- بالنسبة لتقارير الأخطاء، قم تضمين خطوات إعادة إنتاج المشكلة، السلوك المتوقع مقابل الفعلي، وتفاصيل النظام.

### 2. Pull Requests / طلبات السحب (Pull Requests)
1. Fork the repository and create your branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Make your changes:
   - Follow PEP 8 conventions for Python scripts.
   - Include docstrings and type annotations where sensible.
   - If modifying scripts, ensure proper error handling and logging.
   - Keep YAML workflows valid and use concurrency controls.
4. Test locally before pushing:
   ```bash
   # Syntax check all scripts
   python -m py_compile scripts/*.py
   ```
5. Commit with descriptive messages (e.g. `feat: add retry logic to pr_reviewer.py`).
6. Push to your fork and submit a pull request against `main`.

1. قم بعمل Fork للمستودع وأنشئ فرعك (branch) من `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. تثبيت التبعيات (dependencies):
   ```bash
   pip install -r requirements.txt
   ```
3. قم بإجراء تعديلاتك:
   - اتبع اصطلاحات PEP 8 لنصوص بايثون (Python scripts).
   - قم تضمين التعليقات التوثيقية (docstrings) وتعليقات الأنواع (type annotations) حيثما كان ذلك مناسباً.
   - إذا كنت تعدل النصوص، تأكد من المعالجة السليمة للأخطاء وتدوين السجلات (logging).
   - حافظ على صلاحية مسارات عمل YAML واستخدم عناصر التحكم في التزامن (concurrency controls).
4. اختبار محلياً قبل الدفع (push):
   ```bash
   # Syntax check all scripts
   python -m py_compile scripts/*.py
   ```
5. قم بعمل Commit برسائل وصفية (مثل `feat: add retry logic to pr_reviewer.py`).
6. ادفع (push) إلى الـ Fork الخاص بك وقدم طلب سحب (pull request) موجه إلى الفرع `main`.

---

## Development Guidelines / إرشادات التطوير

- **AI Agents**: Scripts use `openai` v1+ syntax and target `gpt-4o-mini` to keep API costs minimal.
- **Prompts**: Store system prompts in `.github/prompts/<agent_name>.txt` rather than embedding long strings in Python code.
- **Secrets**: NEVER commit API keys or tokens. All scripts must read secrets via environment variables.

- **وكلاء الذكاء الاصطناعي (AI Agents)**: تستخدم النصوص بناء الجملة لـ `openai` v1+ وتستهدف `gpt-4o-mini` للحفاظ على تكاليف API في الحد الأدنى.
- **التوجيهات (Prompts)**: قم بتخزين توجيهات النظام في `.github/prompts/<agent_name>.txt` بدلاً من تضمين سلاسل نصية طويلة في كود بايثون.
- **الأسرار (Secrets)**: لا تقم أبداً بـ commit لمفاتيح API أو الرموز المميزة (tokens). يجب أن تقرأ جميع النصوص الأسرار عبر متغيرات البيئة (environment variables).

---

## Translations / الترجمات

We maintain community translations for documentation files in `docs/translations/`:
- `id` — Indonesian (Bahasa Indonesia)
- `zh` — Simplified Chinese (简体中文)
- `ja` — Japanese (日本語)
- `es` — Spanish (Español)
- `ar` — Arabic (العربية)

To trigger automated translation updates, label an issue with `translate` or run the workflow manually via GitHub Actions.

نحن نحتفظ بترجمات المجتمع لملفات التوثيق في `docs/translations/`:
- `id` — الإندونيسية (Bahasa Indonesia)
- `zh` — الصينية المبسطة (简体中文)
- `ja` — اليابانية (日本語)
- `es` — الإسبانية (Español)
- `ar` — العربية (العربية)

لتشغيل تحديثات الترجمة الآلية، ضع تسمية (label) على المشكلة بـ `translate` أو قم بتشغيل مسار العمل (workflow) يدويًا عبر GitHub Actions.
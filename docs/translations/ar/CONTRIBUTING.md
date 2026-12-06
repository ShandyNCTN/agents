# Contributing Guidelines / إرشادات المساهمة

Thank you for your interest in contributing to **opensource-agents**! We welcome contributions of all kinds: bug reports, feature requests, documentation improvements, and code changes.

شكراً لاهتمامك بالمساهمة في **opensource-agents**! نرحب بجميع أنواع المساهمات: تقارير الأخطاء، طلبات الميزات، تحسينات التوثيق، وتغييرات الكود البرمجي.

---

## Code of Conduct / مدونة السلوك

- Be welcoming, inclusive, and respectful to all contributors.
- Keep discussions constructive and focused on the technical work.
- Harassment or discrimination of any form will not be tolerated.

- كن مرحباً وشاملاً ومحترماً لجميع المساهمين.
- حافظ على النقاشات بناءة وتركز على العمل التقني.
- لن يتم التسامح مع أي شكل من أشكال التحرش أو التمييز.

---

## How to Contribute / كيف تساهم

### 1. Reporting Issues / الإبلاغ عن المشكلات
- Check existing issues before opening a new one to avoid duplicates.
- Use clear, descriptive titles.
- For bug reports, include steps to reproduce, expected vs actual behavior, and system details.

- تحقق من المشكلات الموجودة مسبقاً قبل فتح مشكلة جديدة لتجنب التكرار.
- استخدم عناوين واضحة وცبرة.
- بالنسبة لتقارير الأخطاء، قم بتضمين خطوات إعادة إنتاج الخطأ، السلوك المتوقع مقابل السلوك الفعلي، وتفاصيل النظام.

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

1. قم بعمل Fork للمستودع وأنشئ فرعك الخاص من `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. ثبّت الحزم التابعة:
   ```bash
   pip install -r requirements.txt
   ```
3. قم بإجراء تعديلاتك:
   - اتبع معايير PEP 8 لنصوص Python.
   - قم بتضمين توثيق الدوال (docstrings) وتعليقات الأنواع (type annotations) حيثما كان ذلك مناسباً.
   - إذا كنت تعدل النصوص البرمجية، فتأكد من معالجة الأخطاء والتسجيل (logging) بشكل صحيح.
   - حافظ على صلاحية مهام YAML واستخدم عناصر التحكم في التزامن.
4. اختبر محلياً قبل الدفع (push):
   ```bash
   # Syntax check all scripts
   python -m py_compile scripts/*.py
   ```
5. قم بعمل Commit برسائل توضيحية (مثل `feat: add retry logic to pr_reviewer.py`).
6. ادفع (push) إلى نسختك المفروكة (fork) وأرسل طلب سحب (pull request) موجه نحو `main`.

---

## Development Guidelines / إرشادات التطوير

- **AI Agents**: Scripts use `openai` v1+ syntax and target `gpt-4o-mini` to keep API costs minimal.
- **Prompts**: Store system prompts in `.github/prompts/<agent_name>.txt` rather than embedding long strings in Python code.
- **Secrets**: NEVER commit API keys or tokens. All scripts must read secrets via environment variables.

- **وكلاء الذكاء الاصطناعي (AI Agents)**: تستخدم النصوص البرمجية صيغة `openai` الإصدار 1+ وتستهدف نموذج `gpt-4o-mini` للحفاظ على الحد الأدنى من تكاليف واجهة برمجة التطبيقات (API).
- **التوجيهات (Prompts)**: قم بتخزين توجيهات النظام في المسار `.github/prompts/<agent_name>.txt` بدلاً من تضمين نصوص طويلة داخل كود Python.
- **المعلومات السرية (Secrets)**: لا تقم أبداً برفع (commit) مفاتيح API أو الرموز المميزة (tokens). يجب على جميع النصوص قراءة الأسرار عبر متغيّرات البيئة (environment variables).

---

## Translations / الترجمات

We maintain community translations for documentation files in `docs/translations/`:
- `id` — Indonesian (Bahasa Indonesia)
- `zh` — Simplified Chinese (简体中文)
- `ja` — Japanese (日本語)
- `es` — Spanish (Español)
- `ar` — Arabic (العربية)

To trigger automated translation updates, label an issue with `translate` or run the workflow manually via GitHub Actions.

نحن نحتفظ بترجمات مجتمعية لملفات التوثيق في `docs/translations/`:
- `id` — الإندونيسية (Bahasa Indonesia)
- `zh` — الصينية المبسطة (简体中文)
- `ja` — اليابانية (日本語)
- `es` — الإسبانية (Español)
- `ar` — العربية (العربية)

لتشغيل تحديثات الترجمة الآلية، قم بوضع تصنيف (label) للمشكلة باسم `translate` أو قم بتشغيل سير العمل (workflow) يدويًا عبر GitHub Actions.
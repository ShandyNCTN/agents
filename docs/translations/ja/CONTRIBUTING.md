# Contributing Guidelines / 貢献ガイドライン

Thank you for interest in contributing to **opensource-agents**! We welcome contributions of all kinds: bug reports, feature requests, documentation improvements, and code changes.

**opensource-agents** へのご関心とご貢献ありがとうございます！バグ報告、機能リクエスト、ドキュメントの改善、コードの変更など、あらゆる形での貢献を歓迎いたします。

---

## Code of Conduct / 行動規範

- Be welcoming, inclusive, and respectful to all contributors.
  - すべての貢献者に対して、歓迎的で、包括的で、敬意を持った態度で接してください。
- Keep discussions constructive and focused on the technical work.
  - ディスカッションは建設的に保ち、技術的な作業に焦点を当ててください。
- Harassment or discrimination of any form will not be tolerated.
  - いかなる形態のハラスメントや差別も容認されません。

---

## How to Contribute / 貢献方法

### 1. Reporting Issues / イシューの報告
- Check existing issues before opening a new one to avoid duplicates.
  - 重複を防ぐため、新しいイシューを作成する前に既存のイシューを確認してください。
- Use clear, descriptive titles.
  - 明確で分かりやすいタイトルを使用してください。
- For bug reports, include steps to reproduce, expected vs actual behavior, and system details.
  - バグ報告の際は、再現手順、期待される動作と実際の動作、およびシステムの詳細を記載してください。

### 2. Pull Requests / プルリクエスト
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

---

## Development Guidelines / 開発ガイドライン

- **AI Agents**: Scripts use `openai` v1+ syntax and target `gpt-4o-mini` to keep API costs minimal.
- **Prompts**: Store system prompts in `.github/prompts/<agent_name>.txt` rather than embedding long strings in Python code.
- **Secrets**: NEVER commit API keys or tokens. All scripts must read secrets via environment variables.

---

## Translations / 翻訳

We maintain community translations for documentation files in `docs/translations/`:
- `id` — Indonesian (Bahasa Indonesia)
- `zh` — Simplified Chinese (简体中文)
- `ja` — Japanese (日本語)
- `es` — Spanish (Español)
- `ar` — Arabic (العربية)

To trigger automated translation updates, label an issue with `translate` or run the workflow manually via GitHub Actions.
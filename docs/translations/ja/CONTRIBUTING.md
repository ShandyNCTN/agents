# Contributing Guidelines / 貢献ガイドライン

Thank you for your interest in contributing to **opensource-agents**! We welcome contributions of all kinds: bug reports, feature requests, documentation improvements, and code changes.

**opensource-agents**へのご関心とコントリビューションのご検討ありがとうございます！バグ報告、機能要望、ドキュメントの改善、コードの変更など、あらゆる形でのコントリビューションを歓迎します。

---

## Code of Conduct / 行動規範

- Be welcoming, inclusive, and respectful to all contributors.
  すべてのコントリビューターを温かく迎え入れ、包括的かつ敬意を持って接してください。
- Keep discussions constructive and focused on the technical work.
  議論は建設的であり続け、技術的な作業に焦点を当ててください。
- Harassment or discrimination of any form will not be tolerated.
  いかなる形式のハラスメントや差別も容認されません。

---

## How to Contribute / コントリビューションの方法

### 1. Reporting Issues / イシューの報告
- Check existing issues before opening a new one to avoid duplicates.
  重複を防ぐため、新しいイシューを開く前に既存のイシューを確認してください。
- Use clear, descriptive titles.
  明確で分かりやすいタイトルを使用してください。
- For bug reports, include steps to reproduce, expected vs actual behavior, and system details.
  バグ報告の場合は、再現手順、期待される動作と実際の動作、およびシステム詳細を記載してください。

### 2. Pull Requests / プルリクエスト
1. Fork the repository and create your branch from `main`:
   リポジトリをフォークし、`main` からブランチを作成します：
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Install dependencies:
   依存関係をインストールします：
   ```bash
   pip install -r requirements.txt
   ```
3. Make your changes:
   変更を加えます：
   - Follow PEP 8 conventions for Python scripts.
     Pythonスクリプトでは PEP 8 規約に従ってください。
   - Include docstrings and type annotations where sensible.
     適切な箇所には、ドキュメント文字列（docstrings）と型ヒントを含めてください。
   - If modifying scripts, ensure proper error handling and logging.
     スクリプトを変更する場合は、適切なエラーハンドリングとロギングを行ってください。
   - Keep YAML workflows valid and use concurrency controls.
     YAMLワークフローの構文を正しく保ち、並行性制御を使用してください。
4. Test locally before pushing:
   プッシュする前にローカルでテストを実行します：
   ```bash
   # Syntax check all scripts
   python -m py_compile scripts/*.py
   ```
5. Commit with descriptive messages (e.g. `feat: add retry logic to pr_reviewer.py`).
   分かりやすいメッセージでコミットします（例：`feat: add retry logic to pr_reviewer.py`）。
6. Push to your fork and submit a pull request against `main`.
   フォークにプッシュし、`main` に対してプルリクエストを送信します。

---

## Development Guidelines / 開発ガイドライン

- **AI Agents**: Scripts use `openai` v1+ syntax and target `gpt-4o-mini` to keep API costs minimal.
  **AIエージェント**: APIコストを最小限に抑えるため、スクリプトは `openai` v1以降の構文を使用し、`gpt-4o-mini` をターゲットにしています。
- **Prompts**: Store system prompts in `.github/prompts/<agent_name>.txt` rather than embedding long strings in Python code.
  **プロンプト**: 長い文字列をPythonコード内に直接埋め込むのではなく、システムプロンプトは `.github/prompts/<agent_name>.txt` に保存してください。
- **Secrets**: NEVER commit API keys or tokens. All scripts must read secrets via environment variables.
  **シークレット**: APIキーやトークンを絶対にコミットしないでください。すべてのスクリプトは環境変数経由でシークレットを読み取る必要があります。

---

## Translations / 翻訳

We maintain community translations for documentation files in `docs/translations/`:
`docs/translations/` 内のドキュメントファイルについては、コミュニティによる翻訳を維持しています：
- `id` — Indonesian (Bahasa Indonesia)
- `zh` — Simplified Chinese (简体中文)
- `ja` — Japanese (日本語)
- `es` — Spanish (Español)
- `ar` — Arabic (العربية)

To trigger automated translation updates, label an issue with `translate` or run the workflow manually via GitHub Actions.
自動翻訳の更新をトリガーするには、イシューに `translate` ラベルを付与するか、GitHub Actions経由でワークフローを手動実行してください。
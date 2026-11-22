# Open Source AI Agents for GitHub

> 5 autonomous GitHub Actions agents powered by OpenAI GPT-4o-mini to streamline open-source project management: issue triage, PR review, documentation sync, CI failure debugging, and multi-language community translation.

*Sistem otomasi 5 agent GitHub Actions bertenaga OpenAI GPT-4o-mini untuk mempermudah pengelolaan proyek open-source: triage issue, review PR, sinkronisasi dokumentasi & rilis, diagnosis kegagalan CI, dan penerjemahan komunitas multi-bahasa.*

---

## 🤖 5 Agent Utama

| Agent | Workflow | Script | Trigger | Kemampuan |
|-------|----------|--------|---------|-----------|
| **1. Issue Triage** | `.github/workflows/issue-triage.yml` | `scripts/issue_triage.py` | `issues: opened` | Mengkategorikan label (`bug`, `enhancement`, `documentation`, `question`), mendeteksi issue duplikat melalui kemiripan cosine embeddings, menjawab pertanyaan dengan tautan FAQ, **penilaian tingkat keparahan cerdas** (`low`, `medium`, `high`, `critical`) dengan label SLA otomatis `sla:24h`, dan penyintesis **Automated Bug Reproduction Harness (MRE)** dengan verifikasi 1 perintah. |
| **2. PR Reviewer** | `.github/workflows/pr-reviewer.yml` | `scripts/pr_reviewer.py` | `pull_request: opened, synchronize` | Review unified diff untuk bug, gaya kode, dan performa; **Static Security Engine** yang memindai diff untuk mencari *hardcoded secret*, token, JWT, URI DB, SQLi, *path traversal*, `eval`/`exec`; **Auto-Test Generator** yang menyintesis rangkaian pengujian `pytest`/`unittest` lengkap yang dapat dijalankan untuk perubahan yang belum diuji. |
| **3. Docs & Release Notes** | `.github/workflows/docs-release.yml` | `scripts/docs_release.py` | `push: main`, `release: published` | Mendeteksi pergeseran dokumentasi dari commit; membuat changelog markdown terstruktur dari PR yang digabungkan, memperbarui `CHANGELOG.md` & badan rilis GitHub; **Semantic Breaking Changes & Migration Guide** yang mendeteksi API publik yang dihapus/diubah namanya serta perubahan tanda tangan fungsi (*signature*) beserta panduan migrasi Sebelum/Sesudah. |
| **4. CI Debugger** | `.github/workflows/ci-debug.yml` | `scripts/ci_debug.py` | `workflow_run: completed (failure)` | Mengambil log langkah yang gagal dari file zip run GitHub Actions, mendiagnosis akar permasalahan via LLM; **Real Auto-Heal PR** yang secara otomatis membuat branch (`auto-fix/ci-run-<id>`), melakukan commit perbaikan file yang ditargetkan, dan membuka Pull Request beserta penjelasan diagnosis dan perbaikannya. |
| **5. Community & Translation** | `.github/workflows/community-translate.yml` | `scripts/community_translate.py` | `issues: labeled ('translate')`, `schedule (weekly)`, `pull_request: opened` | Menerjemahkan dokumentasi ke 5 bahasa (`id`, `zh`, `ja`, `es`, `ar`); **Contributor Lint & Onboarding Mentor** yang memeriksa pesan commit PR terhadap Conventional Commits, memverifikasi sinkronisasi branch, dan memberikan bimbingan personal yang empatik dalam bahasa ibu kontributor. |

---

## 🌟 Superpower Lanjutan

### 1. Automated Bug Reproduction Harness (Issue Triage)
Ketika laporan bug dibuat, agent triage menganalisis *stack trace* dan potongan kode untuk menyintesis skrip reproduksi mandiri yang dapat dijalankan (`python`, `javascript`, atau `sh`) dan mempostingnya langsung ke issue tersebut:
```bash
# 🤖 Automated Bug Reproduction Harness
# Jalankan dengan satu perintah:
python repro.py
```
Bug kritis akan secara otomatis menerima label `severity:critical` dan `sla:24h` untuk penanganan insiden yang dipercepat.

### 2. Auto-Test Generator & Security Rule Engine (PR Reviewer)
- **Static Security Engine**: Penambahan pada diff dipindai terlebih dahulu terhadap pola kunci API, token OpenAI/GitHub/AWS, secret JWT, *string* koneksi database, *string* SQL injection, *directory traversal*, dan penggunaan `eval`/`exec` dinamis.
- **Auto-Test Generator**: Jika perubahan kode belum memiliki unit test, reviewer akan menghasilkan rangkaian pengujian `pytest` atau `unittest` yang lengkap dan siap disalin untuk mencakup logika baru serta *edge cases*.

### 3. Semantic Breaking Changes & Migration Guide (Docs & Release)
Secara otomatis mengidentifikasi *breaking changes* di seluruh pull request yang digabungkan (API yang diubah namanya/dihapus, tanda tangan fungsi yang diubah, variabel lingkungan yang dimodifikasi) dan menghasilkan bagian khusus `### ⚠️ Breaking Changes & Migration Guide` di dalam `CHANGELOG.md` beserta contoh migrasi Sebelum/Sesudah langkah demi langkah.

### 4. Real Auto-Heal PRs (CI Debugger)
Ketika workflow CI gagal, CI debugger mendiagnosis kegagalan tersebut dan—untuk error yang ditargetkan dan dapat diperbaiki (pin dependensi, salah ketik, masalah sintaksis, impor yang rusak)—membuat branch khusus (`auto-fix/ci-run-<run_id>`), melakukan commit perbaikan menggunakan GitHub API, dan membuka Pull Request yang siap untuk direview.

### 5. Contributor Lint & Onboarding Mentor (Community & Translation)
- **Conventional Commits Lint**: Memeriksa semua subjek commit dalam PR terhadap standar *conventional commits* (`feat:`, `fix:`, `docs:`, `chore:`, dll.).
- **Branch Sync Check**: Membandingkan branch PR dengan branch target dan memberikan peringatan jika branch tersebut sudah tertinggal.
- **Localized Mentorship**: Mendeteksi bahasa utama kontributor dari lokasi/bio profil atau konten PR serta memberikan bimbingan dan panduan orientasi yang hangat dan dilokalkan.

---

## 📁 Struktur Repository

```
opensource-agents/
├── .github/
│   ├── prompts/
│   │   ├── ci_debug.txt             # System prompt: Diagnosis log CI
│   │   ├── community_translate.txt  # System prompt: Aturan penerjemahan dokumentasi
│   │   ├── docs_release.txt         # System prompt: Analisis changelog & dokumentasi
│   │   ├── issue_triage.txt         # System prompt: Klasifikasi issue
│   │   └── pr_reviewer.txt          # System prompt: Kriteria code review
│   └── workflows/
│       ├── ci-debug.yml             # Workflow Agent 4
│       ├── community-translate.yml  # Workflow Agent 5
│       ├── docs-release.yml         # Workflow Agent 3
│       ├── issue-triage.yml         # Workflow Agent 1
│       └── pr-reviewer.yml          # Workflow Agent 2
├── docs/
│   └── translations/                # Dibuat otomatis oleh Agent 5
│       ├── ar/
│       ├── es/
│       ├── id/
│       ├── ja/
│       └── zh/
├── scripts/
│   ├── ci_debug.py                  # Implementasi Agent 4
│   ├── community_translate.py       # Implementasi Agent 5
│   ├── docs_release.py              # Implementasi Agent 3
│   ├── issue_triage.py              # Implementasi Agent 1
│   └── pr_reviewer.py               # Implementasi Agent 2
├── .env.example                     # Contoh environment variables
├── CONTRIBUTING.md                  # Panduan kontribusi
├── requirements.txt                 # Dependensi Python
└── README.md
```

---

## 🚀 Setup Instructions / Petunjuk Pengaturan

### 1. Simpan Secret Repo GitHub

1. Buka repository Anda di GitHub.
2. Pergi ke **Settings** > **Secrets and variables** > **Actions**.
3. Klik **New repository secret**.
4. Name: `OPENAI_API_KEY`
5. Value: Kunci API OpenAI Anda yang dimulai dengan `sk-...`
6. Klik **Add secret**.

> **Catatan:** `GITHUB_TOKEN` secara otomatis dibuat dan disuntikkan oleh GitHub Actions untuk setiap kali run. Anda tidak perlu menambahkannya secara manual.

### 2. Aktifkan Izin Workflow

Secara default, token GitHub Actions memiliki izin *read-only* pada repository baru. Aktifkan akses tulis (*write access*):

1. Buka **Settings** > **Actions** > **General**.
2. Gulir ke bagian **Workflow permissions**.
3. Pilih **Read and write permissions**.
4. Centang **Allow GitHub Actions to create and approve pull requests**.
5. Klik **Save**.

### 3. Pengujian Lokal

Untuk menguji skrip secara lokal sebelum melakukan push:

```bash
# Clone repository
git clone https://github.com/your-username/opensource-agents.git
cd opensource-agents

# Siapkan virtual environment
python -m venv .venv
source .venv/bin/activate  # Pada Windows: .venv\Scripts\activate

# Instal dependensi
pip install -r requirements.txt

# Konfigurasikan environment variables
cp .env.example .env
# Edit .env dengan OPENAI_API_KEY dan GITHUB_TOKEN asli Anda
```

Jalankan pemeriksaan sintaksis pada semua skrip:

```bash
python -m py_compile scripts/*.py
```

---

## ⚙️ Konfigurasi & Kustomisasi

- **Model**: Semua skrip menggunakan `gpt-4o-mini` untuk waktu respons yang cepat dan biaya yang rendah. Anda dapat mengubah `model="gpt-4o-mini"` menjadi `gpt-4o` di dalam `scripts/*.py` jika diperlukan.
- **Prompt**: Edit prompt di dalam `.github/prompts/` agar sesuai dengan standar penulisan kode proyek Anda, nada suara (*tone of voice*), atau label issue tertentu.
- **Duplicate Threshold**: Di dalam `scripts/issue_triage.py`, sesuaikan `DUPLICATE_THRESHOLD = 0.90` (0.0 hingga 1.0) untuk mengontrol seberapa agresif issue yang serupa ditandai.
- **Target Languages**: Di dalam `scripts/community_translate.py`, modifikasi `TARGET_LANGUAGES` untuk menambah atau menghapus kode bahasa.

---

## 📄 Lisensi

Lisensi MIT. Bebas digunakan dan dimodifikasi untuk proyek open-source atau komersial apa pun.
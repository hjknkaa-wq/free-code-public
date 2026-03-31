# free-code

**Build gratis dari Claude Code.**

Semua telemetry dihapus. Semua guardrail security-prompt yang diinjeksi dihapus. Semua fitur eksperimental dibuka. Satu binary, tanpa callback pulang ke server.

```bash
curl -fsSL https://raw.githubusercontent.com/paoloanzn/free-code/main/install.sh | bash
```

> Script ini akan memeriksa sistem Anda, memasang Bun jika diperlukan, melakukan clone, build dengan semua fitur aktif, lalu menaruh `free-code` ke PATH. Setelah itu cukup `export ANTHROPIC_API_KEY="***"` lalu jalankan `free-code`.

<p align="center">
  <img src="assets/screenshot.png" alt="tangkapan layar free-code" width="800" />
</p>

---

## Apa ini

Ini adalah fork bersih dan bisa di-build dari CLI [Claude Code](https://docs.anthropic.com/en/docs/claude-code) milik Anthropic — agent coding AI yang berjalan native di terminal. Source upstream-nya menjadi tersedia untuk publik pada 31 Maret 2026 melalui paparan source map di distribusi npm.

Fork ini menerapkan tiga kategori perubahan di atas snapshot tersebut:

### 1. Telemetry dihapus

Binary upstream melakukan callback ke server melalui OpenTelemetry/gRPC, analitik GrowthBook, pelaporan error Sentry, dan logging event kustom. Pada build ini:

- Semua endpoint telemetry keluar dieliminasi lewat dead-code elimination atau di-stub
- Evaluasi feature flag GrowthBook tetap berjalan secara lokal bila dibutuhkan untuk runtime gate, tetapi tidak mengirim laporan balik
- Tidak ada crash report, tidak ada usage analytics, tidak ada session fingerprinting

### 2. Guardrail security-prompt dihapus

Anthropic menyisipkan instruksi tingkat sistem ke setiap percakapan untuk membatasi perilaku Claude melampaui enforcement yang sudah dimiliki model itu sendiri. Beberapa contohnya:

- Pola refusal yang di-hardcode untuk kategori prompt tertentu
- Blok instruksi "cyber risk" yang diinjeksi
- Overlay keamanan managed settings yang didorong dari server Anthropic

Build ini menghapus injeksi tersebut. Safety training bawaan model tetap berlaku — perubahan ini hanya menghapus lapisan pembatas tambahan berbasis prompt yang dibungkus oleh CLI.

### 3. Fitur eksperimental diaktifkan

Claude Code memiliki puluhan feature flag yang digate lewat switch compile-time `bun:bundle`. Sebagian besar dinonaktifkan pada rilis npm publik. Build ini membuka semua 45+ flag yang masih bisa dikompilasi dengan bersih, termasuk:

| Fitur | Fungsinya |
|---|---|
| `ULTRAPLAN` | Perencanaan multi-agent jarak jauh di Claude Code web (kelas Opus) |
| `ULTRATHINK` | Mode berpikir mendalam — ketik `ultrathink` untuk menaikkan effort reasoning |
| `VOICE_MODE` | Input suara push-to-talk dan dikte |
| `AGENT_TRIGGERS` | Tool cron/trigger lokal untuk otomasi background |
| `BRIDGE_MODE` | Bridge remote-control untuk IDE (VS Code, JetBrains) |
| `TOKEN_BUDGET` | Pelacakan token budget dan peringatan pemakaian |
| `BUILTIN_EXPLORE_PLAN_AGENTS` | Preset agent explore/plan bawaan |
| `VERIFICATION_AGENT` | Agent verifikasi untuk validasi tugas |
| `BASH_CLASSIFIER` | Keputusan izin bash dengan bantuan classifier |
| `EXTRACT_MEMORIES` | Ekstraksi memori otomatis setelah query |
| `HISTORY_PICKER` | Pemilih riwayat prompt interaktif |
| `MESSAGE_ACTIONS` | Titik masuk action pesan di UI |
| `QUICK_SEARCH` | Pencarian cepat prompt |
| `SHOT_STATS` | Statistik distribusi shot |
| `COMPACTION_REMINDERS` | Pengingat cerdas terkait compaction konteks |
| `CACHED_MICROCOMPACT` | State microcompact yang di-cache selama alur query |

Lihat [FEATURES.md](FEATURES.md) untuk audit lengkap semua 88 flag dan statusnya.

---

## Instalasi cepat

```bash
curl -fsSL https://raw.githubusercontent.com/paoloanzn/free-code/main/install.sh | bash
```

Perintah ini akan memeriksa sistem Anda, memasang Bun jika diperlukan, melakukan clone repo, membangun binary dengan semua fitur eksperimental aktif, lalu membuat symlink `free-code` ke PATH Anda.

Setelah terpasang, cukup jalankan:

```bash
export ANTHROPIC_API_KEY="***"
free-code
```

---

## Kebutuhan sistem

- [Bun](https://bun.sh) >= 1.3.11
- macOS atau Linux (Windows lewat WSL)
- API key Anthropic (set `ANTHROPIC_API_KEY` di environment Anda)

```bash
# Pasang Bun jika belum ada
curl -fsSL https://bun.sh/install | bash
```

---

## Build

```bash
# Clone repo
git clone https://github.com/paoloanzn/free-code.git
cd free-code

# Install dependency
bun install

# Build standar — menghasilkan ./cli
bun run build

# Build dev — versi bertanda dev, memakai experimental GrowthBook key
bun run build:dev

# Build dev dengan SEMUA fitur eksperimental yang aktif — menghasilkan ./cli-dev
bun run build:dev:full

# Build compiled (output alternatif) — menghasilkan ./dist/cli
bun run compile
```

### Varian build

| Perintah | Output | Fitur | Catatan |
|---|---|---|---|
| `bun run build` | `./cli` | `VOICE_MODE` saja | Binary mirip produksi |
| `bun run build:dev` | `./cli-dev` | `VOICE_MODE` saja | Versi bertanda dev |
| `bun run build:dev:full` | `./cli-dev` | Semua 45+ flag eksperimental | Build unlock penuh |
| `bun run compile` | `./dist/cli` | `VOICE_MODE` saja | Direktori output alternatif |

### Feature flag individual

Anda juga bisa mengaktifkan flag tertentu tanpa memakai bundle penuh:

```bash
# Aktifkan hanya ultraplan dan ultrathink
bun run ./scripts/build.ts --feature=ULTRAPLAN --feature=ULTRATHINK

# Aktifkan satu flag tertentu di atas build dev
bun run ./scripts/build.ts --dev --feature=BRIDGE_MODE
```

---

## Menjalankan

```bash
# Jalankan binary hasil build secara langsung
./cli

# Atau binary dev
./cli-dev

# Atau jalankan langsung dari source (startup lebih lambat)
bun run dev

# Set API key Anda
export ANTHROPIC_API_KEY="***"

# Atau pakai OAuth Claude.ai
./cli /login
```

### Tes cepat

```bash
# Mode one-shot
./cli -p "file apa saja yang ada di direktori ini?"

# REPL interaktif (default)
./cli

# Dengan model tertentu
./cli --model claude-sonnet-4-6-20250514
```

---

## Struktur project

```text
scripts/
  build.ts              # Script build dengan sistem feature flag

src/
  entrypoints/cli.tsx   # Entry point CLI
  commands.ts           # Registry command (slash command)
  tools.ts              # Registry tool (tool agent)
  QueryEngine.ts        # Mesin query LLM
  screens/REPL.tsx      # UI interaktif utama

  commands/             # Implementasi /slash command
  tools/                # Implementasi tool agent (Bash, Read, Edit, dll.)
  components/           # Komponen UI terminal berbasis Ink/React
  hooks/                # React hooks
  services/             # API client, MCP, OAuth, analytics
  state/                # App state store
  utils/                # Utilitas
  skills/               # Sistem skill
  plugins/              # Sistem plugin
  bridge/               # Bridge IDE
  voice/                # Input suara
  tasks/                # Manajemen background task
```

---

## Tech stack

| | |
|---|---|
| Runtime | [Bun](https://bun.sh) |
| Bahasa | TypeScript |
| UI terminal | React + [Ink](https://github.com/vadimdemedes/ink) |
| Parsing CLI | [Commander.js](https://github.com/tj/commander.js) |
| Validasi schema | Zod v4 |
| Pencarian kode | ripgrep (dibundel) |
| Protokol | MCP, LSP |
| API | Anthropic Messages API |

---

## Mirror IPFS

Salinan penuh repository ini dipin secara permanen di IPFS melalui Filecoin:

- **CID:** `bafybeiegvef3dt24n2znnnmzcud2vxat7y7rl5ikz7y7yoglxappim54bm`
- **Gateway:** https://w3s.link/ipfs/bafybeiegvef3dt24n2znnnmzcud2vxat7y7rl5ikz7y7yoglxappim54bm

Kalau repo ini ditakedown, kodenya tetap ada.

---

## Lisensi

Source Claude Code asli adalah milik Anthropic. Fork ini ada karena source tersebut sempat terekspos ke publik melalui distribusi npm mereka. Gunakan sesuai pertimbangan Anda sendiri.

# Audit Feature Flag

Tanggal audit: 2026-03-31

Repository ini saat ini mereferensikan 88 feature flag compile-time berbentuk `feature('FLAG')`.
Saya mengeceknya ulang dengan membundel CLI sekali untuk tiap flag di atas definisi
build eksternal dan external dependency yang berlaku saat ini. Hasilnya:

- 54 flag berhasil dibundel dengan bersih pada snapshot ini
- 34 flag masih gagal dibundel

Penting: "berhasil dibundel dengan bersih" tidak selalu berarti "aman dipakai saat runtime".
Beberapa flag masih bergantung pada modul native opsional, OAuth claude.ai, gate
GrowthBook, atau package `@ant/*` yang dieksternalisasi.

## Varian Build

- `bun run build`
  Membangun binary eksternal reguler ke `./cli`.
- `bun run compile`
  Membangun binary eksternal reguler ke `./dist/cli`.
- `bun run build:dev`
  Membangun `./cli-dev` dengan versi bertanda dev dan experimental GrowthBook key.
- `bun run build:dev:full`
  Membangun `./cli-dev` dengan seluruh bundle "Fitur Eksperimental yang Berfungsi"
  dari dokumen ini, minus `CHICAGO_MCP`. Flag itu masih bisa dikompilasi,
  tetapi binary eksternal tidak bisa boot bersih dengannya karena startup
  menyentuh package runtime `@ant/computer-use-mcp` yang hilang.

## Default Build Flags

- `VOICE_MODE`
  Kini termasuk dalam pipeline build default, bukan hanya build dev.
  Flag ini mengaktifkan `/voice`, UI push-to-talk, voice notices, dan plumbing dikte.
  Saat runtime, fitur ini tetap bergantung pada OAuth claude.ai plus modul audio
  native atau perekam fallback seperti SoX.

## Fitur Eksperimental yang Berfungsi

Ini adalah flag yang mengubah perilaku atau terlihat oleh pengguna dan saat ini
masih bisa dibundel dengan bersih. Pada snapshot ini, semuanya tetap sebaiknya
dianggap eksperimental kecuali bila secara eksplisit disebut aktif secara default.

### Eksperimen Interaksi dan UI

- `AWAY_SUMMARY`
  Menambahkan perilaku ringkasan saat pengguna jauh dari keyboard di REPL.
- `HISTORY_PICKER`
  Mengaktifkan pemilih riwayat prompt interaktif.
- `HOOK_PROMPTS`
  Meneruskan teks prompt/request ke alur eksekusi hook.
- `KAIROS_BRIEF`
  Mengaktifkan layout transkrip khusus brief dan UX yang berorientasi BriefTool tanpa seluruh stack assistant.
- `KAIROS_CHANNELS`
  Mengaktifkan channel notices dan plumbing callback channel di sekitar messaging MCP/channel.
- `LODESTONE`
  Mengaktifkan alur deep-link / protocol-registration beserta wiring pengaturannya.
- `MESSAGE_ACTIONS`
  Mengaktifkan titik masuk action pesan di UI interaktif.
- `NEW_INIT`
  Mengaktifkan jalur keputusan `/init` yang lebih baru.
- `QUICK_SEARCH`
  Mengaktifkan perilaku quick-search prompt.
- `SHOT_STATS`
  Mengaktifkan tampilan statistik distribusi shot tambahan.
- `TOKEN_BUDGET`
  Mengaktifkan pelacakan token budget, prompt trigger, dan UI peringatan token.
- `ULTRAPLAN`
  Mengaktifkan `/ultraplan`, prompt trigger, dan affordance keluar dari plan mode.
- `ULTRATHINK`
  Mengaktifkan switch mode kedalaman berpikir tambahan.
- `VOICE_MODE`
  Mengaktifkan toggle voice, keybinding dikte, voice notice, dan UI voice.

### Eksperimen Agent, Memory, dan Planning

- `AGENT_MEMORY_SNAPSHOT`
  Menyimpan state snapshot memori agent kustom tambahan di aplikasi.
- `AGENT_TRIGGERS`
  Mengaktifkan tool cron/trigger lokal dan skill bawaan terkait trigger.
- `AGENT_TRIGGERS_REMOTE`
  Mengaktifkan jalur tool remote trigger.
- `BUILTIN_EXPLORE_PLAN_AGENTS`
  Mengaktifkan preset agent explore/plan bawaan.
- `CACHED_MICROCOMPACT`
  Mengaktifkan state microcompact yang di-cache di alur query dan API.
- `COMPACTION_REMINDERS`
  Mengaktifkan reminder copy di sekitar alur compaction dan attachment.
- `EXTRACT_MEMORIES`
  Mengaktifkan hook ekstraksi memori pasca-query.
- `PROMPT_CACHE_BREAK_DETECTION`
  Mengaktifkan deteksi cache-break di sekitar alur compaction/query/API.
- `TEAMMEM`
  Mengaktifkan file team-memory, watcher hook, dan pesan UI terkait.
- `VERIFICATION_AGENT`
  Mengaktifkan panduan verification-agent dalam prompt serta tooling task/todo.

### Eksperimen Tool, Permission, dan Remote

- `BASH_CLASSIFIER`
  Mengaktifkan keputusan izin bash dengan bantuan classifier.
- `BRIDGE_MODE`
  Mengaktifkan jalur command dan entitlement untuk Remote Control / REPL bridge.
- `CCR_AUTO_CONNECT`
  Mengaktifkan jalur default auto-connect CCR.
- `CCR_MIRROR`
  Mengaktifkan sesi mirror CCR outbound-only.
- `CCR_REMOTE_SETUP`
  Mengaktifkan jalur command remote setup.
- `CHICAGO_MCP`
  Mengaktifkan jalur integrasi computer-use MCP dan pemuatan wrapper terkait.
- `CONNECTOR_TEXT`
  Mengaktifkan penanganan blok connector-text di alur API/logging/UI.
- `MCP_RICH_OUTPUT`
  Mengaktifkan rendering UI MCP yang lebih kaya.
- `NATIVE_CLIPBOARD_IMAGE`
  Mengaktifkan jalur cepat image clipboard native macOS.
- `POWERSHELL_AUTO_MODE`
  Mengaktifkan penanganan permission auto-mode khusus PowerShell.
- `TREE_SITTER_BASH`
  Mengaktifkan backend parser bash berbasis tree-sitter.
- `TREE_SITTER_BASH_SHADOW`
  Mengaktifkan jalur rollout shadow untuk tree-sitter bash.
- `UNATTENDED_RETRY`
  Mengaktifkan perilaku retry tanpa intervensi di alur API retry.

## Support Flag yang Bersih Saat Bundle

Flag-flag berikut juga bisa dibundel dengan bersih, tetapi sebagian besar hanya
berupa rollout toggle, platform toggle, telemetry toggle, atau plumbing internal,
bukan fitur eksperimental yang terlihat langsung oleh pengguna.

- `ABLATION_BASELINE`
  Toggle entrypoint CLI untuk ablation/baseline.
- `ALLOW_TEST_VERSIONS`
  Mengizinkan test version dalam alur native installer.
- `ANTI_DISTILLATION_CC`
  Menambahkan metadata request anti-distillation.
- `BREAK_CACHE_COMMAND`
  Menyisipkan jalur command break-cache.
- `COWORKER_TYPE_TELEMETRY`
  Menambahkan field telemetry tipe coworker.
- `DOWNLOAD_USER_SETTINGS`
  Mengaktifkan jalur pull settings-sync.
- `DUMP_SYSTEM_PROMPT`
  Mengaktifkan jalur dump system prompt.
- `FILE_PERSISTENCE`
  Mengaktifkan plumbing persistensi file.
- `HARD_FAIL`
  Mengaktifkan perilaku failure/logging yang lebih ketat.
- `IS_LIBC_GLIBC`
  Memaksa deteksi environment glibc.
- `IS_LIBC_MUSL`
  Memaksa deteksi environment musl.
- `NATIVE_CLIENT_ATTESTATION`
  Menambahkan teks marker native attestation di header sistem.
- `PERFETTO_TRACING`
  Mengaktifkan hook tracing perfetto.
- `SKILL_IMPROVEMENT`
  Mengaktifkan hook peningkatan skill.
- `SKIP_DETECTION_WHEN_AUTOUPDATES_DISABLED`
  Melewati deteksi updater saat auto-update dinonaktifkan.
- `SLOW_OPERATION_LOGGING`
  Mengaktifkan logging operasi lambat.
- `UPLOAD_USER_SETTINGS`
  Mengaktifkan jalur push settings-sync.

## Aman Dikompilasi, Tetapi Ada Catatan Runtime

Flag-flag berikut bisa dibundel saat ini, tetapi tetap sebaiknya dianggap
eksperimental karena punya catatan runtime yang berarti:

- `VOICE_MODE`
  Bisa dibundel bersih, tetapi butuh OAuth claude.ai dan backend perekaman lokal.
  Modul audio native kini opsional; pada mesin ini jalur fallback meminta
  `brew install sox`.
- `NATIVE_CLIPBOARD_IMAGE`
  Bisa dibundel bersih, tetapi hanya mempercepat pembacaan clipboard macOS bila
  `image-processor-napi` tersedia.
- `BRIDGE_MODE`, `CCR_AUTO_CONNECT`, `CCR_MIRROR`, `CCR_REMOTE_SETUP`
  Bisa dibundel bersih, tetapi saat runtime tetap digate oleh OAuth claude.ai
  plus pemeriksaan entitlement GrowthBook.
- `KAIROS_BRIEF`, `KAIROS_CHANNELS`
  Bisa dibundel bersih, tetapi tidak memulihkan seluruh stack assistant yang hilang.
  Flag ini hanya membuka surface brief/channel tertentu yang masih ada.
- `CHICAGO_MCP`
  Bisa dibundel bersih, tetapi jalur runtime masih menyentuh package
  `@ant/computer-use-*` yang dieksternalisasi. Jadi ini aman secara kompilasi,
  belum sepenuhnya aman saat runtime, pada snapshot eksternal ini.
- `TEAMMEM`
  Bisa dibundel bersih, tetapi baru berguna bila file/konfigurasi team-memory
  benar-benar diaktifkan di environment.

## Flag Rusak dengan Jalur Rekonstruksi yang Cukup Mudah

Ini adalah flag yang gagal tetapi hambatannya tampak cukup kecil, sehingga
rekonstruksi terfokus kemungkinan bisa memulihkannya tanpa harus membangun ulang
seluruh subsistem.

- `AUTO_THEME`
  Gagal karena `src/utils/systemThemeWatcher.js` hilang. `systemTheme.ts` dan theme
  provider sudah memiliki logika cache/parsing, jadi bagian yang hilang tampaknya
  hanya watcher OSC 11.
- `BG_SESSIONS`
  Gagal karena `src/cli/bg.js` hilang. Dispatch fast-path CLI di
  `src/entrypoints/cli.tsx` sudah terhubung.
- `BUDDY`
  Gagal karena `src/commands/buddy/index.js` hilang. Komponen UI buddy dan hook
  prompt-input terkait sudah ada.
- `BUILDING_CLAUDE_APPS`
  Gagal karena `src/claude-api/csharp/claude-api.md` hilang. Ini tampak seperti
  kekurangan asset/dokumen, bukan subsistem runtime yang hilang.
- `COMMIT_ATTRIBUTION`
  Gagal karena `src/utils/attributionHooks.js` hilang. Kode setup dan cache-clear
  sudah memanggil module hook tersebut.
- `FORK_SUBAGENT`
  Gagal karena `src/commands/fork/index.js` hilang. Slot command dan dukungan
  rendering pesannya sudah ada.
- `HISTORY_SNIP`
  Gagal karena `src/commands/force-snip.js` hilang. SnipTool di sekitarnya dan
  komentar query/message terkait sudah ada.
- `KAIROS_GITHUB_WEBHOOKS`
  Gagal karena `src/tools/SubscribePRTool/SubscribePRTool.js` hilang. Slot command
  dan sebagian message handling sudah ada.
- `KAIROS_PUSH_NOTIFICATION`
  Gagal karena `src/tools/PushNotificationTool/PushNotificationTool.js` hilang.
  Slot tool-nya sudah ada di `src/tools.ts`.
- `MCP_SKILLS`
  Gagal karena `src/skills/mcpSkills.js` hilang. `mcpSkillBuilders.ts` sudah ada
  khusus untuk mendukung layer registry yang hilang itu.
- `MEMORY_SHAPE_TELEMETRY`
  Gagal karena `src/memdir/memoryShapeTelemetry.js` hilang. Call site hook-nya
  sudah terpasang di `sessionFileAccessHooks.ts`.
- `OVERFLOW_TEST_TOOL`
  Gagal karena `src/tools/OverflowTestTool/OverflowTestTool.js` hilang. Ini tampak
  terisolasi dan hanya untuk pengujian.
- `RUN_SKILL_GENERATOR`
  Gagal karena `src/runSkillGenerator.js` hilang. Jalur registrasi bundled skill
  sudah mengharapkannya.
- `TEMPLATES`
  Gagal karena `src/cli/handlers/templateJobs.js` hilang. Fast-path CLI-nya sudah
  terhubung di `src/entrypoints/cli.tsx`.
- `TORCH`
  Gagal karena `src/commands/torch.js` hilang. Ini tampak hanya celah pada satu
  entry command.
- `TRANSCRIPT_CLASSIFIER`
  Hard failure pertama adalah file
  `src/utils/permissions/yolo-classifier-prompts/auto_mode_system_prompt.txt`
  yang hilang. Engine classifier, parser, dan plumbing settings-nya sudah ada,
  jadi prompt/asset yang hilang kemungkinan menjadi target rekonstruksi pertama.

## Flag Rusak dengan Wiring Parsial tetapi Celah Sedang

Flag-flag berikut memang punya cukup banyak kode pendukung di sekitarnya,
namun bagian yang hilang lebih besar daripada sekadar wrapper tunggal atau asset.

- `BYOC_ENVIRONMENT_RUNNER`
  File `src/environment-runner/main.js` hilang.
- `CONTEXT_COLLAPSE`
  File `src/tools/CtxInspectTool/CtxInspectTool.js` hilang.
- `COORDINATOR_MODE`
  File `src/coordinator/workerAgent.js` hilang.
- `DAEMON`
  File `src/daemon/workerRegistry.js` hilang.
- `DIRECT_CONNECT`
  File `src/server/parseConnectUrl.js` hilang.
- `EXPERIMENTAL_SKILL_SEARCH`
  File `src/services/skillSearch/localSearch.js` hilang.
- `MONITOR_TOOL`
  File `src/tools/MonitorTool/MonitorTool.js` hilang.
- `REACTIVE_COMPACT`
  File `src/services/compact/reactiveCompact.js` hilang.
- `REVIEW_ARTIFACT`
  File `src/hunter.js` hilang.
- `SELF_HOSTED_RUNNER`
  File `src/self-hosted-runner/main.js` hilang.
- `SSH_REMOTE`
  File `src/ssh/createSSHSession.js` hilang.
- `TERMINAL_PANEL`
  File `src/tools/TerminalCaptureTool/TerminalCaptureTool.js` hilang.
- `UDS_INBOX`
  File `src/utils/udsMessaging.js` hilang.
- `WEB_BROWSER_TOOL`
  File `src/tools/WebBrowserTool/WebBrowserTool.js` hilang.
- `WORKFLOW_SCRIPTS`
  Gagal pertama kali pada `src/commands/workflows/index.js`, tetapi masih ada
  celah lain: `tasks.ts` sudah mengharapkan `LocalWorkflowTask`, dan `tools.ts`
  mengharapkan implementasi `WorkflowTool` yang nyata, sementara pada snapshot ini
  baru ada `WorkflowTool/constants.ts`.

## Flag Rusak dengan Subsistem Besar yang Hilang

Inilah flag yang masih tampak mahal untuk dipulihkan karena import pertama yang
hilang hanyalah tepi yang terlihat dari subsistem yang lebih besar dan absen.

- `KAIROS`
  File `src/assistant/index.js` hilang, dan bersama itu banyak bagian stack assistant juga hilang.
- `KAIROS_DREAM`
  File `src/dream.js` hilang beserta perilaku dream-task terkait.
- `PROACTIVE`
  File `src/proactive/index.js` hilang beserta stack proactive task/tool terkait.

## Entry Point yang Berguna

- Logika build yang sadar feature flag:
  [scripts/build.ts](scripts/build.ts)
- Import command yang digate feature flag:
  [src/commands.ts](src/commands.ts)
- Import tool yang digate feature flag:
  [src/tools.ts](src/tools.ts)
- Import task yang digate feature flag:
  [src/tasks.ts](src/tasks.ts)
- Perilaku query yang digate feature flag:
  [src/query.ts](src/query.ts)
- Jalur entry CLI yang digate feature flag:
  [src/entrypoints/cli.tsx](src/entrypoints/cli.tsx)

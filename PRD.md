# PRD: Bugcrowd Agent

## Problem Statement

Bug bounty hunters dan penetration tester menghabiskan banyak waktu pada tugas-tugas repetitif: reconnaissance, scanning, fingerprinting, dan verifikasi manual. Tool otomatis yang ada (seperti nuclei, ffuf) hanya mencakup aspek tertentu dan tidak terintegrasi dalam satu alur yang cerdas. Hasilnya, banyak kerentanan yang terlewat karena keterbatasan waktu dan cakupan manual testing.

Peneliti membutuhkan agen cerdas yang bisa:
- Mengotomatiskan seluruh alur perburuan bug dari reconnaissance hingga report
- Menggunakan AI untuk analisis mendalam (beyond signature-based scanning)
- Beradaptasi dengan temuan selama sesi perburuan
- Terintegrasi langsung dengan Claude Code sebagai runtime AI

## Solution

Bugcrowd Agent adalah sistem hybrid yang terdiri dari:
1. **Skill Claude Code** — entry point berupa perintah `/hunt` yang menerima target dan parameter
2. **Agent Mandiri Python** — daemon orchestrator yang menjalankan 7 tahap perburuan bug
3. **Unix Socket + JSON-RPC** — protokol komunikasi antara Skill dan Agent

Agent berjalan sebagai daemon di latar, menggunakan tools keamanan open-source (subfinder, nuclei, ffuf, dll) yang diinstall otomatis. Deep analysis dilakukan dengan loop interaktif antara Agent dan Claude Code — Agent menemukan endpoint, Claude Code menganalisis potensi kerentanan.

Scope program diambil otomatis dari Bugcrowd API menggunakan token yang disimpan di environment variable.

## User Stories

1. Sebagai bug bounty hunter, saya ingin mengetik `/hunt https://target.com` dan agent langsung memulai reconnaissance, sehingga saya tidak perlu menjalankan 10 tool satu per satu.
2. Sebagai bug bounty hunter, saya ingin agent mengambil scope program dari Bugcrowd API, sehingga saya tidak perlu memasukkan scope manual.
3. Sebagai bug bounty hunter, saya ingin agent menjalankan subdomain enumeration secara otomatis, sehingga saya tidak perlu menggunakan subfinder manual.
4. Sebagai bug bounty hunter, saya ingin agent mendeteksi teknologi target (framework, server, CMS), sehingga saya bisa fokus pada eksploitasi.
5. Sebagai bug bounty hunter, saya ingin agent melakukan automated vulnerability scanning dengan nuclei, sehingga kerentanan umum tidak terlewat.
6. Sebagai bug bounty hunter, saya ingin agent melakukan fuzzing endpoint dengan ffuf, sehingga parameter tersembunyi terdeteksi.
7. Sebagai bug bounty hunter, saya ingin agent mengirimkan temuan yang membutuhkan analisis ke Claude Code, sehingga analisis dilakukan dengan pemahaman konteks penuh.
8. Sebagai bug bounty hunter, saya ingin agent menunggu instruksi dari Claude Code sebelum mengeksekusi langkah eksploitasi, sehingga saya tetap kontrol.
9. Sebagai bug bounty hunter, saya ingin agent melakukan IDOR testing dengan memanipulasi parameter ID, sehingga kerentanan akses tidak terlewat.
10. Sebagai bug bounty hunter, saya ingin agent menguji SSRF pada endpoint yang memproses URL eksternal, sehingga potensi server-side request forgery terdeteksi.
11. Sebagai bug bounty hunter, saya ingin agent menguji business logic flaws pada alur kritis aplikasi, sehingga kerentanan yang tidak terdeteksi scanner otomatis bisa ditemukan.
12. Sebagai bug bounty hunter, saya ingin agent menguji API endpoints (REST/GraphQL) secara spesifik, sehingga kerentanan API teridentifikasi.
13. Sebagai bug bounty hunter, saya ingin agent melakukan post-exploitation untuk memvalidasi dampak temuan, sehingga severity bisa diestimasi dengan benar.
14. Sebagai bug bounty hunter, saya ingin agent menghasilkan laporan Markdown siap-submit dengan PoC, sehingga saya tidak perlu menulis ulang temuan.
15. Sebagai bug bounty hunter, saya ingin agent menyimpan state sesi perburuan, sehingga saya bisa resume jika sesi terputus.
16. Sebagai bug bounty hunter, saya ingin agent membatasi semua pengujian hanya pada target in-scope, sehingga saya tidak melanggar aturan program.
17. Sebagai bug bounty hunter, saya ingin agent menginstall tools yang diperlukan secara otomatis, sehingga saya tidak perlu setup dependencies manual.
18. Sebagai bug bounty hunter, saya ingin agent memberikan progress report real-time selama perburuan, sehingga saya tahu tahap apa yang sedang berjalan.
19. Sebagai bug bounty hunter, saya ingin agent menangani rate limiting (HTTP 429) dengan backoff otomatis, sehingga perburuan tidak terblokir.
20. Sebagai bug bounty hunter, saya ingin agent menyimpan semua temuan di database lokal (SQLite), sehingga riwayat perburuan bisa direview kapan saja.
21. Sebagai bug bounty hunter, saya ingin agent mencatat learning/adaptif selama sesi, sehingga strategi berubah berdasarkan temuan sebelumnya.
22. Sebagai bug bounty hunter, saya ingin memilih format output (`--output json|markdown|pdf`), sehingga laporan sesuai kebutuhan.
23. Sebagai bug bounty hunter, saya ingin memulai perburuan dari tahap tertentu (`--stage recon|scan|deep`), sehingga tidak perlu mengulang tahap yang sudah selesai.
24. Sebagai bug bounty hunter, saya ingin mengatur tingkat agresivitas (`--aggressive light|normal|deep`), sehingga intensitas pengujian bisa disesuaikan.
25. Sebagai bug bounty hunter, saya ingin agent mendeteksi false positive dari hasil scanning, sehingga laporan hanya berisi temuan yang valid.

## Implementation Decisions

### Arsitektur Hybrid
Sistem terdiri dari tiga komponen: Skill TypeScript (entry point Claude Code), Agent Python (orchestrator daemon), dan MCP Server (v2+). Ketiganya berkomunikasi via Unix Socket dengan protokol JSON-RPC 2.0.

### Bahasa Pemrograman
- **Python** sebagai inti agent — semua logika perburuan, eksekusi tool, dan analisis
- **TypeScript** untuk skill wrapper — integrasi dengan Claude Code dan MCP server

### Komunikasi Skill-Agent
Unix Socket dengan protokol JSON-RPC 2.0. Agent berjalan sebagai daemon yang mulai saat panggilan `/hunt` pertama. Lifecycle hybrid: agent tetap hidup antar panggilan, dengan health check dan auto-restart jika mati.

### 7 Tahap Perburuan dengan Interface Seragam
Setiap tahap adalah modul independen dengan interface:
```
execute(context: HuntContext) → StageResult
```
Ini memungkinkan setiap tahap di-test dan dikembangkan secara independen. Orchestrator memanggil tahap secara berurutan.

### LLM Analysis Loop
Agent tidak memanggil Claude API langsung. Agent mengirim findings ke Skill via socket, Skill menampilkan ke user, Claude Code memberikan analisis, hasilnya dikirim balik ke agent untuk eksekusi. Agent sebagai recommendation engine, Claude Code sebagai decision maker.

### Scope Enforcement
Agent mengambil scope dari Bugcrowd API (via token) atau dari parameter `--scope`. Semua tool invocation melewati scope enforcer (allowlist-based, SAFE by default).

### Deep Modules
Modul-modul berikut dirancang sebagai deep module (interface sederhana, fungsionalitas kompleks):
1. **Unix Socket Server** — daemon listener JSON-RPC
2. **Scope Enforcer** — validasi target terhadap scope
3. **Bugcrowd API Client** — fetch program dan scope
4. **Orchestrator** — flow controller 7 tahap
5. **Stage Modules** (×7) — masing-masing tahap perburuan
6. **Tool Runner** — eksekusi dan parsing tool eksternal
7. **Session Manager** — state persistence dan resume
8. **Report Generator** — laporan Markdown/JSON
9. **Skill Handler** (TypeScript) — entry point Claude Code
10. **Tool Auto-Installer** — dependency management tools
11. **LLM Integration** — komunikasi agent ↔ Claude Code
12. **Learning/Adaptif Engine** — strategy adjustment lintas tahap
13. **Findings Database** — SQLite local untuk temuan

### Tool Installation
Tools keamanan diinstall otomatis via `go install`. Agent mengecek ketersediaan tools saat startup dan menginstall yang kurang.

## Testing Decisions

### Filosofi Testing
Test hanya external behavior — jangan test implementation details. Setiap modul di-test melalui interface publiknya. Test harus bisa berjalan di isolation (menggunakan mock untuk tool eksternal dan network).

### Modul yang Akan Di-test (Semua Modul)

| Modul | Tipe Test | Approach |
|---|---|---|
| Unix Socket Server | Unit + Integration | Test start/stop, kirim request JSON-RPC, verifikasi response |
| Scope Enforcer | Unit | Test allowlist, denylist, edge cases (wildcard, subdomain) |
| Bugcrowd API Client | Unit (mocked) | Mock HTTP responses, test fetch program, parse scope |
| Orchestrator | Integration | Test flow 7 tahap dengan mocked stages |
| Stage Modules (×7) | Unit + Integration | Test setiap stage dengan mock context, verifikasi output |
| Tool Runner | Unit (mocked) | Mock subprocess, test parsing output, error handling |
| Session Manager | Unit | Test save/load/resume session state |
| Report Generator | Unit | Test generate report markdown, JSON |
| Skill Handler | Integration | Test parameter parsing, socket connection |
| Tool Auto-Installer | Unit (mocked) | Test check deps, install flow |
| LLM Integration | Integration | Test komunikasi agent ↔ Skill via socket |
| Learning/Adaptif Engine | Unit | Test strategy adjustment berdasarkan findings |
| Findings Database | Integration | Test SQLite CRUD, query by session/target |

### Test Tooling
- Python: pytest + pytest-mock
- TypeScript: vitest
- Integration test: test harness yang menjalankan agent + skill secara end-to-end

## Out of Scope

- **Auto-submit laporan ke Bugcrowd** — user tetap review dan submit manual. Safety first.
- **MCP Server (v2+)** — akan dibangun setelah foundation dan tahap inti selesai.
- **Web3/smart contract auditing (v2)** — membutuhkan tools khusus (slither, echidna) yang kompleks.
- **Mobile app penetration testing (v2)** — APK/iPA analysis membutuhkan toolchain berbeda.
- **UI/Dashboard web** — semua interaksi via Claude Code CLI.
- **Integrasi dengan platform selain Bugcrowd** (HackerOne, Intigriti) — v2+.
- **Collaboration features** — sharing temuan antar user.
- **Scheduled/automated recurring hunts** — hanya on-demand via `/hunt`.

## Further Notes

### Alur Kerja Umum

```
/hunt https://target.com --type web --aggressive normal
  ↓
Skill parsing parameter → kirim via Unix socket ke Agent
  ↓
Agent cek tools → install jika kurang → mulai daemon
  ↓
Tahap 1: Reconnaissance → subdomain, tech, endpoints
Tahap 2: Mapping & Auth → scope, parameter, login
Tahap 3: Automated Scanning → nuclei, ffuf, sqlmap
Tahap 3: hasil → kirim ke Claude Code untuk validasi
Tahap 4: Deep Analysis → IDOR, SSRF, logic flaws
Tahap 5: Platform-Specific → API testing
Tahap 6: Post-Exploitation → validasi dampak
Tahap 7: Report → generate markdown + JSON
  ↓
Laporan siap: /tmp/bugcrowd-agent/reports/<timestamp>/
```

### Environment Variables

| Variable | Required | Deskripsi |
|---|---|---|
| `BUGCROWD_TOKEN` | Optional | Token API Bugcrowd untuk auto-fetch scope |
| `BUGCROWD_AGENT_DIR` | Optional | Direktori kerja agent (default: /tmp/bugcrowd-agent) |

### Parameter Perintah `/hunt`

```
/hunt <target> [--type web|api] [--scope "domain1,domain2"] [--stage all|recon|scan|deep] [--aggressive light|normal|deep] [--output markdown|json|pdf] [--resume <path>] [--program "Program Name"]
```

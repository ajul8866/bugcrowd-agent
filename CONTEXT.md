# Bugcrowd Agent — Ubiquitous Language

## Domain

Bugcrowd Agent adalah sistem perburuan bug berbasis AI yang terintegrasi dengan Claude Code. Targetnya mencakup web application, API security, mobile app, dan smart contract/Web3 auditing.

## Core Concepts

| Term | Definition |
|---|---|
| **Bugcrowd Agent** | Sistem hybrid perburuan bug yang terdiri dari Skill Claude Code (entry point) dan Agent Mandiri Python (orchestrator). |
| **Skill** | Entry point Claude Code yang dipanggil user dengan `/hunt <target>`. Menjembatani user ke agent mandiri. |
| **Agent Mandiri (Orchestrator)** | Inti logika perburuan bug, ditulis dalam Python. Mengelola seluruh alur perburuan. |
| **Wrapper** | Lapisan TypeScript yang menghubungkan Skill ke Agent Python dan menyediakan integrasi MCP Server (v2+). |

## Hunt Flow (v1 — 7 Tahap)

```
1. Reconnaissance
   ↓
2. Mapping & Authentication Setup
   ↓
3. Automated Scanning
   ↓
4. Deep Analysis (Business Logic + LLM-Powered)
   ↓
5. Platform-Specific Testing (Mobile / API / Web3)
   ↓
6. Post-Exploitation
   ↓
7. Verification & Report Generation
```

Setiap tahap juga memiliki lapisan **Learning/Adaptif** yang memungkinkan agen menyesuaikan strategi berdasarkan temuan dari tahap sebelumnya.

### Detail Tahap

| Tahap | Deskripsi | Tools |
|---|---|---|
| **1. Reconnaissance** | Subdomain enumeration, tech fingerprinting, endpoint discovery | subfinder, httpx, whatweb, waybackurls |
| **2. Mapping & Auth** | Scope analysis, parameter discovery, login handling, session management | katana, gospider, paramspider |
| **3. Automated Scanning** | Vulnerability scanning massal, fuzzing | nuclei, nikto, sqlmap, ffuf, wfuzz |
| **4. Deep Analysis** | LLM-powered analysis, IDOR, SSRF, logic flaws, auth bypass, race conditions | Agent AI + tools |
| **5. Platform-Specific** | Mobile (APK/iPA analysis), API (GraphQL, REST), Web3 (smart contract) | MobSF, graphql-introspection, slither |
| **6. Post-Exploitation** | Eksploitasi penuh untuk validasi dampak, privilege escalation, pivot | Metasploit, custom exploits |
| **7. Verification & Report** | False positive elimination, PoC generation, report writing | — |

**Learning/Adaptif** adalah lapisan lintas tahap yang merekam temuan dan menyesuaikan pendekatan secara real-time selama sesi perburuan.

## Communication Protocol

Skill (TypeScript) dan Agent (Python) berkomunikasi via **Unix Socket** dengan protokol **JSON-RPC**.

### Lifecycle (Hybrid)

```
Panggilan /hunt pertama:
  Skill → spawn agent (python3 agent/main.py --daemon)
       → agent buka socket di /tmp/bugcrowd-agent.sock
       → agent tunggu perintah
       → skill kirim request via socket
       → agent proses, return response
       → agent tetap hidup (daemon)

Panggilan /hunt berikutnya:
  Skill → cek /tmp/bugcrowd-agent.sock
       → health check
       → jika hidup: kirim request langsung
       → jika mati: restart agent
```

### Protocol

Request/response via **JSON-RPC 2.0** over Unix socket:

```json
// Request
{"jsonrpc": "2.0", "id": 1, "method": "start_hunt", "params": {"target": "https://x.com", "type": "web"}}

// Response (streaming — one JSON line per event)
{"jsonrpc": "2.0", "id": 1, "result": {"status": "running", "stage": "reconnaissance", "progress": 0.1}}
{"jsonrpc": "2.0", "id": 1, "result": {"status": "finding", "type": "subdomain", "data": {"host": "api.x.com"}}}
{"jsonrpc": "2.0", "id": 1, "result": {"status": "needs_analysis", "data": {"endpoint": "/api/users", "method": "GET", "response": "..."}}}
{"jsonrpc": "2.0", "id": 1, "result": {"status": "complete", "report_path": "/tmp/bugcrowd-agent/report_123.md"}}
```

### LLM Analysis Loop (Agent ↔ Claude Code)

Agent tidak memanggil Claude API langsung. Sebaliknya, agent mengirim findings ke Skill, yang kemudian meminta analisis dari Claude Code (sesi yang sedang berjalan).

```
Agent → butuh analisis → kirim ke Skill via socket
  → Skill tampilkan ke user: "Ditemukan endpoint X. Analisis untuk IDOR?"
  → User/Claude Code memberikan instruksi
  → Skill forward instruksi ke agent
  → Agent eksekusi, kirim hasil → Skill tampilkan
```

Ini membuat agent sebagai **recommendation engine** dan Claude Code sebagai **decision maker**.

### Cleanup

- Socket file: `/tmp/bugcrowd-agent.sock`
- Agent PID disimpan di `/tmp/bugcrowd-agent.pid`
- Cleanup otomatis saat Claude Code sesi berakhir (via exit hook)
- Force cleanup: `kill $(cat /tmp/bugcrowd-agent.pid) && rm /tmp/bugcrowd-agent.sock /tmp/bugcrowd-agent.pid`

## Architecture (v1)

```
┌──────────────────────────────────────────────────────────┐
│                    Claude Code Session                    │
│                                                          │
│  User → /hunt <target> → Skill (TypeScript)              │
│                              │                           │
│                              │ Unix Socket (JSON-RPC)     │
│                              ▼                           │
│                      Agent Python (daemon)               │
│                         ┌──────────────┐                │
│                         │ Orchestrator  │                │
│                         │ (7 tahap flow)│                │
│                         └───────┬──────┘                │
│                                 │                        │
│                   ┌─────────────┼─────────────┐          │
│                   ↓             ↓             ↓          │
│              Tools Security  LLM Analysis  Report Gen   │
│             (nuclei, ffuf,  (Claude API)  (POC+PDF)    │
│              sqlmap, dll)                               │
└──────────────────────────────────────────────────────────┘
```

## Technology Stack

| Komponen | Bahasa | Peran |
|---|---|---|
| Skill | TypeScript | Entry point Claude Code |
| Agent Mandiri | Python | Orchestrator perburuan bug (7 tahap) + daemon |
| Komunikasi | Unix Socket + JSON-RPC | Skill ↔ Agent |
| MCP Server | TypeScript | Tools kustom (v2+) |

## Bugcrowd API Integration

Agent dapat mengambil scope program secara otomatis dari Bugcrowd API.

### Autentikasi

```
BUGCROWD_TOKEN=<username>:<api_key>  # disimpan di .env
```

### Alur

```
/hunt --program "Nike VDP"
  ↓
Agent → GET /programs?filter[name]=Nike VDP → program ID + details
  ↓
Parse scope: in-scope domains, out-of-scope, endpoints
  ↓
Init session dengan scope enforcement aktif
  ↓
Mulai 7 tahap hunt
```

### Endpoint Bugcrowd API

- `GET /programs` — daftar/cari program
- `GET /programs/{id}` — detail program termasuk scope
- `GET /programs/{id}/targets` — target spesifik

## Cross-Cutting Concerns

- **Learning/Adaptif**: Mencatat findings, menyesuaikan strategi, menghindari重复 pengujian
- **Session Management**: Handle login, cookies, tokens across all stages
- **Scope Enforcement**: Menghormati scope program bug bounty via Bugcrowd API atau manual --scope
- **Safety**: Semua tool invocation melewati scope_enforcer.py (allowlist check; SAFE by default)

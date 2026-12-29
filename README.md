# Jono Browser (`v0.2.5-beta`)

**The Lightweight Application Testing Browser with Advanced Privacy Protection.**  
*Lightweight by Architecture. Private by Design. Built for Developers.*

> **Status Rilis (`Beta Testing`):** Pilar **Lightweight Application Testing Browser** berstatus **PASS**. Pilar **Advanced Private Browsing** berstatus **PARTIAL PASS** (isolasi sesi, InPrivate, cleanup & crash recovery, redaksi log, Tracking Prevention, HTTP Proxy, SOCKS5 DNS, dan no-direct-fallback **PASS**; uji interaktif Windows Hello & HTTPS trusted-CA `CONNECT` **PARTIAL PASS**; live Tor daemon **NOT TESTED**; spoofing fingerprint JS **DOCUMENTED LIMITATION**).

Browser native Windows berbasis **Rust + Win32 API + Microsoft Edge WebView2 Runtime** (tanpa Electron maupun Chromium bundle) dengan dua pilar utama:

1. **Lightweight Application Testing Browser** — Metadata-first tab architecture, Real WebView Unload & On-Demand Restoration, `ResourceScheduler`, `MemoryBudgetController`, `PredictiveLifecycleEngine`, endpoint CDP loopback (`127.0.0.1`), dan `AutomationLease` untuk integrasi **AEGIS**.
2. **Advanced Private Browsing (`--private` / `Ctrl+Shift+N`)** — `PrivateSessionManager` terisolasi, WebView2 InPrivate controller, identitas visual khusus (**Private Mode Visual Identity**: badge `PRIVATE BROWSING`, indikator `PRIVATE` pada address bar, ikon `🛡` pada tab, dan identitas konsisten pada multi-window), `ClearBrowsingData` & penghapusan direktori `_private_*` dengan startup crash recovery, non-persisten history & downloads, redaksi URL privat di log, Tracking Prevention (`Basic`/`Balanced`/`Strict`), konfigurasi Proxy (`Direct`/`HTTP`/`HTTPS`/`SOCKS5`/`TorSocks5`) tanpa fallback diam-diam ke Direct, serta opsi penguncian Windows Hello (`IUserConsentVerifierInterop`).

## Tampilan Jono Browser

| Normal Browsing | Private Browsing |
| --- | --- |
| ![Normal Browsing](Jono-Browser.png) | ![Private Browsing](Jono-Browser-Private.png) |
| Tampilan standar Jono Browser. | Tampilan privat dengan identitas visual ungu & badge `PRIVATE`. |

- **Stack**: Rust (stable) + Win32 API native + Microsoft Edge WebView2 Runtime (`x86_64`).
- **Ukuran binary aktual (`v0.2.5-beta`)**: `jono.exe` `1.216.512` bytes (SHA-256: `55299F91ACEDCB424FE23C8FD19CA6C7E75B9748B58DAFFB2523F40F730C952A`) + `WebView2Loader.dll` ~`157,1 KB`.
- **Paket distribusi (`jono-v0.2.5-beta.zip`)**: `669.586` bytes (~`654 KB`, SHA-256: `6E59F29C9D1CEDAF1516146CA4E7A5F91DB3EEB040773BAD7FC514939326BAE9`) berisi tepat 4 file (`jono.exe`, `WebView2Loader.dll`, `jono.json`, `README.md`).
- **CDP endpoint**: `127.0.0.1` saja (tidak pernah `0.0.0.0`), dengan validasi `Host`/`Origin`.
- **Profil terisolasi**: `--profile <nama>` → folder `user-data/<nama>` (dilindungi named mutex per profil).

## Download

**Jono Browser v0.2.5-beta — Windows x64 (`Beta Testing`)**

[Unduh Jono Browser v0.2.5-beta](https://github.com/karyono7528/jono-browser-downloads/releases/tag/v0.2.5-beta)

Lihat [seluruh versi Jono Browser](https://github.com/karyono7528/jono-browser-downloads/releases).

### Tiga Kualifikasi Eksternal yang Masih Terbuka (Syarat Full GA)
1. **Windows Hello Interactive Qualification (`NOT TESTED`):** Uji biometrik/PIN pengguna langsung.
2. **HTTPS Proxy Trusted-CA `CONNECT` (`NOT TESTED`):** Uji pada Windows Sandbox / VM terisolasi.
3. **Tor Live Circuit & Exit IP (`NOT TESTED`):** Uji dengan daemon `tor.exe` eksternal nyata.

## Prasyarat Runtime & Build

- **OS**: Windows 10 / Windows 11 (`x86_64`).
- **Runtime Wajib**: [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (terpasang standar pada Windows 11; tersedia melalui installer resmi Microsoft pada Windows 10).
- **Dependensi Lokal**: `WebView2Loader.dll` (arsitektur x64 dari `webview2-com-sys`) wajib berada pada folder yang sama dengan `jono.exe` (sudah disertakan di paket ZIP rilis).
- **Untuk Build dari Source**: Rust stable (`x86_64-pc-windows-gnu` atau `-msvc`) + `windres` (MinGW/bin pada target GNU).

## Build

```powershell
cd browser
cargo build --release
# hasil: target\release\jono.exe + target\release\WebView2Loader.dll
```

## Uji

| Skrip | Menguji |
| --- | --- |
| `cargo test --release` | 95 unit test: profil & path traversal, mutex, bookmark JSON atomik, favicon, SHA1/base64, handshake WS, Host/Origin & smuggling, `memory::collect`, scheduler, fast restore, predictive lifecycle, DPAPI gateway guard, privacy & Tor/proxy/lock, serta Automation Lease |
| `node cdp_smoke.mjs [port]` | Endpoint CDP: `/json`, `/json/version`, WS + 5 method CDP wajib |
| `node verify_error_page.mjs` | Halaman kesalahan: navigasi gagal → halaman darurat tanpa crash |

## Rilis (`v0.2.4`)

```powershell
powershell -NoProfile -File scripts\make_release_browser.ps1 -Version 0.2.4   # dari root repo
# hasil: dist\jono-v0.2.4.zip — tepat 4 file:
# jono.exe, WebView2Loader.dll, jono.json, README.md
```

Skrip memverifikasi keberadaan `jono.exe`, `WebView2Loader.dll`, `jono.json`, dan
`README.md`, mengemas hanya 4 file tersebut (bebas artefak Cargo seperti `build/`,
`examples/`, `incremental/`, `jono.d`), lalu mengekstrak ke `dist\_verify` untuk
menguji `--version`, startup, probe CDP `/json`, dan `cdp_smoke.mjs`. Folder
`logs/` dan `user-data/` dibuat otomatis saat runtime, bukan di dalam zip.

## Pemakaian

```powershell
.\jono.exe                                   # pakai jono.json
.\jono.exe --url http://localhost:3000       # URL awal lain
.\jono.exe --profile login-test              # profil terisolasi baru
.\jono.exe --devtools-port 9333 --no-cdp     # tanpa endpoint CDP
.\jono.exe --version                         # tampilkan versi (Jono Browser 0.2.4)
.\jono.exe --help                            # bantuan
```

### Opsi CLI

| Opsi | Arti |
| --- | --- |
| `--url <URL>` | URL awal yang dibuka (menggantikan `home_url` config) |
| `--profile <NAMA>` | Nama profil isolasi (`[a-zA-Z0-9_-]`, folder `user-data/<NAMA>`) |
| `--config <PATH>` | Jalur file config `jono.json` |
| `--devtools-port <PORT>` | Port endpoint CDP di `127.0.0.1` |
| `--no-cdp` | Nonaktifkan endpoint CDP |
| `--help`, `-h` | Tampilkan bantuan |
| `--version`, `-V` | Tampilkan versi aplikasi (`Jono Browser 0.2.4`) |

Argumen tak dikenal atau nama profil tidak valid → keluar dengan kode non-zero.

## Config (`jono.json`)

```json
{
  "home_url": "about:blank",
  "devtools_port": 9223,
  "window_size": { "width": 1280, "height": 800 },
  "default_profile": "default",
  "doh": {
    "enabled": true,
    "server": "https://1.1.1.1/dns-query"
  }
}
```

Opsi lanjutan opsional pada `jono.json` (`#[serde(default)]`):
- `memory_poll_secs`: interval polling memori otomatis dalam detik (`0` = nonaktif, hanya saat diminta via `/json/memory`).
- `idle_sleep_secs`: detik idle sebelum tab latar belakang non-proteksi di-suspend otomatis (`0` = default, hanya suspensi adaptif saat tekanan memori tinggi).
- `engine_args`: argumen tambahan opsional untuk WebView2 (`AdditionalBrowserArguments`).

Prioritas: **argumen CLI > file config > nilai bawaan**. File hilang atau JSON rusak
→ memakai nilai bawaan + mencatat peringatan di log.

Default port CDP adalah **9223**; bila port bentrok, aplikasi otomatis mencoba `port..=port+10` dan mencatat pilihan akhirnya di log. Konfigurasi `doh` meneruskan flag Chromium ke WebView2 dengan fallback otomatis tanpa DoH jika inisialisasi environment gagal.

## Endpoint CDP & Kontrol Lokal (`127.0.0.1`)

Saat berjalan (tanpa `--no-cdp`), seluruh endpoint hanya bind ke `127.0.0.1` dengan validasi header `Host` dan `Origin`:

- `GET http://127.0.0.1:<port>/json` — target CDP aktif (`id: "JONO1"`).
- `GET http://127.0.0.1:<port>/json/version` — versi browser (`JonoBrowser/0.2.5-beta`).
- `GET http://127.0.0.1:<port>/json/memory` — telemetri memori seluruh pohon proses (`host`, `browser`, `renderer`, `gpu`, `utility` Private Bytes/Working Set, jumlah proses, serta `system_memory_load_pct` & `system_avail_phys_bytes`).
- `ws://127.0.0.1:<port>/devtools/page/JONO1` — WebSocket CDP.

**Keterbatasan CDP (`v0.2.4`)**: CDP Jono Browser bersifat **single-active-tab** (`JONO1` meneruskan perintah ke tab yang sedang aktif; `/json/list` tidak tersedia / `404`). Untuk menjalankan otomasi beberapa sesi secara paralel tanpa saling mengganggu, jalankan instans `jono.exe` terpisah dengan `--profile <nama>` dan `--devtools-port <port>` berbeda.

Method CDP yang dijamin:

| Method | Fungsi |
| --- | --- |
| `Runtime.evaluate` | Jalankan JavaScript di halaman |
| `Page.captureScreenshot` | Tangkapan layar (base64 PNG) |
| `Network.enable` | Aktifkan domain Network |
| `DOM.getDocument` | Ambil pohon DOM |
| `Page.navigate` | Navigasi ke URL |

Smoke test cepat (Node 22+, tanpa dependensi):

```powershell
node cdp_smoke.mjs 9223
```

## Automation Lease

AEGIS melindungi tab yang sedang diautomasi agar tidak di-suspend oleh manajemen memori melalui endpoint HTTP lokal:

- `POST http://127.0.0.1:<port>/json/lease/acquire`
  - Body JSON: `{ "session_id": "<id>", "tab_id": <opsional>, "ttl_secs": <opsional> }`
  - Mengembalikan `{ tab_id, session_id, lease_id, created_at, expires_at, released }` dengan token CSPRNG 128-bit (`lease-<32 hex>`).
- `POST http://127.0.0.1:<port>/json/lease/renew`
  - Body JSON: `{ "lease_id": "<lease_id>", "session_id": "<id>", "ttl_secs": <opsional> }`
- `POST http://127.0.0.1:<port>/json/lease/release`
  - Body JSON: `{ "lease_id": "<lease_id>", "session_id": "<opsional>" }` (idempoten).

## Pintasan Keyboard

| Tombol | Aksi |
| --- | --- |
| `F12` | Buka / toggle DevTools WebView2 |
| `Ctrl+L` | Fokus ke bilah URL |
| `Ctrl+T` | Buka tab baru (halaman start + fokus bilah URL) |
| `Ctrl+W` | Tutup tab aktif (atau reset ke halaman start jika hanya 1 tab) |
| `Ctrl+Tab` | Pindah ke tab berikutnya |
| `Ctrl+Shift+Tab` | Pindah ke tab sebelumnya |
| `Ctrl+D` | Tambah halaman aktif ke bookmark profil |
| `Ctrl+Shift+O` | Buka menu Bookmarks |
| `Enter` (di bilah URL) | Navigasi |

## Log & Profil Isolasi

- **Log**: `logs/jono.log` — format JSON Lines (`ts`, `level`, `event`, `msg`), rotasi harian (`jono-YYYY-MM-DD.log`), dengan redaksi otomatis nilai sensitif (`password`, `token`, `cookie`, dsb.).
- **Profil isolasi**: `user-data/<nama>` di samping executable (cookies, localStorage, cache, dan `bookmarks.json` terpisah per profil, dilindungi named mutex agar satu profil tidak dibuka bersamaan oleh dua instans).

## Bookmark & Favicon per Tab

- **Bookmark**: Tekan `Ctrl+D` (atau klik tombol `☆` → **Tambah halaman ini**) untuk menyimpan URL & judul tab aktif ke `user-data/<nama>/bookmarks.json` (JSON atomik, dedupe URL, tanpa SQLite).
- **Favicon**: Menampilkan favicon `16×16` (`.ico`/`.png` via `http`/`https` atau `data:image/...;base64,...`) di sebelah kiri judul tab dengan fallback ikon globe GDI default.

## Struktur Kode

| Modul | Tanggung jawab |
| --- | --- |
| `src/main.rs` | Orkestrasi: CLI → config → profil & lock → log → CDP → jendela → message loop |
| `src/window.rs` | Jendela Win32 DPI-aware: tab bar modern, toolbar flat, address bar pill, status bar, DevTools docking, pintasan |
| `src/webview.rs` | Environment + controller WebView2 bersama, multi-tab, `TrySuspend`/Resume, Automation Lease, event navigasi & judul tab |
| `src/memory.rs` | Telemetri memori per jenis proses (`host`, `browser`, `renderer`, `gpu`, `utility`) + `GlobalMemoryStatusEx` |
| `src/favicon.rs` | Ekstraksi favicon (`data:` base64 & WinHTTP), decode `.ico`/`.png` ke `HICON` 16×16, cache per origin |
| `src/bookmark.rs` | Bookmark per profil di `user-data/<nama>/bookmarks.json` (JSON atomik, dedupe URL) |
| `src/config.rs` | `jono.json`, parser argumen CLI, sanitasi profil & named mutex |
| `src/devtools.rs` | Jembatan CDP & endpoint kontrol lokal `127.0.0.1` (HTTP + WebSocket, validasi Host/Origin) |
| `src/logging.rs` | JSON Lines log, rotasi harian, redaksi nilai sensitif |


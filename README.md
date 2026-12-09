# FiveLight

**FiveLight** is a GTA V Legacy multiplayer platform: a modern desktop launcher, a hardened ASP.NET Core backend, and a lightweight RAGECOOP-derived C# game client/server. It ships free-to-play public servers (city driving, drift, racing), sign-in based access, verified updates, and private 30-day rentals paid via PayPal.

> **Status: Beta.** Everything below is real and tested, but the project is still in beta. It requires GTA V Legacy build `1.0.3889.0`, and distribution of bundled third-party components (e.g. ScriptHookV) still needs permission / a proper install flow. See [Important notices](#important-notices).

---

## Features

### Launcher (Avalonia UI, Windows)
- **Onboarding to Settings, fully skinned dark UI with theming and reduced-motion support.
- **Server browser** with live status, filtering and favorites.
- **News & updates** feed from the backend.
- **Repair Center / Diagnostics** — validates your GTA install, checks file integrity against the signed package, and repairs with backups and rollback.
- **Key entry & account page** for access keys and Google/Discord sign-in.
- **Launch pipeline** — validates the game directory, deploys missing/outdated client files transactionally, then starts GTA with a server join handoff (single-use launch intent, stale-file rejection).
- **Taskbar/app icon and BETA build labeling** in the launcher UI.

### Sign-in & account (backend)
- **Google and Discord OAuth sign-in** (verified identity, stable subject → persistent user ID).
- **New login replaces the active session** — old refresh tokens and previous-PC sessions are revoked; sensitive actions are bound to the current session generation.
- **Device-bound 24-hour access receipts** (DPAPI-encrypted locally) for the ad-based access flow.

### Access key system
- **Linkvertise completion → one-time `NL-XXXX-XXXX-XXXX-XXXX` key**, minted idempotently (one key per lead ID), stored only as SHA-256 hashes server-side.
- **Server-verified validation** (`/access/validate`) on every launch; the local gate fails closed when offline/unknown.
- **Replay/device protection** — a claimed session cannot be harvested by another device; a used/expired key is never surfaced again.

### Verified updates & distribution
- **Sealed, encrypted `.flpkg` client packages** built by the packager, verified file-by-file (SHA-256) at install time.
- **ECDSA P-256 release signatures** — the backend verifies the publisher signature before activating a release; the launcher verifies it again before replacing files.
- **Protected downloads** — release packages require sign-in and an active 24-hour access receipt; SHA-256 + signature checked before replacement.

### Gameplay (public free servers)
- **City mode** — social spawn, free vehicles, repair bay and five route contracts (courier/express/tour/taxi/shuttle).
- **Drift mode** — local drift combo and banking, plus timed sprint/reverse/slalom/endurance challenges.
- **Racing mode** — rotating venues and directions, equal vehicles, countdowns, ordered checkpoint validation, session records, top-three podium and a capped finish window.
- **Server-authoritative rules** — the server validates checkpoint order and timing; client-side action abuse is mitigated server-side.
- **Account-ticket admission** — public servers require a short-lived, single-use, session-bound ticket issued by the backend, and re-check the session every 15 seconds.
- **Resource trust** — server-supplied resources are verified against a pinned publisher signature before any assembly is loaded.


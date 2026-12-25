# FiveLight

**FiveLight** is a community multiplayer platform for GTA V Legacy: a modern Windows launcher, a hardened ASP.NET Core backend, and a lightweight RAGECOOP-derived C# game client/server. It ships free-to-play public servers (city driving, drift, racing), sign-in based access, verified updates, and private 30-day rentals paid via PayPal.

**Current release:** v1.0.0 — live at [fivelight.onajlikezz.xyz](https://fivelight.onajlikezz.xyz), requires GTA V **Legacy** build `1.0.3889.0`.

---

## Features

### Launcher (Avalonia UI, Windows)
- Full onboarding → Settings flow with a skinned dark UI, accent theming and reduced-motion support.
- **Server browser** with live status, search, region filters, favorites, sorting and ping.
- **Server detail panel** — one click on a server shows description, tags, region, ping and capacity before you join.
- **Quick rejoin** — the last servers you played appear on Home for one-click rejoin.
- **Playtime & session stats** — weekly and all-time totals tracked per server, shown on Home.
- **Discord Rich Presence** — optional "Playing on \<server\>" status on your Discord profile (toggle in Settings).
- **News & updates** feed from the backend.
- **Repair Center / Diagnostics** — validates your GTA install, checks file integrity against the signed package, and repairs with backups and rollback.
- **Launch pipeline** — validates the game directory, deploys missing/outdated client files transactionally, then starts GTA with a server-join handoff (single-use launch intent, stale-file rejection).
- **Access window countdown** on Home, plus an expiry warning toast when your 24-hour access is about to run out.
- **Cloud settings sync** — preferences (theme, behavior, presence, etc.) back up to your account and restore automatically on a new PC.
- **Opt-in crash reporting** — unhandled launcher errors are logged locally and, with consent, uploaded to the bug-report endpoint.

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

### Private rentals (paid)
- **PayPal checkout** — amount/currency/merchant/order ID are validated; webhooks are signature-verified and idempotent; refunds/reversals revoke access.
- **Plans** — Friends (7 players), Squad (12), Crew (20); 30 days; manual renewal; total includes the owner.
- **Owner controls** — weather, hour, laps, vehicle preset, contact and race-start settings (updated live).
- **Invites & membership** — owner-invited friends join via single-use tickets; the owner can manage members and revoke invites.
- **Capacity guard** — one unpaid reservation per account; failed checkout creation releases only unpublished reservations; orphan slots are reclaimed by the reconciler.

### Installer & safety
- **Per-user MSI installer** (WiX) — no admin required, clean uninstall, `fivelight://` deep-link protocol.
- **Installation engine** — plan, stage, hash-verify, backup, journal, atomic commit and crash recovery with rollback.
- **Backups** — protected database/release backups on the server with checksums.

---


## Building

Prerequisites: **.NET SDK 10** (backend/launcher/services/core), .NET 8 (gameplay server), Python (installer authoring), and WiX 4 (restored automatically by `build-modern-installer.ps1`).



## Tests

320 automated tests across Core, Services, Installation, Backend and Gameplay, covering auth/session replacement, access-key lifecycle, release signature verification, payment capture/refund/recovery, rental policy, manifest/path-traversal validation, deployment transactions and gameplay rules. Passing unit tests do not replace a live GTA playtest.

## Deployment

The backend is published self-contained for `linux-x64`; the game servers run as hardened systemd services with account-ticket admission enabled.

## Security model (highlights)

- Secrets never live in the repository; production config is an `0600` root-owned env file, and staging examples contain placeholders only.
- Passwords/tokens/keys are stored hashed (SHA-256) or DPAPI-protected; keys are never returned after minting.
- Internal game admission endpoints require a shared secret and are rate-limited; public endpoints rate-limit sensitive actions.
- Downloads are signed and content-addressed; the client verifies resource publisher signatures before executing any downloaded code.
- The installation engine is transactional with journaled crash recovery.

## Important notices

- **Requires GTA V Legacy build `1.0.3889.0`.** Other builds/editions are not yet supported and are rejected by the launcher.
- **This is a RAGECOOP-derived C# stack, not FiveM/FXServer.** FiveM resources are not compatible.
- **Third-party redistribution** — bundled files such as ScriptHookV are subject to their authors' redistribution terms. Confirm permissions (or switch to official dependency installs) before public distribution.
- **The installer is currently unsigned** (Authenticode). Expect SmartScreen warnings until a publisher certificate is added.

## License

See `LICENSE` (and the per-component notices inside the payload manifest) for the exact terms. The bundled game-hook stack carries its own licenses; review them before redistribution.

---

For support and updates, join the [FiveLight Discord](https://discord.gg/sVqXBp4Zr).

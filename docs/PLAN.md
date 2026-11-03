# De-Enshitify Everything — Project Plan

A self-hosted network layer for your own devices that:

1. **Routes your traffic through a server you control** (WireGuard VPN + your own DNS).
2. **Intercepts a hand-picked list of websites** (TLS terminated with a private CA you install on your devices) and serves them back with **sideloaded code** — injected JS/CSS, stripped elements, rewritten API responses — that removes the ads, dark patterns, engagement traps and "features" that make them bad.
3. **Gives every device the same view of your services** (NAS/Samba, media server, home automation…) with stable names, trusted certificates and auto-connect, whether you are on the couch or on a train.
4. **Builds one unified, searchable contact list** out of every platform's friends/followers/contacts (phone, Google, Facebook, Instagram, LinkedIn, X, Discord, Mastodon, email…), de-duplicated into real people, and syncs it back to every device's native Contacts app.

The guiding idea: *the VPN and DNS are plumbing; the product is a central, versioned catalogue of "mods", "services" and "people" that is applied uniformly to every device you own, without per-device browser extensions.*

The work is organised as two tracks that start independently and converge:

- **Track A — Unified contacts (start here).** Small, self-contained, immediately useful. Begins with official data exports and APIs, needs no server beyond a laptop, and later gains a second input: the proxy from Track B passively harvesting friends-list API responses as you browse.
- **Track B — Network layer.** VPN, DNS steering, intercepting proxy, mods, services. Delivers the contact list to devices (CardDAV over the VPN) and feeds it (harvester mods).

---

## 0. Scope, non-goals and honest caveats

**In scope**
- Your own devices, your own traffic, your own server. Everything here is a consent-based MITM of yourself.
- Your own social graph: the people *you* are connected to, pulled from exports, official APIs, and pages you yourself load. Data about them is stored locally only.
- Browsers on every platform (desktop Chrome/Firefox/Safari/Edge, iOS Safari, Android Chrome/Firefox) and anything else that trusts a user-installed root CA.
- LAN services reachable and auto-mounted from anywhere via the VPN.

**Out of scope / won't fully work**
- **Native mobile apps with certificate pinning** (YouTube, Instagram, TikTok, banking apps). Android 7+ apps also ignore user-installed CAs unless the app opts in. Strategy: use the web/PWA version of those services through the proxy, or redirect to a self-hosted frontend (see §9). Patching APKs (ReVanced-style) is a separate project.
- Rewriting content that is end-to-end encrypted inside the app layer, or served over protocols we don't terminate (we block QUIC so browsers fall back to TCP; see §4.4).
- Anything you don't put on the allow-list. **Interception is opt-in per hostname, never "everything".** This keeps banking, health, work SSO etc. untouched and avoids breaking pinned apps.
- Crawling strangers, bulk-scraping other people's friend lists, or automated bot sessions that log in and page through a platform. Most platforms' terms forbid automated collection; the contact track therefore prefers (1) the platform's own export, (2) its official API, (3) passive capture of responses your browser already requested, in that order, and never (4) a headless bot. Expect some sources to be export-only.

**Why not just uBlock Origin + a userscript manager?** On desktop that already gets you ~80 %. The reasons to build this anyway:
- iOS Safari, smart TVs, consoles and locked-down browsers can't run those extensions.
- Server-side JSON rewriting (e.g. deleting "promoted" items from a feed API) is more robust than DOM surgery on a SPA and works for every client at once.
- One repo of mods, applied to every device, versioned, testable, and switchable per device.

---

## 1. Target architecture

```
                 ┌──────────────────────── your devices ────────────────────────┐
                 │  phone   laptop   tablet   desktop   TV (DNS only, no CA)    │
                 └───────┬───────────────────┬──────────────────────────────────┘
                         │ WireGuard (off-LAN)│ plain LAN (DHCP hands out the DNS)
                         ▼                    ▼
┌─────────────────────────────── the server (home box or VPS) ───────────────────────────────┐
│                                                                                              │
│  wg0 ─► nftables ─► [DNS: AdGuard Home (+Unbound)]  ── steers chosen hosts ──► proxy IP      │
│                     │  • blocklists / ad+tracker DNS blocking                                 │
│                     │  • LAN names: nas.home.arpa, media.home.arpa …                          │
│                     │  • rewrites: www.reddit.com → 10.8.0.1 (the proxy)                      │
│                     │  • strips HTTPS/SVCB (type 65) records for steered hosts (kills ECH)   │
│                     │  • per-device settings keyed by WireGuard IP                            │
│                     │                                                                         │
│                     ├► [Intercepting proxy: mitmproxy + our addons]  :443 on 10.8.0.1         │
│                     │    • issues leaf certs on the fly from the private CA                   │
│                     │    • resolves the real origin via *upstream* DNS (no loop)              │
│                     │    • applies "mods": inject JS/CSS, strip CSP/SRI, rewrite JSON, 30x    │
│                     │    • knows which device is asking (source IP) → per-device profiles     │
│                     │                                                                         │
│                     ├► [Service layer] step-ca/Caddy certs for LAN services, onboarding page, │
│                     │    service catalogue, DNS-SD records, bypass toggle                     │
│                     │                                                                         │
│                     ├► [Contacts] SQLite+FTS5 people store ◄── harvest events from mods       │
│                     │    importers (exports/APIs) · entity resolution · web UI · CardDAV out  │
│                     │                                                                         │
│                     └► everything else: plain kernel forwarding/NAT, never touches Python     │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

Three independent layers, each useful on its own:

| Layer | Job | Needs the others? |
|---|---|---|
| **Transport** (WireGuard) | Get off-LAN devices onto the server's network and force their DNS | No. On the LAN, DHCP pointing at the DNS server is enough. |
| **Steering** (DNS) | Block junk, name LAN services, send *only* chosen hostnames to the proxy | No. Works for devices that can't install a CA (ad-blocking + LAN names only). |
| **Interception** (proxy + mods) | Terminate TLS for steered hosts and serve modified responses | Needs steering + the CA installed on the device. |
| **Contacts** (importers + store + CardDAV) | Unify every platform's people into one searchable list and sync it to devices | No. Runs from exports/APIs on a laptop. The proxy adds passive harvesting; the VPN adds CardDAV sync from anywhere. |

### Key design decision: DNS steering, not transparent redirection

Two ways to get HTTPS traffic into the proxy:

- **Transparent**: nftables redirects *all* port-443 traffic to the proxy, which passes through non-allow-listed SNI. Simple to configure, but every byte of every site flows through a Python process, and ECH makes SNI unreliable.
- **DNS steering (chosen)**: only the hostnames you list resolve to the proxy's IP. Everything else is forwarded by the kernel at line rate. Media CDNs (`*.googlevideo.com`, `v.redd.it`, image hosts) are *not* steered, so video keeps streaming directly while only the HTML/API hosts get modified. The proxy picks the real upstream from SNI/Host and resolves it via upstream DNS.

Consequences we must handle: return the proxy IP for both A and AAAA (or suppress AAAA) for steered hosts; strip type-65 HTTPS records so browsers can't use ECH; keep steered-host TTLs short (60 s) so toggling is fast.

---

## 2. Technology choices

| Concern | Pick | Why | Alternatives |
|---|---|---|---|
| VPN | **WireGuard** (plain `wg-quick`, or wg-easy for a UI) | Fast, tiny, pushes DNS to clients, fixed IP per peer (= device identity), on-demand on iOS/macOS, always-on + "block without VPN" on Android | Tailscale/Headscale if NAT traversal is painful (but then DNS/exit-node config is their way) |
| DNS | **AdGuard Home** | Blocklists, DNS rewrites with UI + API, per-client settings keyed by IP, `$dnstype` filtering (drop HTTPS RRs), serves DoH/DoT to clients, Firefox-canary toggle | CoreDNS/Unbound + hand-written zone (more control, more work); Pi-hole (no HTTPS-RR filtering, weaker per-client) |
| Recursive upstream | **Unbound** behind AdGuard (optional) | No third party sees your queries | Quad9/Cloudflare via DoT |
| Intercepting proxy | **mitmproxy** (Python addons) | The addon API is exactly "sideload code into responses"; `mitmweb` lets you *see* what a site does while you write the mod; handles h2, compression, cert minting | Caddy (`tls internal` + on-demand issuance + `replace-response`) for throughput once mods are stable; nginx/OpenResty; a custom Go proxy |
| Private CA | **step-ca** or mitmproxy's own CA, root offline, intermediates per purpose | One trusted root on each device covers interception *and* LAN services; intermediates let you revoke one without re-enrolling devices | Caddy internal CA |
| Service TLS | **Caddy** as the reverse proxy for LAN services with certs from the CA | Zero-touch certs, HTTP→HTTPS, auth if wanted | Traefik |
| Firewall | **nftables** | Block DNS/DoT bypass, block QUIC, NAT | iptables |
| Orchestration | **Docker Compose** (host-network for wg + DNS) | One `docker compose up` on any box | NixOS module set (nice later: whole server is one declarative file) |
| Tests | **Playwright** headed at the proxy with the CA trusted | Prove each mod still works after the site changes | — |
| Fleet config | **YAML in this repo + Python generators** | One source of truth → wg configs, QR codes, `.mobileconfig`, mount units, PowerShell scripts | Ansible later |
| Contacts store | **SQLite + FTS5** (one file) | Zero ops, full-text search built in, trivially backed up/encrypted, works on a laptop before any server exists | Postgres if it ever outgrows a laptop (it won't) |
| Contacts matching | **Python**: `phonenumbers` (E.164), `email-normalize`, `rapidfuzz`/`jellyfish` for names, `unidecode` | Deterministic keys first, fuzzy second, human review third | Splink/dedupe.io if the graph gets huge |
| Contacts delivery | **Radicale** (CardDAV) behind Caddy, fed with generated vCard 4.0 files | Every OS has a native CardDAV client; iOS/macOS/Android/Thunderbird/Outlook all sync it; zero client software | Baïkal; Nextcloud Contacts (heavier) |
| Contacts UI | **FastAPI + htmx** (search, merge-review queue, person page) | Same language as the proxy addons; tiny | Datasette for read-only exploring on day one |

### Hosting

| Option | Pros | Cons |
|---|---|---|
| **Home server (recommended)**: Raspberry Pi 5 / N100 mini-PC / existing NAS | LAN services are local; your traffic exits from your home IP (fewer CAPTCHAs); no monthly cost; TV and guests get DNS benefits via DHCP | Needs a port-forward (UDP 51820) + dynamic DNS, or Headscale/Tailscale for NAT traversal; your upload speed is the cap when remote |
| VPS | Static IP, always up | LAN services need a second tunnel home; VPS exit IPs get bot-checked; monthly cost |

Sizing: a Pi 5 (8 GB) does WireGuard at several hundred Mbit/s. mitmproxy will do tens to a few hundred Mbit/s for HTML/API — enough, because media is not steered.

---

## 3. Repository layout (target)

```
.
├── docs/
│   ├── PLAN.md                 ← this file
│   ├── device-setup/           ← per-OS enrolment guides (CA install, VPN, mounts)
│   └── mods-authoring.md       ← how to write a mod
├── infra/
│   ├── docker-compose.yml      ← wireguard, adguardhome, unbound, mitmproxy, caddy, onboarding
│   ├── nftables.conf           ← DNS/DoT/QUIC bypass blocking, NAT
│   └── env.example
├── ca/                         ← scripts only; keys are NEVER committed (gitignored)
│   ├── init-ca.sh              ← root (offline) + "intercept" and "services" intermediates
│   └── README.md
├── dns/
│   ├── adguard/                ← AdGuardHome.yaml template, filter lists, rewrites
│   └── steering.yaml           ← generated from mods/: which hosts go to the proxy
├── proxy/
│   ├── addons/
│   │   ├── core.py             ← mod loader, host→upstream resolution, device identity
│   │   ├── inject.py           ← HTML injection, CSP/SRI handling, decompression
│   │   ├── transform.py        ← JSON/text response transforms, URL blocking, redirects
│   │   └── profiles.py         ← per-device enable/disable
│   └── Dockerfile
├── mods/
│   ├── _template/
│   └── <site>/
│       ├── manifest.yaml
│       ├── inject.js
│       ├── inject.css
│       ├── transform.py        ← optional, site-specific Python hooks
│       └── tests/<site>.spec.ts
├── fleet/
│   ├── devices.yaml            ← name, platform, wg pubkey, IP, profile
│   ├── services.yaml           ← nas, media, printer…: host, ports, mount info, icon
│   ├── profiles.yaml           ← which mods each profile enables
│   └── generate/               ← wg configs + QR, .mobileconfig, systemd mounts, PS1, autofs
├── contacts/
│   ├── schema.sql              ← people, identities, contact_points, sources, raw_records, merges
│   ├── importers/              ← one module per source; each yields RawRecord(source, kind, payload)
│   │   ├── vcard.py            ← phone/Google Takeout/iCloud/macOS .vcf
│   │   ├── google_people.py    ← Google People API (OAuth)
│   │   ├── carddav.py          ← iCloud / any CardDAV account
│   │   ├── facebook_export.py  ← "Download your information" JSON
│   │   ├── instagram_export.py ← followers_and_following/*.json
│   │   ├── linkedin_csv.py     ← Connections.csv
│   │   ├── twitter_archive.py  ← following.js / follower.js (ids → usernames via passive harvest)
│   │   ├── mastodon.py, bluesky.py, github.py, steam.py   ← open APIs
│   │   ├── telegram.py         ← Telethon contacts export
│   │   ├── mailbox.py          ← From/To/Cc of your own mail (IMAP/Gmail) → names + emails
│   │   └── harvest_sink.py     ← HTTP endpoint the proxy's harvester mods POST into
│   ├── resolve/                ← normalisation, blocking keys, scoring, merge/split
│   ├── export/                 ← vCard 4.0 generator → Radicale collection; CSV; JSON
│   ├── web/                    ← FastAPI + htmx: search, person page, review queue
│   ├── cli.py                  ← contacts import|resolve|review|search|export
│   └── tests/
├── services/
│   ├── Caddyfile               ← TLS front for LAN services
│   ├── onboarding/             ← http(s)://setup.home.arpa : per-device bundle + instructions
│   └── dashboard/              ← links to everything (Homepage/Homer)
├── tests/
│   └── playwright.config.ts    ← runs the browser through the proxy with the CA trusted
└── scripts/
    ├── add-device.sh
    ├── mod.sh                  ← new/enable/disable/test a mod
    └── healthcheck.sh          ← proxy down ⇒ pull steering rewrites (fail-open)
```

---

## 4. Phase plan

Each phase ends with something you actually use daily. Track A (contacts) starts first and runs on a laptop; Track B (network) starts when hardware arrives. They meet at Track B Phase 3 (harvester mods) and Phase 4 (CardDAV delivery).

---

## 4A. Track A — Unified contacts

### Why first
Small, self-contained, and it forces the one design that everything social will later hang off: a **Person** that can carry many platform identities. Once the model, importers and matcher exist, each new social platform is one importer file (or one harvester mod) away.

### Data model
Raw data is never thrown away or edited; unification is a separate, reversible layer on top.

```
raw_records      one row per thing a source said, verbatim (source, kind, external_id, payload JSON, fetched_at)
sources          where it came from: export file / API account / proxy harvest, with the account it belongs to
identities       (platform, platform_id?, handle, profile_url, display_name, avatar_url) ← derived from raw_records
contact_points   (type: email|phone|url|address, value_raw, value_normalised, label, identity_id)
people           the unified entity: canonical name, nicknames, photo, org/title, birthday, notes, tags
person_identity  identity ↔ person links, each with {method: exact|fuzzy|manual, confidence, decided_at, decided_by}
merge_log        every merge/split with before/after, so any decision can be undone
```
Search is an FTS5 virtual table over names, handles, emails, phones, orgs, notes and tags; one query box finds "that guy from the climbing gym who's on Instagram".

### Sources and how each is reached

| Source | Mechanism (preferred → fallback) | What you get |
|---|---|---|
| Phone / Google / iCloud contacts | Google People API or CardDAV; fallback Takeout/`.vcf` export | names, emails, phones, addresses, birthdays, photos |
| Facebook | *Download your information* → `friends.json`; later: passive harvest of the friends-list GraphQL responses | names, profile URLs/ids, friend-since |
| Instagram | data download `followers_and_following/`; later: passive harvest | handles, follow direction, dates |
| LinkedIn | *Get a copy of your data* → `Connections.csv`; later: passive harvest | name, company, position, email (if they allow), connected-on |
| X / Twitter | archive `following.js`/`follower.js` (ids only); passive harvest resolves ids → handles/names | handles, display names |
| Discord | no export; passive harvest of the relationships endpoint when you open the friends tab | usernames, ids |
| Mastodon / Bluesky / GitHub / Steam | official APIs, token in `.env` | handles, display names, bios, links |
| Telegram / Signal / WhatsApp | Telegram: Telethon contacts; Signal/WhatsApp: phone-number based, so phone contacts already cover them | phone ↔ name |
| Your mailbox | IMAP or Gmail API: harvest From/To/Cc of sent/received mail with counts and last-seen | high-quality name ↔ email pairs plus "how often we talk" |

### Entity resolution (how two records become one person)
1. **Normalise**: emails lower-cased, Gmail dots/plus-tags stripped; phones to E.164 with your default region; names Unicode-folded, honorifics/emoji stripped, nickname table (Bob↔Robert).
2. **Exact keys auto-merge**: same normalised email, same E.164 phone, same platform id, or an explicit cross-link (a Facebook/Mastodon profile that lists the Instagram handle, a bio URL).
3. **Fuzzy candidates**: blocking on name tokens, then score on name similarity (Jaro-Winkler), shared employer, shared location, mutual-platform hints, photo hash similarity. Score above a high threshold → auto-merge with `confidence`; in the grey zone → **review queue**; below → nothing.
4. **Human review UI**: side-by-side cards, one-click merge/not-the-same/skip; "not the same" is remembered so it never asks again.
5. Everything is undoable via `merge_log`.

### Deliverables in order
- **A0 (day 1)**: `schema.sql`, `cli.py import vcard <file>`, FTS search from the CLI. Your phone contacts are searchable from a terminal.
- **A1 (days 2–3)**: Facebook, Instagram, LinkedIn importers from export files; Google People importer; mailbox importer. `contacts resolve` with exact-key merging; `contacts review` TUI for the grey zone.
- **A2 (week 2)**: web UI (search, person page showing every platform identity with links, review queue). vCard export; Radicale running locally; your phone syncs the unified list over CardDAV on the LAN. Round-trip rule: edits you make on the phone to *your* fields (nickname, notes, tags) are imported back; platform-derived fields are owned by the importers.
- **A3 (when Track B Phase 3 exists)**: **harvester mods** — a `harvest:` block in a mod manifest tells the proxy which responses on a steered host to tee (asynchronously, never slowing the page) to `harvest_sink.py`. Visiting your friends list once refreshes the data; no bot, no rate limits, no ToS-sensitive automation. Also A3: the mod runtime can *use* the list — e.g. badge people on a feed who are in your real contacts, or hide "people you may know" who aren't.
- **A4 (with Track B Phase 4)**: Radicale behind Caddy at `contacts.home.arpa`, reachable over the VPN; every device subscribes once via the onboarding page.

### Privacy rules for Track A
This is personal data about *other* people. It stays on your hardware: no cloud sync, encrypted backups only, importers hold OAuth tokens in `.env` (gitignored), raw export dumps live in an untracked `contacts/data/` directory, and the CardDAV endpoint is reachable only over the LAN/VPN with a per-device password.

---

## 4B. Track B — Network layer

### Phase 0 — Decisions & procurement (½ day)
- [ ] Pick hosting (home box recommended) and hardware.
- [ ] Pick the internal domain. `home.arpa` (RFC 8375) is the correct reserved choice. If you own a domain, a subzone like `h.yourdomain.tld` lets you also get *public* certs later; either works because devices will trust your CA anyway.
- [ ] Decide the VPN address plan (e.g. `10.8.0.0/24`, server = `10.8.0.1`, proxy also bound there) and whether you want IPv6 inside the tunnel (fd00::/8 ULA). Simplest: v4-only and suppress AAAA for steered hosts.
- [ ] Decide fail-open vs fail-closed when the proxy is down (recommended: fail-open — healthcheck removes steering rewrites so sites load unmodified).
- [ ] Household: who else uses the network, and do they consent to interception on their devices? Default: interception only for devices with the CA enrolled, which is a physical act of consent.

### Phase 1 — Plumbing: VPN + DNS + CA (1–2 days)
Deliverable: every device connects, resolves LAN names, blocks ads, and *cannot* bypass your DNS.

- [ ] WireGuard server; one peer per device with a fixed IP; `DNS = 10.8.0.1` pushed to clients; `AllowedIPs = 0.0.0.0/0` (full tunnel) by default, split-tunnel profile available.
- [ ] AdGuard Home: blocklists (OISD/HaGeZi), LAN rewrites (`nas.home.arpa → 192.168.x.y`), clients defined by WG IP, "Firefox canary" option on, DoH/DoT server enabled for devices that only accept encrypted DNS settings.
- [ ] Unbound as upstream (optional, but then nobody upstream sees your queries).
- [ ] nftables on the server: redirect any `udp/tcp 53` from the tunnel to the local resolver; drop `853` (DoT) and known DoH endpoint IP lists; drop `udp/443` (QUIC) so browsers use TCP/h2 for anything we may later intercept.
- [ ] CA: generate an **offline root** and two intermediates — `intercept` (used by the proxy) and `services` (used by Caddy/step-ca for LAN hosts). Root key leaves the server on a USB stick. Document rotation.
- [ ] Device enrolment docs for the root cert: iOS (profile + *Settings → General → About → Certificate Trust Settings*), Android (user CA; Firefox Android needs "use third-party CA certificates" in secret settings), macOS (Keychain, always trust), Windows (Trusted Root store), Linux (`update-ca-certificates` + Firefox `security.enterprise_roots.enabled`).
- [ ] Verify: `dig` from each device shows the server; `https://1.1.1.1/help` reports no DoH; a known ad domain is NXDOMAIN; `nas.home.arpa` resolves from the train.

### Phase 2 — Interception MVP: one site, one line of CSS (1–2 days)
Deliverable: pick one site (something simple and non-critical, e.g. a news site or `old.reddit.com`) and make a visible change on every device.

- [ ] mitmproxy container listening on `10.8.0.1:443` (and `:80` → 308 to https), using the `intercept` intermediate. Addon that reads SNI/Host, looks it up via **upstream** DNS (Unbound/1.1.1.1 — *never* the steering resolver, or you loop), and sets the upstream connection.
- [ ] AdGuard rewrite `www.example-site.com → 10.8.0.1` plus a rule dropping its HTTPS RR (`||www.example-site.com^$dnstype=HTTPS`) and AAAA (or rewrite AAAA to a ULA on the proxy).
- [ ] Injection addon v0: on `text/html` responses, decompress (or send `Accept-Encoding: identity` upstream), insert `<style>`/`<script>` before `</head>`, rewrite `Content-Security-Policy` to allow our inline code (or better: add our script via a `nonce`/`sha256` we compute), drop `Content-Security-Policy-Report-Only`, fix `Content-Length`.
- [ ] Verify on: desktop Chrome, Firefox, Safari; iOS Safari; Android Chrome. Expect to debug: HSTS is fine (we have a trusted cert); Chrome ignores HPKP for local roots; `Accept-Encoding: br`; service workers caching old pages (mod should `unregister()` them for the first rollout); cross-origin API hosts that also need steering.
- [ ] `mitmweb` reachable only on the VPN for flow inspection while authoring.

### Phase 3 — The mod framework (1–2 weeks, then ongoing)
Deliverable: `mods/<site>/` folders that any contributor (or future you) can write without touching the proxy core.

**Manifest** (sketch):
```yaml
# mods/reddit/manifest.yaml
name: reddit
hosts:                      # these are *steered* to the proxy and intercepted
  - www.reddit.com
  - reddit.com
  - gql.reddit.com          # API host, steered so we can filter JSON
passthrough_hosts: []       # resolve normally even if a page references them
inject:
  css: inject.css
  js:  inject.js            # runs at document-start; may use a tiny shared runtime
block_urls:                 # 204 these without contacting the origin
  - "^https://www\\.reddit\\.com/svc/shreddit/events"
redirects:
  - from: "^https://www\\.reddit\\.com/(r/[^/]+/comments/.*)"
    to:   "https://old.reddit.com/$1"   # optional "send me to the less bad version"
transforms:                 # declarative JSON edits; complex cases go in transform.py
  - match: {host: gql.reddit.com, path: "^/$", content_type: application/json}
    jq: 'del(.. | objects | select(.adPayload? != null))'
headers:
  strip_response: [content-security-policy-report-only, report-to]
  csp: relax-for-injection  # or: nonce, or: drop
harvest:                    # Track A hook: tee matching responses to the contacts sink
  - match: {host: gql.reddit.com, path: "^/$", body_contains: "FollowedUsers"}
    kind: reddit.following  # the sink picks the parser by kind
default_enabled: true
```

**Core features to build**
- Mod loader with hot reload (watch `mods/`), per-host dispatch, shared JS runtime (helpers like `waitFor(selector)`, `onNavigate()`, `hide(selector)`, feature flags readable from `window.__mods`).
- HTML injection with correct CSP handling; **cosmetic-filter import**: convert uBlock/EasyList cosmetic rules (`example.com##.promoted`) into the site's `inject.css` so you start from the community's work.
- **Userscript shim**: serve Greasemonkey-style scripts with a minimal `GM_*` polyfill, so existing userscripts are reusable mods.
- JSON transforms: declarative `jq`-style paths plus Python escape hatch (`transform.py` with `response(flow)` hook).
- URL blocking / 204, redirects, request header edits (e.g. drop tracking params, force `Accept-Language`).
- **Device profiles**: source IP → device → profile → enabled mods and per-mod options (e.g. "TV: hide comments everywhere", "kid tablet: block shorts entirely").
- Per-device **bypass switch**: `https://bypass.home.arpa` toggles a flag that makes the proxy pass the site through untouched for N minutes (for "the mod broke something, let me just use the site").
- Steering generator: `dns/steering.yaml` is derived from enabled mods' `hosts`, pushed into AdGuard via its API; `healthcheck.sh` removes rewrites when the proxy is unhealthy (fail-open).
- Observability: structured log per request (host, path, mod applied, bytes, ms) — **never bodies, never cookies**.
- **Harvest hook** (Track A): for responses matching a mod's `harvest:` rules, copy the decoded body to a background queue that POSTs it to the contacts sink; the page is never delayed and failures are silent. Only the matched responses are copied, nothing else.
- **Tests**: a Playwright suite per mod that loads the site through the proxy (browser launched with `--host-resolver-rules` pointing steered hosts at the proxy and the CA trusted) and asserts, e.g., "no element matching `[data-promoted]` is visible". Run nightly; sites change, mods rot.

**First mods to port** (pick from your actual pain list; suggestions by payoff/effort): YouTube web (hide Shorts/shelves/end-screen, no autoplay), Reddit (promoted posts, "open in app" nags, infinite scroll → paged), X/Twitter web (For You → Following, hide "who to follow"), news sites (paywall overlays/consent walls/autoplay video), Amazon (sponsored results, "buy again" rows), LinkedIn (feed noise), recipe sites (jump to recipe).

### Phase 4 — Services across devices (3–5 days)
Deliverable: open Finder/Explorer/Files on any device anywhere and the NAS is just there.

- [ ] `fleet/services.yaml` as the single catalogue (`nas`: SMB on `192.168.1.10`, shares, icon; `media`: `https://media.home.arpa`; printers…).
- [ ] Caddy fronting HTTP services with certs from the `services` intermediate → no browser warnings on any device, since the root is already trusted.
- [ ] **Unicast DNS-SD** in the zone (`_smb._tcp.home.arpa PTR/SRV/TXT`, `lb._dns-sd._udp` browse-domain records). WireGuard is L3 and carries no multicast, so mDNS/Bonjour doesn't cross the tunnel; wide-area Bonjour via DNS records makes the NAS appear in the macOS Finder sidebar and iOS Files anyway.
- [ ] Generators from the catalogue:
  - macOS: `autofs` map (`/etc/auto_master` + `auto_smb`) or a LaunchAgent that mounts on VPN-up; Finder favourites.
  - Linux: systemd `.mount` + `.automount` units (`_netdev,x-systemd.automount,x-systemd.idle-timeout=60`) keyed to the wg interface coming up.
  - Windows: PowerShell `New-SmbMapping -Persistent` + Credential Manager entry; a scheduled task on "network connected".
  - Android: config for Material Files / CX / Solid Explorer bookmarks; iOS: Files → *Connect to Server* saved entry (manual, Apple provides no API).
- [ ] WireGuard **on-demand rules**: iOS/macOS "connect except on SSID *HomeWifi*"; Android always-on + block without VPN; Linux/Windows service at boot.
- [ ] **Onboarding page** `https://setup.home.arpa`: pick your device → download bundle (root cert, WG config + QR, mount script, step-by-step for that OS). Served from the LAN/VPN only.
- [ ] Dashboard at `https://home.home.arpa` (Homepage/Homer) listing services, mod toggles, proxy health, AdGuard stats.
- [ ] `contacts.home.arpa`: Radicale (CardDAV) behind Caddy serving the unified address book; the onboarding bundle includes the account (iOS/macOS via `.mobileconfig` CardDAV payload, Android via DAVx⁵, desktop mail clients natively).

### Phase 5 — Hardening & operations (2–3 days, then ongoing)
- [ ] Backups: AdGuard config, `fleet/`, `mods/` (git), CA intermediates (encrypted, off-box), WG keys. Test a restore onto fresh hardware.
- [ ] Threat model written down: the server sees plaintext of steered sites. Mitigations: proxy and admin UIs bound to the tunnel only; SSH keys only; unattended-upgrades; no body logging; separate `intercept` intermediate with short-lived leaf certs; root offline; intermediates rotated yearly (root rotation = re-enrol devices, so make root 10 years).
- [ ] Monitoring: Uptime-Kuma or a cron that curls each steered site through the proxy; alert on cert expiry, proxy down, DNS down (DNS down = the whole house is offline — run AdGuard with a secondary or make the router's DHCP hand out a fallback).
- [ ] Capacity: measure WG throughput and proxy latency; if mitmproxy becomes the bottleneck for a heavy site, move that site's static-transform path to Caddy (`replace-response`) and keep Python only for JSON logic.
- [ ] Update cadence: mods are code; pin mitmproxy version; run the Playwright suite before upgrading.

---

## 5. Hard problems and how we handle them

| Problem | Handling |
|---|---|
| **ECH (Encrypted Client Hello)** hides the real SNI; browser fetches ECH config from the HTTPS (type 65) DNS record | We own DNS: drop HTTPS RRs for steered hosts (`$dnstype=HTTPS`). No record → no ECH → plain SNI. |
| **HTTP/3 / QUIC** (UDP 443) bypasses a TCP proxy | nftables drops `udp/443` from the tunnel; browsers fall back to h2 silently. |
| **DoH/DoT bypass** of our DNS | Redirect 53 to us, drop 853, drop known DoH IPs, Firefox canary domain, don't set a DoH provider in Chrome (it only auto-upgrades to known providers, and we aren't one). Android "Private DNS" must be off/auto — documented in enrolment. |
| **IPv6 leak** around the steer | Tunnel is v4-only *or* steered hosts get a ULA on the proxy; suppress AAAA otherwise. |
| **CSP / SRI / Trusted Types** block injected code | We terminate TLS, so we rewrite CSP: add a nonce for our script/style, or drop `script-src`'s hash-only form; strip `report-only` and `report-to` so sites don't learn about it. SRI only affects *their* subresources, which we don't modify unless a mod explicitly rewrites one (then recompute or strip `integrity`). |
| **Service workers** serve cached unmodified pages | First-run mod script unregisters SWs for the origin; optionally block the SW script URL in the mod. |
| **Native apps with pinning / Android user-CA restriction** | Not steered. Use the web version, a PWA, or redirect to a self-hosted frontend (§9). Keep pinned apps' hosts *out* of the steering list so they keep working. |
| **Compressed bodies** (`br`, `gzip`, `zstd`) | mitmproxy decodes transparently; on the fast path send `Accept-Encoding: identity` upstream only for HTML/JSON on steered hosts. |
| **Sites change, mods rot** | Playwright suite per mod, nightly; `mitmweb` for quick re-authoring; keep mods small and declarative where possible. |
| **Proxy down ⇒ steered sites dead** | Fail-open healthcheck removes rewrites; 60 s TTL; bypass switch per device. |
| **Logging in through the proxy** | Steer the content host (`www.youtube.com`), **not** the auth host (`accounts.google.com`). Auth stays end-to-end to the real provider. |
| **Bot checks / CAPTCHAs** | Home exit IP (not a VPS); don't alter `User-Agent` or TLS fingerprint more than necessary; pass through challenge hosts. |
| **Shared household devices** | Only CA-enrolled devices are intercepted; profiles per device; a visible indicator (small badge injected by the shared runtime, toggleable) so it's never a surprise that a page was modified. |
| **Platforms forbid automated collection** | Exports and official APIs first; passive harvest only of responses your own browser requested; no headless login bots. Harvesting is per-mod and reviewable in git. |
| **Same person, five spellings, zero shared keys** | Never auto-merge on name alone; fuzzy matches go to the review queue; "not the same" decisions are remembered; every merge is undoable. |
| **Exports change format** | Importers are versioned per export format with a fixture file per version in `contacts/tests/`; a failing fixture is the signal to update. |
| **Two-way sync conflicts with the phone** | Field ownership: importers own platform-derived fields, you own nickname/notes/tags/groups; vCard export marks the source per field (`X-SOURCE`) so nothing silently overwrites. |

---

## 6. Security posture

- The intercepting CA is the crown jewel: anyone with the `intercept` intermediate key and a position on your network can impersonate every site to your devices. Keep it on the server only, mode 600, root offline, intermediates rotated, leaf lifetimes short (24 h).
- Bind mitmproxy, mitmweb, AdGuard UI, onboarding and dashboard to the tunnel/LAN addresses only. Nothing but WireGuard listens on the WAN.
- Never persist request/response bodies or cookies. Metadata logs rotate weekly.
- Explicit allow-list of intercepted hosts, checked into git, reviewed like code. Default deny.
- Each device is a WireGuard peer with its own key; revoking a lost phone is deleting one peer and (if it had the CA) accepting that the CA is user-installed only — it doesn't let the phone's holder MITM *other* devices, since they'd also need to be on-path.
- This is your traffic on your devices: fine. Do not point friends' devices at it without explaining exactly what it does.
- The contacts database is the most sensitive file in the project: it is a map of your social graph and other people's details. SQLite file on an encrypted volume, backups encrypted (age/gpg), CardDAV and web UI bound to LAN/VPN only with per-device credentials, OAuth tokens in `.env`, raw dumps untracked. Treat a request to delete someone's data as a one-command operation (`contacts forget <person>`), including from `raw_records`.

---

## 7. Milestones & rough effort

| Milestone | What you can do afterwards | Effort |
|---|---|---|
| A0–A1 Contacts core | Phone + Facebook + Instagram + LinkedIn + mail unified and searchable from a CLI | 2–3 days |
| A2 Contacts delivered | Web UI with review queue; phone syncs the unified list over CardDAV on the LAN | ~1 week |
| M1 Plumbing | VPN from anywhere, ad-free DNS, LAN names | 1–2 days |
| M2 First intercept | One site visibly modified on every device | 1–2 days |
| M3 Mod framework + 3 mods | Daily-use sites de-enshittified, per-device profiles, tests | 1–2 weeks |
| A3 Harvesters | Visiting a friends page refreshes the contact list; feeds badge real friends | 2–3 days (after M3) |
| M4 Services + A4 | NAS/media auto-connect everywhere, onboarding page, CardDAV from anywhere | 3–5 days |
| M5 Hardened | Backups, monitoring, rotation, docs | 2–3 days |
| Ongoing | New mods, fixing rot, community lists import | hours/month |

---

## 8. Open questions for you

**Track A (answer before A0)**
1. **Which platforms first?** Rank them. Each one's export should be requested now, because Facebook/Instagram/LinkedIn/X take hours to days to produce the archive.
2. **Where are your phone contacts canonical today** — Google, iCloud, or a mix? That decides the first importer and the eventual two-way sync target.
3. **Mailbox as a source**: yes/no, and which accounts? It is the richest name↔email source but also the most sensitive.
4. **Delivery**: happy with CardDAV into the native Contacts app, or do you also want a standalone app/PWA with the platform links and notes (CardDAV can't carry rich per-platform data well; vCard `X-` fields and URL entries are the compromise)?

**Track B (answer before Phase 1)**

5. **Hosting**: home box (which hardware?) or VPS? Do you have a port-forwardable home connection (no CGNAT)?
6. **First five sites** you want fixed, and roughly what "bad" means for each (ads, feed algorithm, autoplay, nags, paywall overlays, infinite scroll…). This decides whether mods are mostly CSS, JS, or API JSON transforms.
7. **Device list** and platforms. iOS presence decides how much we lean on server-side vs. the (impossible) extension route.
8. **Who else** is on the network, and should their devices get DNS-only (ad-block + names) or full interception?
9. **Internal domain**: `home.arpa` or a subzone of a domain you own?
10. **Full tunnel or split tunnel** by default when away from home?

---

## 9. Stretch ideas (after M5)

- **Frontend redirects** (LibRedirect-style, but server-side): `youtube.com → your Invidious`, `reddit.com → your Redlib`, `twitter.com → Nitter`, `medium.com → Scribe`. Often a better "mod" than patching the original.
- **Community mod format**: mods as a shareable spec + GitHub repo so others publish `mods/<site>`.
- **Readability mode on demand**: a `?__reader=1` path that returns a server-rendered clean article.
- **Per-device "modes"**: Focus mode (no feeds at all, 9–17), Kids mode, Guest mode.
- **Declarative server** via NixOS so the whole thing is one reproducible config.
- **Smart-TV support**: DNS-only ad blocking plus DNS-level redirect of ad hosts; interception where the TV browser allows CA import.
- **Metrics for yourself**: "time saved", "ads not shown", "Shorts not autoplayed" on the dashboard — the de-enshittification scoreboard.
- **Contacts as a platform**: birthdays/anniversaries aggregated into one calendar (CalDAV from the same Radicale); "haven't talked in 6 months" nudges from mailbox/messaging recency; a feed mod that surfaces posts *only* from people in your real contacts and hides everything algorithmic.

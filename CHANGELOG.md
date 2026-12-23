# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.15] - 2026-12-23

### Security

- Updated the transitive semver package to 7.8.6, closing a moderate denial of service advisory in range parsing (GHSA-rfgr-cjwv-66j6). Development tooling only.

### Changed

- Empty values in the email header, entropy, evidence timeline and network log tools now show a plain hyphen, both on screen and in copied text.
- Dependency maintenance: vue-i18n 11.5.0, vue-router 5.7.1, Vite 8.4.3 and ESLint 10.17.0.
- The container image now runs on nginx 1.31-alpine.
- Refreshed the bundled Enterprise ATT&CK technique catalog from the official MITRE data.

## [1.8.14] - 2026-12-11

### Fixed

- The weekly ATT&CK catalog refresh completes again. The branch push that 1.8.11 repaired turned out to hide a second blocker: the last step asked GitHub Actions to open a pull request, and the repository does not allow workflows to do that. The job now pushes the refreshed catalog to its branch and writes a run summary with the line counts and a link that opens the pull request in one click. Opening it stays with a person on purpose, because the repository switch that would let a workflow create a pull request also lets a workflow approve one.

### Changed

- The catalog refresh job no longer requests `pull-requests: write`, and it no longer needs a token in its environment. Write access to the repository contents is all it uses.

## [1.8.13] - 2026-12-11

### Security

- The nginx image that serves the application moved from 1.27-alpine to 1.29-alpine, and the pinned digest of the node:24-alpine build image was refreshed to the current rebuild. Both digests were resolved from the registry and checked against the tag they claim to be. The 1.8.12 release was the first to watch these images at all, and this is what that watch found.
- Updated the pinned commit hash of actions/setup-node to 7.2.0.

### Changed

- Docker major updates for the build image are no longer requested. The build stage tracks the Node version that the workflows and the local gate use, which is the active long term support line, and raising one without the other would make the container build stop matching continuous integration. The restriction is documented in `.github/dependabot.yml`.

## [1.8.12] - 2026-12-11

### Security

- Updated Vitest to 5.1.2, which closes the moderate code-injection advisory (GHSA-9cwx-2883-4wfx) in the unauthenticated manual mock registration of `@vitest/mocker`. This was the last open dependency advisory on the repository; `npm audit` now reports no findings at any level. Test tooling only, the shipped client bundle is unaffected. The 1.8.9 note about staying on the 4.1.x line no longer applies: the full suite of 194 tests passes on 5.1.2.
- Refreshed the pinned commit hashes of the workflow actions: actions/setup-node 7.1.0, docker/login-action 4.8.0, docker/setup-qemu-action 4.4.0, docker/setup-buildx-action 4.4.1 and docker/build-push-action 7.4.0. Each hash was checked against the tag it claims to be in the upstream repository.

### Changed

- Build and test tooling updated: TypeScript 6.0.3, vue-tsc 3.4.1, ESLint 10.16.0, typescript-eslint 8.75.0, Playwright 1.66.0, Tailwind CSS 4.3.5, @vitejs/plugin-vue 6.1.1, eslint-plugin-vue 10.13.0 and globals 17.15.0. None of these reach the browser bundle.
- All declared dependency ranges again match the versions that are actually installed, so a dependency update request no longer stays open because only the lockfile moved.
- The Docker base images are now covered by the weekly dependency update requests. `Dockerfile` pins `node:24-alpine` and `nginx:1.27-alpine` by digest, and until now nothing watched those digests for new security releases.
- TypeScript major updates are no longer requested. typescript-eslint 8 declares a peer range of `typescript >=4.8.4 <6.1.0`, so a TypeScript 7 update cannot install, and because the development dependencies arrive as one grouped request it also blocked every other update in that group. The restriction is documented in `.github/dependabot.yml` and can be removed once typescript-eslint supports the next major.

### Fixed

- The Vite config imports `package.json` with an explicit `with { type: 'json' }` attribute. Without it, the configuration loader that Vite plans to make the default warns on every test run.

## [1.8.11] - 2026-12-11

### Security

- Updated vue-i18n to 11.4.29, which closes four high severity cross-site scripting advisories in the `escapeParameter` and `sanitizeTranslatedHtml` handling. vue-i18n ships in the browser bundle, so this is the most important part of this release.
- Updated Vue to 3.5.47 (cross-site scripting through an incomplete attribute-name check in `@vue/server-renderer`), Vite to 8.4.2, happy-dom to 21.0.4, and refreshed the transitively included cross-spawn, brace-expansion, source-map-js and ws packages. `npm audit` previously reported one critical and twelve high findings and now reports none at either level.

### Fixed

- The weekly ATT&CK catalog refresh runs again. The job commits to a fixed branch that the checkout never fetches, so the lease on its forced push had no baseline and every run since 2 November was rejected as stale. The push now overwrites that branch, which only ever holds regenerated upstream data, and the job no longer tries to open a second pull request when one is already waiting.

### Changed

- Dependency maintenance: vue-router 5.7.0 and @types/node 26.6.12.
- Tidied the punctuation in the documentation and the interface text.

## [1.8.10] - 2026-09-20

### Changed

- The declared dependency ranges now match the versions that are actually installed: vue `^3.5.41`, happy-dom `^20.11.2`, and typescript-eslint `^8.66.0`. The 1.8.9 release refreshed the lockfile but left these ranges pointing at older minimums, so the corresponding dependency update requests stayed open even though the code already ran on the newer versions. Installed versions are unchanged by this release.
- Dependency update requests are now grouped: npm production dependencies, npm development dependencies, and GitHub Actions each arrive as a single weekly pull request instead of one per package.

## [1.8.9] - 2026-09-14

### Security

- Updated Vitest to 4.1.11 to close a moderate path-traversal / arbitrary-file-read advisory (GHSA-82fw-gwwq-j7x9) in the transitive `@vitest/mocker` redirect-mock handling. Test tooling only; the shipped client bundle is unaffected. Pinned to the patched 4.1.x line rather than the 5.0 major.

### Changed

- Dependency and CI maintenance: vue 3.5.40 -> 3.5.41, @types/node 26.1.2 -> 26.2.0, happy-dom 20.11.1 -> 20.11.2, typescript-eslint 8.65.0 -> 8.66.0, and the pinned `docker/setup-qemu-action` and `docker/setup-buildx-action` CI actions bumped to v4.3.0.

## [1.8.8] - 2026-08-08

### Added

- MITRE ATT&CK Mapper: paste evidence or technique IDs (e.g. `T1059.001`) and get an informational mapping against a bundled, offline ATT&CK Enterprise catalog (v19.2): recognised techniques with their name, tactic(s) and reference URL, unknown IDs flagged separately, optional grouping by tactic, a technique search, and CSV/Markdown export. Everything is bundled and runs in the browser; nothing connects. A scheduled workflow rebuilds the catalog from the official MITRE ATT&CK STIX bundle and opens a pull request when it changes, so the data stays current without a manual step.

### Security

- Upgraded the transitively-included `nanoid` to a patched release (via a bounded `^5.1.6` override) to close a high-severity denial-of-service advisory (an infinite loop in `customAlphabet`/`customRandom` when the size is 0) that entered through the Vite 8.2 bump; `npm audit --audit-level=high` is clean again. The override is bounded to the patched major so it cannot silently jump to a future breaking release.
- Hardened the two inline-`<script>` extraction regexes (theme-asset generator and the CSP-hash e2e test) so their closing tag tolerates attributes/whitespace, resolving the CodeQL "Bad HTML filtering regexp" findings. The extracted script content, and therefore the CSP hash, is unchanged.

## [1.8.7] - 2026-08-08

### Added

- Command & Query Reference: a bundled, offline, wizard-style cheat-sheet for HTB CDSA study and practical HTB work. Navigate five topics: Connect (HTB VPN/SSH/RDP/WinRM), Enumerate (nmap/web/SMB), SIEM queries (Splunk SPL, Kusto KQL, Elastic KQL/Lucene patterns aligned with the Query Wizard), Linux log analysis / DFIR, and Windows/AD (key Event IDs, Sysmon, PowerShell), or search across all of them, and copy any command. Everything is bundled and offline; nothing runs or connects, and the commands are reference patterns to adapt.

## [1.8.6] - 2026-08-08

### Fixed

- The Docker image build no longer fails: the theme-asset generator now skips any deployment CSP file (README, `_headers`, nginx snippet) that is absent from the build context instead of erroring, so `npm run build` works inside the container while the full repo still keeps all CSP hashes in sync. (The 1.8.5 image failed to publish because of this; 1.8.6 restores it.)

### Changed

- Dependency updates: Vite 8.1.5 → 8.2.0, vue-tsc 3.3.8 → 3.3.9, globals 17.8.0 → 17.9.0, and the pinned `docker/login-action`, `docker/setup-buildx-action`, `docker/build-push-action`, and `docker/metadata-action` CI actions bumped to their latest releases.

## [1.8.5] - 2026-08-07

### Changed

- Plugin themes and messages are now contributed only by active plugins (a plugin with at least one enabled tool, or that provides a theme), consistent with how capabilities and licenses are handled, so disabling a plugin's tools no longer leaves its themes or text in the app. Default behaviour (nothing disabled) is unchanged; the model is documented in the plugin authoring guide.
- The capability→CSP guard now validates required directives per directive (not only `script-src`), asserting each capability's required tokens are present and no unjustified eval-like tokens exist.

### Fixed

- The theme CSS is generated in CI right after install, before typecheck/test/build, so a clean checkout no longer depends on a prior local build. The Vercel CSP example in the README is now generated from the same source as the shipped headers, so its inline-script hash can no longer drift; a test asserts every deployment policy and example carries the current hash.
- Added error-boundary tests and an explicit async load/failure policy for tool routes so a failing tool (including a rejected lazy import) stays contained; documented that errors from a tool's own event handlers, timers, or workers remain that tool's responsibility.

## [1.8.4] - 2026-08-07

### Security

- Hardened the build-time plugin contract so an invalid or hostile plugin is rejected before it can ship. Plugin validation now checks each tool's declared name/description translation keys resolve in both locales, validates plugin and theme ids (grammar and uniqueness), tool routes (shape, and no collision with reserved app routes), and capabilities (must be known: an unknown capability is a validation error, not a runtime crash); a plugin can no longer overwrite core or another plugin's translation keys, and theme ids are constrained so they cannot inject CSS into the generated stylesheet. Plugin configuration is read with own-property checks only, so an inherited enable/disable list cannot silently take effect.

### Fixed

- Added a build-time i18n coverage test that fails if any translation key a tool uses (including dynamic ones like modes/tactics) is missing in English or Dutch, preventing untranslated keys from reaching the UI. Corrected the plugin authoring guide to the actual theme token contract.

## [1.8.3] - 2026-08-07

### Added

- Evidence Timeline Builder: reconstruct an intrusion timeline from evidence for DFIR triage and the HTB CDSA exam. Paste raw log lines (Unix/ms, Windows FILETIME, ISO-8601, syslog, web-access-log, shell-history timestamps) and they are normalised to UTC and Europe/Amsterdam, sorted, de-duplicated, and shown with per-entry deltas and a total duration; a Notes tab adds manual observations stamped now; a Flags & answers tab tracks exam answers. Entries are tagged with MITRE ATT&CK tactics (filter and group by tactic), carry a host/target, and surface extracted indicators plus a de-duplicated indicator list. Export as CSV, JSON, or Markdown (and flags as CSV/Markdown checklist), and save/load the whole workspace as a local JSON file. Fully client-side; times are best-effort normalised and no verdict is given.

## [1.8.2] - 2026-08-06

### Fixed

- Removed a no-op string replacement in the Email Header Parser's MIME encoded-word decoding (it replaced `iso-8859-1` with itself); charset decoding is unchanged. Resolves a CodeQL `js/identity-replacement` alert.
- Made the build-time `<script>` extraction in the theme-asset generator (used only to hash our own inline bootstrap for the CSP) tolerant of tag casing, attributes, and whitespace. The computed CSP hash is unchanged. Resolves a CodeQL `js/bad-tag-filter` alert (a false positive here, since the script parses only our own controlled `index.html`, but hardened anyway).

## [1.8.1] - 2026-08-06

### Fixed

- The theme and language pickers in the top bar are now readable in the dark themes: their native dropdown option lists used a transparent (white) background under the themes' light text, making the options unreadable. The controls and their option lists now use a solid themed background.
- The I/O editor text (tool input and output) is now readable in every theme's light mode. The Terminal theme still forced light editor text, a leftover from when it kept a dark editor well in light mode, which was unreadable on the now-light editor surface; the editor now simply follows the theme's primary text color in all themes and modes.

## [1.8.0] - 2026-08-04

### Added

- Themes are now fully first-class plugin content, on par with tools: a plugin can provide a complete theme (its light and dark token records), and the theme's CSS is generated from those records at build time and shipped as a normal self-hosted stylesheet, so a plugin theme actually renders without hand-editing the global styles. The plugin authoring guide (`docs/PLUGINS.md`) documents this, and `examples/example-plugin/` illustrates a plugin that provides both a tool and a theme.

### Changed

- The four built-in themes (Terminal, Slate, Frost, High contrast) are now generated from their plugin theme definitions instead of hand-written CSS blocks, with an automated test asserting the generated CSS is byte-for-byte identical to the previous values, so the existing themes are visually unchanged. The Content-Security-Policy is unchanged (the theme-name allowlist in the boot script is derived from the registered themes, with its hash updated accordingly).

## [1.7.1] - 2026-08-04

### Added

- The sidebar tool categories are now collapsible: each category header is a keyboard-accessible disclosure with a chevron, its expanded/collapsed state is remembered across visits, the category containing the active tool stays expanded, and filtering temporarily expands the categories that have matches. This keeps the navigation manageable as the tool set grows.

## [1.7.0] - 2026-08-03

### Added

- Plugin capabilities are now tied to the Content-Security-Policy by a build-time guard: a plugin declares the extra capabilities it needs (currently `wasm` → `wasm-unsafe-eval`), and the build fails if the shipped CSP does not match exactly what the enabled plugins require: no missing directive that would break a capability, and no unjustified eval-like directive. Capabilities are the single source of truth for the CSP's eval-like exceptions.
- An Open-source / Licenses page (`/licenses`, linked from the sidebar) listing each enabled plugin's name, version, and SPDX license, noting that the core is MIT and third-party plugins may differ.
- A plugin authoring guide (`docs/PLUGINS.md`) covering the manifest shape, discovery, the `soc-tools.config.ts` enable/disable, the enforced validation rules, the capability/CSP relationship, and the client-side constraints.

### Security

- The production build no longer bundles Vite's `fetch()`-based module-preload polyfill, and a build-artifact test asserts the built `index.html` contains no module-preload/preload links and that the shipped CSP keeps `connect-src 'none'`, so a future change cannot silently reintroduce a runtime network path.

### Fixed

- The Licenses page shows the current application version for the core plugin instead of a stale hardcoded value.

## [1.6.1] - 2026-08-03

### Fixed

- IOC Extractor now recognises compressed IPv6 addresses that start or end with `::` (e.g. `::1`, `fe80::`) and IPv4-mapped forms (`::ffff:192.0.2.1`), which were previously dropped.
- URL decoder (full mode) preserves userinfo (username/password) and decodes query keys and values independently, so an encoded `%26` inside a value is no longer turned into a query separator and credentials are no longer silently lost.
- SIEM Query Wizard: Sigma and Wazuh output now represent `not_equals` and the AND/OR combinator instead of emitting everything as positive equality (an OR combined with `not_equals` emits a coarser skeleton with an explicit "review required" note). Field names, data sources, and time expressions are validated per dialect and replaced with a clearly-marked placeholder when unsafe, so a crafted identifier can no longer become unintended query syntax when the starting query is pasted into a SIEM.
- Certificate Inspector derives elliptic-curve key sizes from the curve OID (a P-256 key now reports 256 bits, not 252) and rejects out-of-range certificate dates instead of silently normalising them.
- Timestamp converter rejects negative FILETIME values (FILETIME is unsigned); Unix timestamps still accept negatives.

### Security

- The JSON Formatter's validation error no longer echoes an excerpt of the input; it reports only the line, column, and parser reason, so pasted secrets are not reflected back into an error message.

## [1.6.0] - 2026-08-03

### Added

- Build-time plugin architecture. Tools and themes are now provided by plugins that are auto-discovered at build time and validated before the app initializes: a plugin manifest declares its id, version, SPDX license, targeted plugin-API version, the tools/themes it provides, and its own English/Dutch messages. The build fails fast if any plugin is invalid (duplicate id or route, missing translations, incompatible API/core version, malformed shape). The 22 existing tools are shipped as the first-party "core" plugin, so nothing changes for users: routes, ids, and behavior are identical.
- `soc-tools.config.ts` lets a self-hoster enable or disable tools by id without patching the core; a disabled tool disappears from the catalog, navigation, and router with no dead route. Missing config enables everything (fail-safe).
- Per-tool runtime error isolation: an error inside one tool now shows a contained message instead of taking down the whole app.

### Security

- Plugin validation is enforced at startup (not only in tests), so a malformed or incompatible plugin cannot ship silently.
- The plugin message-merge is hardened against prototype pollution: `__proto__`, `constructor`, and `prototype` keys are rejected at every level, merges use null-prototype objects, and required-key checks use own-property lookups so inherited keys cannot satisfy them.

## [1.5.2] - 2026-08-03

### Security

- The JavaScript Deobfuscator's QuickJS sandbox now enforces a fixed resource policy: CPU-time, memory, and stack limits are validated and clamped to safe bounds inside the sandbox and the worker instead of trusting caller-supplied values, and the worker rejects malformed or oversized requests. The normal in-app path is unchanged; this removes a way for other in-bundle code to request unbounded sandbox resources.

## [1.5.1] - 2026-08-03

### Fixed

- Tool form controls (inputs, selects, textareas) were referencing CSS custom properties that were never defined, so their backgrounds and borders were dropped and the fields could be nearly invisible, worst in the Terminal theme. The aliases are now defined against real theme tokens, so every tool's fields render clearly in all four themes and both light and dark modes. Native `<select>` dropdowns are now legible in every theme.
- The Terminal theme no longer keeps a dark editor well in light mode; its light mode now uses light panels like the other themes, so every tool looks right in Terminal light.
- The SIEM Query Wizard now renders its form on normal themed surfaces instead of the dark I/O well (which was unreadable in light mode), with the intent scenarios and SIEM dialects shown as clearly-bordered, selectable tiles, tidier spacing, and a centered working column.

### Added

- The running application version is shown in the sidebar, under the local-processing note.

## [1.5.0] - 2026-08-03

### Changed

- SIEM Query Wizard redesigned into a genuine guided, step-by-step flow: choose an intent scenario, pick one target dialect, build conditions with a live preview, set a time window, and land on a result screen showing the query for the chosen dialect with a quick dialect switcher, Sigma/Wazuh skeletons in an expander, and jump-back "edit" actions. A `Wizard | Snel` toggle keeps a fast one-step scratchpad for pasting an IOC list or a single field/value. Navigation is non-linear (completed steps stay editable), each step validates with an inline reason, absolute time ranges are checked, and the last-used dialect is remembered locally. The query-generation logic is unchanged; honest limitations (grep/Sigma/Wazuh drop parts of the spec; nothing connects or runs) are stated throughout.

## [1.4.0] - 2026-08-01

### Added

- JSON Formatter & Inspector: pretty-print (2/4/tab indent) or minify JSON, validate with a precise line:column error and excerpt, sort keys recursively, format newline-delimited JSON (JSONL/NDJSON) with a record count, flatten to dotted leaf paths for nested-log triage, escape/unescape JSON string values, and see size/depth/key statistics. String values that look like Base64 or a JWT are decoded as an informational preview only: nothing is executed, verified, or classified.
- Certificate (PEM / X.509) Inspector: parse a PEM or Base64 X.509 certificate locally with a self-contained ASN.1/DER reader: subject/issuer distinguished names, validity window (UTC and Europe/Amsterdam, with a factual days-remaining note), serial, signature and public-key algorithms, key usage / extended key usage, Subject Alternative Names, basic constraints, SHA-1/SHA-256 fingerprints, and the OIDs of any extensions left undecoded. It is parse-only and informational: it does not verify the signature, chain, trust, or revocation and never contacts a CA, OCSP responder, or CRL.

## [1.3.0] - 2026-08-01

### Added

- Unicode & Homoglyph Inspector: inspect text character-by-character (code point, Unicode general category, script, ASCII), report the writing scripts present and flag mixed-script runs and common confusables, surface invisible/bidirectional/control characters with their positions, show NFC/NFKC normalization, and independently decode backslash/percent/HTML-entity escapes and Punycode (IDN) hostnames. Factual observations only, no verdict.
- Entropy & Byte Analyzer: measure Shannon entropy (bits/byte and normalized) and per-chunk sliding-window entropy of text or of decoded hex/Base64 bytes, with byte statistics (length, printable ratio, unique/null bytes, most/least common bytes) and plain guidance on what entropy ranges typically mean. Informational only.
- IP & CIDR Helper: calculate IPv4/IPv6 subnet details (network, broadcast, usable host range, netmask/wildcard, counts, compressed/expanded forms), classify an address (private, loopback, link-local, multicast, documentation, reserved, or global unicast), and check whether an address falls inside a CIDR range, all locally, no verdict.

## [1.2.4] - 2026-08-01

### Added

- Email Header Parser: paste a raw email header block and get a phishing-triage view: key fields (with MIME encoded-word decoding), the `Received` hop chain ordered origin→delivery with per-hop delays and timestamps in UTC and Europe/Amsterdam, a reported SPF/DKIM/DMARC/ARC authentication summary, and neutral indicator notes (From vs Return-Path/Reply-To domain, extracted IPs/domains). It is informational only: authentication results are self-reported by the receiving servers and there is no verdict.

## [1.2.3] - 2026-08-01

### Added

- SIEM Query Wizard: assemble observations (fields/operators/values, AND/OR logic, an IOC list, and a time window) and generate safely-quoted starting queries for Splunk SPL, Microsoft Kusto KQL, Elastic KQL, Elastic EQL, Lucene, and grep/regex, plus Sigma (YAML) and Wazuh (XML) detection-rule skeletons. A quick scratchpad path turns a pasted IOC list or field/value into quoted expressions instantly. It never connects to a SIEM. Every output is a starting point to adapt.

## [1.2.2] - 2026-07-31

### Added

- Windows Artifact Converters: a set of everyday Windows/AD converters: SID (binary ↔ string), GUID byte-order, FILETIME/AD timestamps, Chrome/WebKit time, Unix seconds/milliseconds, access-mask flag decoding, logon-type lookup, and integrity-level lookup. Time values are shown in UTC and Europe/Amsterdam.

## [1.2.1] - 2026-07-31

### Added

- Strings Extractor: pull readable ASCII and UTF-16 (LE/BE) strings (with byte offsets) out of an uploaded file or pasted hex/base64 bytes, surface any URLs, paths, and other indicators found inside, and export as CSV/JSON. Everything is read locally; nothing is uploaded.

## [1.2.0] - 2026-07-31

### Added

- JavaScript Deobfuscator: peel common obfuscation (base64/hex/unicode escapes, `String.fromCharCode`, string concatenation, the Dean Edwards packer) statically as data, plus an opt-in, isolated QuickJS-WASM sandbox (run in a Web Worker, no host bindings, CPU/memory/stack limited) that reveals JSFuck and dynamically-built payloads by capturing them as text without executing them.

### Security

- The Content-Security-Policy `script-src` now includes `'wasm-unsafe-eval'`, only so the sandbox's WebAssembly VM can be instantiated. `unsafe-eval`/`unsafe-inline` remain absent and `connect-src 'none'` is unchanged; the QuickJS build embeds its WASM, so nothing is fetched at runtime.

## [1.1.0] - 2026-07-31

### Added

- IOC Extractor & Normalizer: extract, validate, deduplicate, and normalize indicators (IPv4/IPv6, domains, URLs, MD5/SHA-1/SHA-256, emails, CVEs, Windows paths and registry keys) from free text, with defang/refang, per-type grouping, source line numbers, and CSV/JSON export. Recognition is kept separate from validation, and nothing is labelled malicious.
- PowerShell EncodedCommand Decoder: recognise `-e`/`-enc`/`-EncodedCommand`, decode the Base64 payload as UTF-16LE, and show the script alongside a hex/bytes view, printable strings, extracted indicators/cmdlets, and a best-effort de-obfuscation view. It decodes only, and never executes anything.
- Windows Event XML Parser: turn pasted Windows Event XML (Event Viewer / Sysmon) or exported JSON into a structured triage summary: key fields highlighted (Event ID, provider, computer, user/SID, process/parent, command line, timestamps in UTC and Europe/Amsterdam) plus a full captured-field table. XML is parsed with the browser's DOMParser (XXE-safe).
- Windows Command-Line Analyzer: break a pasted command line into executable, tokenized arguments, interpreter flags (with explanations), environment variables, indicators, and LOLBin recognition, decoding any inline `-EncodedCommand`, all as informative hints, never a verdict.
- Zeek/Suricata Log Explorer: load pasted Zeek (TSV/JSON) or Suricata EVE JSON, auto-detect the format, summarise unique hosts/domains/JA3 fingerprints and top flows, normalise timestamps to UTC, filter records with a small query grammar, and export the filtered rows as CSV/JSON.

### Fixed

- IOC domain recognition no longer accepts common file extensions (`.exe`, `.dll`, `.sct`, …) as a domain TLD, so file names like `regsvr32.exe` are no longer misread as domains.

## [1.0.0] - 2026-07-31

### Added

- Six new tools: Hex, URL encode/decode, JWT inspection (no signature verification), Hash (MD5 + SHA-1/256/384/512 via Web Crypto, labelled where non-cryptographic), Defang/refang IOCs, and a Timestamp converter (Unix, Windows FILETIME, human date-times in UTC and Europe/Amsterdam), each with test vectors.
- Modular theme system with four built-in themes (Terminal, Slate, Frost, High contrast), each with dark and light modes, switchable from the top bar and designed so future plugins can register their own.
- Inline-SVG tool icons, a console-style home landing, and a terminal-style input/output surface for tools.
- Strict production Content-Security-Policy (no `unsafe-eval`/`unsafe-inline`) and security headers, shipped as `public/_headers` and a matching nginx snippet.
- GitHub Actions CI (typecheck, lint, tests, `npm audit`, build) with least-privilege permissions and commit-pinned actions, plus a Dependabot config.
- A no-network test proving the tools make no network calls, and a Content-Security-Policy smoke test against the production build.
- Docker self-hosting: a multi-stage image (nginx, non-root, healthcheck) that bakes in the security headers and SPA fallback, published to GHCR as a multi-architecture image (linux/amd64, arm64, arm/v7, arm/v6, including older Raspberry Pi models), plus a `docker-compose.yml`.
- An SPA deep-link fallback (`public/_redirects`) and a Deployment/Self-hosting guide in the README covering Cloudflare Pages, Netlify, Vercel, GitHub Pages, and Docker.

### Changed

- Redesigned the app shell into a two-pane analyst-console layout and replaced the theme control with a clear light/dark (sun/moon) toggle that follows the system preference by default.
- Enforced each tool's recommended input-size limit (previously only a warning) with debounced processing, and moved hashing into a cancellable Web Worker so large inputs cannot freeze the tab.
- Moved the build toolchain to Node 24 (LTS) and updated dependencies: Vite 8, Vue Router 5, Vitest 4, vue-i18n, and `@types/node`.

### Security

- Resolved the development-only dependency advisory in the ESLint toolchain; `npm audit` now reports no vulnerabilities.

## [0.1.0] - 2026-07-30

### Added

- Responsive Vue application shell with accessible theme, text-size, and language controls.
- Shared tool registry used to derive navigation and routes.
- Client-side Base64 and Base64URL encode/decode reference tool.
- English and Dutch interface translations.
- Unit and property-style tests for Base64 conversion.
- Threat model documentation (`THREAT_MODEL.md`).

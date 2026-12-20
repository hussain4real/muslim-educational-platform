# Muslim Educational Platform implementation plan

[Business Requirements Specification (BRS)](Muslim%20Educational%20Platform%20-%20Business%20Requirements.md) · Baseline 05ad5701 · Planning status only

[Session guidance](#where-to-run-the-work) · [Phase 0 inputs](#phase-0-input-review) · [Budget](#provisional-sizing-and-budget-in-usd) · [Bank transfers](#usd-transfer-workflow-and-defaults)

**Release objective.** An adult or parent can choose a suitable program in English or Arabic, complete any required assessment, pay once or subscribe, and start a recording or join a scheduled class. Staff can run the entire service from the dashboard. Children’s records remain private throughout.

## Delivery sequence

See the [stack and dependency register](#stack-and-dependency-register) and [R2 staging matrix](#cloudflare-r2-integration-and-staging-proof) before infrastructure work.

| Phase | Scope | Tasks |
|---|---|---:|
| [0](#phase-0) | Scope, professional boundaries and commercial proposal | 9 |
| [1A](#phase-1a) | Visual identity, intuitive navigation and interactive prototypes | 10 |
| [1B](#phase-1b) | Application foundation and bilingual interface | 9 |
| [1C](#phase-1c) | Accounts, family permissions and staff verification | 8 |
| [1D](#phase-1d) | Public website, catalog and provider discovery | 9 |
| [1E](#phase-1e) | Placement, intake and individual beneficiary plans | 8 |
| [1F](#phase-1f) | Enrollment, subscriptions and one-time payments | 8 |
| [1G](#phase-1g) | Live booking and external classrooms | 8 |
| [1H](#phase-1h) | Recorded courses and blended learning | 7 |
| [1I](#phase-1i) | Daily operations, email and basic reporting | 8 |
| [1J](#phase-1j) | MVP acceptance, deployment and owner handover | 10 |
| [2A](#phase-2a) | Advanced assessment, library and verifiable certificates | 7 |
| [2B](#phase-2b) | Enhanced family dashboard and developmental follow-up | 7 |
| [2C](#phase-2c) | Provider operations and financial reporting | 5 |
| [2D](#phase-2d) | Campaigns, referrals and conversion measurement | 5 |
| [3A](#phase-3a) | Dedicated iOS and Android applications | 5 |
| [3B](#phase-3b) | Educational assistant and interactive practice | 5 |
| [3C](#phase-3c) | Additional markets, languages and specialist tools | 5 |

Phase 0 is the pre-development proposal in §20. The 17 lettered phases break down the three contractual releases in §17. There are 18 planning sections and 133 unchecked tasks including preparation and the 18 owner administration checks. The numbers below refer to the numbered priorities within each BRS release.

| BRS §17 release | Priority numbers → responsible phase |
|---|---|
| One | 1 → 1A, 2 → 1B, 3–4 → 1D, 5–7 → 1C, 8 → 1D and 1H, 9 → 1G and 1H, 10–11 → 1G, 12–13 → 1F, 14–16 → 1I, 17–19 → 1E, 20–21 → 1D, 22 → 1J |
| Two | 1–5 → 2A, 6 → 2B, 7 → 2D, 8 → 2B, 9 → 2A, 10–13 → 2B, 14 → 2C |
| Three | 1 → 3A, 2–5 → 3B, 6–7 → 3C |

## How to execute this plan

- Phase 0 establishes the working baseline before development. Carry unresolved live-service checks forward to the affected rollout. Independent work can proceed from documented assumptions. Phases 1A–1J together deliver BRS Phase One. Approve the production rollout within 1J after the staging checks. Close 1J after production smoke tests and owner handover. Begin 2A–2D after launch and market validation. Phase 3 work requires separate scope and funding. Standalone apps are excluded from the MVP budget.
- The development lead coordinates technical work across phases. Dependencies indicate what must be ready for integration. Design, sandbox investigations and test preparation can overlap. After 1D, prototype 1E–1G in parallel against agreed sample records. Accept them in order. Define eligibility, pending order, reservation and expiry states together before parallel work. Close 1F against the reservation contract and verify real seat allocation in 1G. Begin email, measurement and test work with the first feature that needs it.
- Check each item in the same change that implements it once the item works and its relevant checks pass. Append a PR or commit and test evidence to the line. Split partial items. Reopen regressions. For conditional work, record the decision and leave excluded implementation unchecked with a reason. Never count excluded scope as delivered.
- Close a phase only when all applicable work and acceptance criteria pass. Record approver, build, environment, date, evidence and any deferred scope beneath that phase. Use synthetic records in demonstrations. Keep credentials and private evidence outside Git.
- At baseline 05ad5701 the project has a welcome route, a version endpoint, a user model, session middleware and starter feature tests. Neither required Spatie module is declared. No product capability is credited as complete. Technical choices and numeric quality targets below are proposals for confirmation in Phase 0. The BRS supplies the release priorities.

### Decision owners and delivery rules

The **development lead (the requester)** directs technical development and approves visual design. The **platform owner** manages nontechnical administration, content, pricing, bank instructions, vendor accounts and business policies through the portal. The owner is a lawyer and takes responsibility for professional and privacy review. Record the jurisdiction, service, evidence, reviewer, date and limits of each decision. Seek appropriately qualified input where authority or expertise is missing. No approval, provider qualification or cross-border authorization is implied.

For each phase, follow its execution order and task IDs. Task numbers are stable references. Follow the listed sequence except where the phase order specifies otherwise. Design each final portal task alongside its underlying feature and test it before phase closure. In 1A run 1A.10 before participant testing. In 1F create the 1F.8 settings before 1F.3. Test one permitted operation, invalid input, denied direct request, stale edit and audit entry for each administrative mutation. Use server-side policies and validation, version checks for conflicting writes, transactions for multi-record changes and an append-only history with actor, time, scope, reason and redacted change summary. Keep private files, full bank values and secrets out of logs. Recheck permissions when background work executes. Separate technical configuration and credentials from business settings.

**Recommended technical defaults.** Keep the existing Go and Inertia stack, managed Postgres, private R2 and the two pinned Spatie modules. Use database constraints for booking and ledger uniqueness, integer USD cents, UTC instants with IANA zones, English fallback for the interface and explicit translation checks before publishing. Prefer accessible CSS/SVG effects and existing packages. Start with a sandbox mail sink, classroom test double and synthetic data. Use approved meeting links as the initial external classroom path under §7, then validate automation against the selected provider. Optional vendors and unapproved pilots stay disabled. Keep required external checks open when only mocks are available.

**Evidence handoff.** Give the next session the revision, affected task IDs, commands and outcomes, synthetic fixture names, unresolved authorization or access, and exact remaining check. Use the same build for acceptance or repeat the impacted tests. Track software readiness separately from operational permission to launch.

### Where to run the work

**Prefer a Codex cloud session.** This means the workspace where Codex edits files and runs checks. Laravel Cloud is the planned application host. Cloudflare R2 stores media. Access to one does not grant access to either of the others. This plan grants no authority to change services or handle funds.

**Check inputs before starting.** At review, the detached worktree and original checkout shared commit `05ad5701`. Both plans were untracked. The BRS existed only in the original checkout and was also untracked. A checkout of that commit alone lacks both documents. Verify the intended repository, branch, revision, `AGENTS.md`, project skills and current copies of both documents in the cloud session. Supply missing documents through an approved attachment or repository update. Do not assume that a cloud session can read the Mac’s paths or unsaved edits. Updating those two local files directly requires a local session unless they have been explicitly exposed to the session.

**Read each phase table by task ID.** A range includes both ends. The first column assigns each task or separates its preparation from delivery. The classification covers the active scope below. Existing phase dependencies and acceptance tests still apply.

- **Cloud** means all technical work in that row can run remotely once its inputs are available. Verify the tools actually needed, such as Go 1.27, matching framework docs, Node and locked dependencies, isolated Postgres, workers, browsers, fonts and synthetic fixtures. Their presence in a future session is unverified.
- **Cloud with access** means write code, fixtures, test doubles and documentation in cloud first. Finish the named external checks there only with verified network access, service permissions and authorized test resources. Cloud availability of Git access, Laravel Cloud, Cloudflare, design, mail, analytics and other plugins or authenticated accounts is unverified. A local plugin login does not establish cloud access. A mock does not prove integration.
- **Local** identifies only the part tied to an actual machine, file, device, private network or interactive login. Use an authorized remote equivalent where it meets the same test. If neither environment has access, record the missing prerequisite. Switching sessions alone cannot supply it.
- **Human input** is separate from session location. Reviewers can participate remotely. Decisions, real-user observations and approvals remain with their named owners. A cloud-ready task can still be waiting for them. The Cloud row covers code and isolated tests. If a task also appears in the access row, its live verification remains separate. Record evidence against the same revision before checking an item. Do not copy credentials, private records or banking data into the plan or handoff.

### Current scope takes precedence over retained BRS wording

The owner’s latest instructions govern execution. Use the original task IDs and the BRS variance below for traceability. Apply these changes wherever older wording conflicts, including package suggestions, prerequisites, estimates and release checks.

| Affected work | Current direction |
|---|---|
| 0.1, 0.4, 1C–1E, 1G, 3C | The person using the platform is in Egypt. Enrollment is worldwide. Use Egypt and a second time zone in tests. Do not infer the operator’s legal domicile, receiving bank, data location or an Egypt-only enrollment restriction. Apply country-specific checks to the restricted service or transaction. Phase 3C adds localized services and languages. |
| 0.5, 0.7, 1F and dependency register | **USD and bank transfer only for now.** Continue classroom research. Defer payment-provider comparison, sandbox trials, checkout SDKs, payment webhooks, card collection, automatic debits and gateway costs. Do not select or configure a payment provider. Use synthetic transfers for tests. |
| 1A.4, 1D.3, 1D.7, 1F.1–1F.2 | Show USD total, payer, learner, order reference, proposed transfer instructions, expected review time and pending status. Explain how renewals work before the customer commits. |
| 1F.3–1F.7, 1G.2, 1H.2 | Apply the manual workflow in 1F. Withhold paid access until verification. Test a delayed transfer after a seat hold expires. Never promise a seat solely on submission of evidence. |
| 1I.4–1I.7, 2C, 2D, 3A | Notify and report pending, confirmed, rejected and refunded amounts separately. Use USD statements and verified transfers for revenue, credits and referral eligibility. Defer 2C’s second-currency scenario. Mobile journeys inherit the current payment scope pending store review. |
| 1J.1, 1J.7–1J.9, §19 row 6 | Use the transfer acceptance test in 1F. Train staff in matching and exceptions. Rehearse recovery without duplicating grants. Record the changed acceptance basis and gateway deferral in handover. Never report a successful gateway test. |

**BRS variance.** §§10.1–10.3, 16 item 16, 17 Phase One items 12–13 and 20 item 7 describe subscriptions, electronic payments and gateway selection. Preserve subscription periods, one-time purchases, financial records and confirmations. Gateway-specific obligations are deferred under the owner’s instruction. For §19 item 6 use a simulated transfer matched to the ledger. Record this substitution explicitly when reviewing §17 and §19 acceptance. The original electronic gateway requirement remains outstanding until separately reinstated and tested or formally removed from the BRS.

### Engineering and validation rules for every phase

Use the existing Laravel for Go, Inertia, React, TypeScript and Tailwind project. Read the installed version’s guides through the repository skills before choosing APIs. Put routes in `routes/`, resource handlers in `handlers/`, policies beside models, forward migrations and factories in `database/`, and pages in `resources/js/pages/`. Keep business rules callable independently of page rendering for future mobile clients. Register services and background work through the existing bootstrap conventions.

For each workflow, specify the actor, authorized record, state change, failure recovery, audit event and notification. Validate on the server. Test HTTP behavior in `tests/feature/`, exercise background jobs directly and fake external effects before staging integration. Run `go test ./...`, `go vet ./...`, `npm run types:check`, `npm run check` and `npm run build` for release candidates. Record results against the tested revision.

Maintain two unrelated families, siblings, an adult learner, assigned and unassigned staff, an expired credential, a restricted administrator and a full administrator as fixtures. Test every private operation with an allowed actor and a denied actor, including direct URLs, downloads and exports. Check both languages, keyboard operation, small screens, empty results, slow requests, errors and retries on each new screen.

## Stack and dependency register

**Hosting decision.** Use Laravel Cloud for staging and production. Use Spatie’s Go Media Library for file associations and conversions, Cloudflare R2 for durable bytes, and Spatie’s Go Permission package for roles and capabilities. No installation, infrastructure change or deployment is part of this planning document.

### Existing project · retain unless a tested change is necessary

Versions below come from [go.mod](../go.mod), [package.json](../package.json), [package-lock.json](../package-lock.json) and [bootstrap/app.go](../bootstrap/app.go). Frontend versions are lockfile resolutions. A declared dependency does not establish a running service.

| Phase | Present dependency | Purpose |
|---|---|---|
| 1B onward | Go 1.27, `go.laravel.com` v0.4.0 | Application runtime, HTTP routing, validation, database, migrations, services, queues, scheduler, storage and tests. Only direct Go module today. |
| 1B–1I | `go.laravel.com/db/postgres`, indirect `github.com/jackc/pgx/v5` | Registered PostgreSQL driver. Use managed Postgres for transactional data, constraints and reporting. |
| 1B–1C | `go.laravel.com/auth`, `go.laravel.com/inertia` | Existing session and Inertia middleware. User ID is int64. Build the account screens, verification, MFA and resource policies. |
| 1A–1B onward | `react`, `react-dom` 19.3.1, `@inertiajs/react`, `@inertiajs/vite` 3.11.0 | Page rendering, navigation, forms and build integration. Keep private fields out of shared props. |
| 1A–1B onward | `tailwindcss`, `@tailwindcss/vite` 4.3.5 | Tokens, responsive layout, RTL styling and motion preferences. |
| 1B onward | `typescript` 5.9.3, `@types/react` and `@types/react-dom` 19.3.0, `@types/node` 22.20.5 | Typed components, page data and build configuration. |
| 1B onward | `vite` aliased to `@voidzero-dev/vite-plus-core` 8.3.8001, `vite-plus` 1.8.0, `@vitejs/plugin-react` 6.3.0, `laravel-vite-plugin` 3.2.1 | Bundling, React transforms, asset integration, formatting and linting. Preserve the override. Verify public metadata in returned HTML before deciding on SSR. |
| 1B onward | `concurrently` 10.0.7, Air v1.67.4 called by the dev script | Local development server, worker and reload only. Select Node 24.11+ within 24.x for builds under the existing engine range. |

### Required Spatie Go modules · verified against release source

| Phase and BRS | Official module and proposed pin | What the source establishes | Remaining proof |
|---|---|---|---|
| 1B, 1D–1I, 2A–2B · §§5–6, 9, 11–12, 16 | [`github.com/spatie/laravel-medialibrary-go`](https://github.com/spatie/laravel-medialibrary-go/tree/v0.1.4) v0.1.4 | [Tagged manifest](https://github.com/spatie/laravel-medialibrary-go/blob/v0.1.4/go.mod) matches Go 1.27 and Laravel Go v0.4.0. [Storage implementation](https://github.com/spatie/laravel-medialibrary-go/blob/v0.1.4/storage.go) uses framework storage. | Exercise migrations on Postgres, named R2 disks, private downloads, conversion workers, temporary files and large uploads. |
| 1B–1C onward · §§8, 15–16 | [`github.com/spatie/laravel-permission-go`](https://github.com/spatie/laravel-permission-go/tree/v0.1.5) v0.1.5 | [Tagged manifest](https://github.com/spatie/laravel-permission-go/blob/v0.1.5/go.mod) matches Go 1.27 and Laravel Go v0.4.0. [Setup](https://github.com/spatie/laravel-permission-go/blob/v0.1.5/docs/installation-laravel.md) describes database grants and web guard. Existing integer IDs fit the default approach. | Exercise schema, role seeding, policy integration and revocation across Cloud instances, jobs and active sessions. |

**Compatibility conclusion.** Both are official Spatie Go repositories with matching declared requirements. The [Laravel Cloud Go guide](https://laravel.com/cloud/docs/deploy-guides/laravel-go) supports this project’s module and Go version. The [framework S3 guide](https://github.com/laravel/go-framework/blob/v0.4.0/docs/filesystem.md#s3-compatible-disks) explicitly covers Cloudflare R2. This supports the integration design. Package-specific Cloud certification and successful execution on this project remain unverified. No PHP Composer packages or PHP configuration steps apply.

#### Required integration work in 1B–1C

1. Register each package explicitly through the application bootstrap following the tagged instructions. Review forward migrations, table names, indexes and foreign keys against a fresh and populated Postgres database. Verify the combined dependency graph retains the intended framework version.
2. Override the [Media Library defaults](https://github.com/spatie/laravel-medialibrary-go/blob/v0.1.4/docs/installation-setup.md). The package defaults to `public`, 10 MiB and queued conversions. Set `MEDIA_DISK` to the private disk explicitly. Restrict public storage to approved marketing assets. Keep private derivatives private. Test anonymous reads of originals, previews and thumbnails.
3. Define collections for provider credentials, public portraits, course content, assessment audio, child files, reports and exports. Define MIME rules, per-collection size limits, malware checks, lifecycle and deletion rules. For sensitive records serve through a policy-checked route. A previously issued signed URL can survive permission withdrawal.
4. Test conversion dependencies [image-go](https://github.com/spatie/image-go) v0.1.1, [image-optimizer-go](https://github.com/spatie/image-optimizer-go) v0.1.0 and [temporary-directory-go](https://github.com/spatie/temporary-directory-go) v0.1.0 pulled by Media Library. Check the [package CI dependencies](https://github.com/spatie/laravel-medialibrary-go/blob/v0.1.4/.github/workflows/ci.yml) against each chosen conversion, including ImageMagick, FFmpeg and Ghostscript where needed. Confirm codecs, binaries, worker memory, writable scratch space and cleanup. Defer unsupported optimization or use a reviewed worker. Verify resumable video ingestion, range playback and transcoding separately.
5. Seed granular abilities via [Permission](https://github.com/spatie/laravel-permission-go/tree/v0.1.5). Map the five account types to least-privilege grants. Keep guardian links, assignments, scope exceptions, consent and publication status as separate resource checks. Deny overriding those checks through a broad admin role. Test revocation on another instance and a queued export.
6. In Laravel Cloud verify separate environment keys, frontend build before Go compilation, binary startup, `/up`, one migration step, managed Postgres, private and public R2 storage separation, shared session state, queues, scheduled tasks, logs and alerts. Check backups cover both database and objects. Test redeploy persistence and recovery. Confirm managed worker support for the selected queue connection and scheduled commands. Use managed Valkey only if shared cache or lock requirements justify it.

### Other Spatie Go candidates by phase

These are alternatives to assess, not an installation list. Each link goes to the official module manifest. Prefix the displayed repository name with `github.com/spatie/` for the module path. At review, the linked main branches declare Go 1.27. The Laravel-prefixed modules also require `go.laravel.com v0.4.0`. Standalone modules declare no direct Laravel dependency. This is manifest-level evidence only. Before adoption pin a release, check license and maintenance, inspect its dependencies, compile it with both required packages and validate on Cloud. Prefer existing framework functionality when sufficient.

| Phase | Verified Go sources | Purpose and selection test |
|---|---|---|
| 1B | [laravel-health-go](https://github.com/spatie/laravel-health-go/blob/main/go.mod), [laravel-schedule-monitor-go](https://github.com/spatie/laravel-schedule-monitor-go/blob/main/go.mod) | Optional dependency and scheduler probes beyond /up. Test stale schedule detection across instances. |
| 1B, 1J | [laravel-backup-go](https://github.com/spatie/laravel-backup-go/blob/main/go.mod), [db-dumper-go](https://github.com/spatie/db-dumper-go/blob/main/go.mod) | Conditional supplemental backups. Check pg_dump availability, R2 coverage, separate destination and restore. Prefer managed database recovery plus independent object recovery. |
| 1B, 1J | [laravel-csp-go](https://github.com/spatie/laravel-csp-go/blob/main/go.mod), [lighthouse-go](https://github.com/spatie/lighthouse-go/blob/main/go.mod) | Evaluate content policy for Inertia, checkout and meeting embeds. Run browser audits in CI only. |
| 1C | [laravel-activitylog-go](https://github.com/spatie/laravel-activitylog-go/blob/main/go.mod), [laravel-suspicious-login-go](https://github.com/spatie/laravel-suspicious-login-go/blob/main/go.mod) | Prefer redacted admin history. Optional unusual-login warnings require trusted proxy and privacy review. Neither enforces MFA. |
| 1D | [laravel-translatable-go](https://github.com/spatie/laravel-translatable-go/blob/main/go.mod), [laravel-sluggable-go](https://github.com/spatie/laravel-sluggable-go/blob/main/go.mod) | Consider JSON model translations and locale-aware public slugs. Verify Postgres search, Arabic uniqueness and stable redirects. |
| 1D | [laravel-sitemap-go](https://github.com/spatie/laravel-sitemap-go/blob/main/go.mod), [robots-txt-go](https://github.com/spatie/robots-txt-go/blob/main/go.mod), [schema-org-go](https://github.com/spatie/schema-org-go/blob/main/go.mod) | Generate public discovery files and structured data. Validate both locales and exclude private routes. |
| 1D | [laravel-query-builder-go](https://github.com/spatie/laravel-query-builder-go/blob/main/go.mod), [laravel-site-search-go](https://github.com/spatie/laravel-site-search-go/blob/main/go.mod), [laravel-tags-go](https://github.com/spatie/laravel-tags-go/blob/main/go.mod) | Optional allowlisted directory filters, public search and library taxonomy. Start with Postgres queries. Keep private records outside indexes. |
| 1D | [laravel-markdown-go](https://github.com/spatie/laravel-markdown-go/blob/main/go.mod), [laravel-honeypot-go](https://github.com/spatie/laravel-honeypot-go/blob/main/go.mod) | Optional article rendering and spam controls. Sanitize rendered output and retain throttling. |
| 1D, 2D | [laravel-analytics-go](https://github.com/spatie/laravel-analytics-go/blob/main/go.mod) | Optional Google Analytics reporting after provider selection. Event collection and consent require separate implementation. |
| 1D, 2D | [laravel-feed-go](https://github.com/spatie/laravel-feed-go/blob/main/go.mod), [laravel-og-image-go](https://github.com/spatie/laravel-og-image-go/blob/main/go.mod), [laravel-missing-page-redirector-go](https://github.com/spatie/laravel-missing-page-redirector-go/blob/main/go.mod), [laravel-responsecache-go](https://github.com/spatie/laravel-responsecache-go/blob/main/go.mod) | Defer feeds, generated social images, legacy redirects and caching until required. Check renderer dependencies. Never cache personalized pages publicly. |
| 1F | [laravel-stripe-webhooks-go](https://github.com/spatie/laravel-stripe-webhooks-go/blob/main/go.mod), [laravel-webhook-client-go](https://github.com/spatie/laravel-webhook-client-go/blob/main/go.mod) | Deferred historical candidates only. Do not add payment SDKs or webhook receivers for the manual transfer release. |
| 1G | [calendar-links-go](https://github.com/spatie/calendar-links-go/blob/main/go.mod), [opening-hours-go](https://github.com/spatie/opening-hours-go/blob/main/go.mod) | Optional calendar links and recurring availability. Verify DST, private link exclusion and exceptions. Postgres owns reservations. |
| 1I | [simple-excel-go](https://github.com/spatie/simple-excel-go/blob/main/go.mod), [laravel-pdf-go](https://github.com/spatie/laravel-pdf-go/blob/main/go.mod), [browsershot-go](https://github.com/spatie/browsershot-go/blob/main/go.mod) | Prefer XLSX writer and PDF templates. Test memory, Arabic shaping and fonts. Default Browsershot requires Node, Puppeteer and Chrome. Evaluate a private Gotenberg service if Cloud lacks binaries. |
| 1I, 2D | [laravel-mailcoach-mailer-go](https://github.com/spatie/laravel-mailcoach-mailer-go/blob/main/go.mod), [laravel-mailcoach-sdk-go](https://github.com/spatie/laravel-mailcoach-sdk-go/blob/main/go.mod), [laravel-newsletter-go](https://github.com/spatie/laravel-newsletter-go/blob/main/go.mod) | Only for an approved compatible mail provider. Verify suppression and unsubscribe handling independently of transactional mail. |
| 1E, 1H | [url-signer-go](https://github.com/spatie/url-signer-go/blob/main/go.mod) | Skip additional URL signing. Use framework S3 signing and application authorization. |

### Remaining dependency decisions against the BRS

These are proposed packages or integrations, with versions and runtime compatibility pending selection. No matching official Spatie Go solution was established for the full workflows below. Avoid speculative dependencies.

| Phase · BRS | Proposed approach | Decision or test |
|---|---|---|
| 1A–1B · §§2, 16 | CSS transforms, SVG and transitions first. Consider `motion` for coordinated sequences, `lucide-react` for icons and `@radix-ui/react-dialog` for accessible dialogs. | Use `three` and `@react-three/fiber` only if approved 3D artwork requires WebGL. Check React 19 peers, lazy loading, low-end devices and static fallback. |
| 1B · §§2, 16 | `i18next` and `react-i18next` for UI catalogs, browser Intl for dates, numbers and currency, Go `time` and `time/tzdata` for zones. | Align locale keys with server messages. Check Arabic plurals, mixed scripts and DST. |
| 1B–1J · §§16, 19 | Existing Go tests, `@playwright/test`, `@axe-core/playwright`, optional `vitest` and `@testing-library/react`. | Use CI for browser dependencies, screenshots and accessibility. Retain human usability testing. |
| 1C · §§8, 16 | Framework session, verification, recovery, encryption and rate limits. Evaluate `github.com/pquerna/otp/totp` for administrator MFA. | Verify enrollment, replay prevention, recovery codes, throttling and lost-device recovery. |
| 1E, 1H · §§6, 9, 16 | Browser MediaRecorder, native video and audio, private scanning service. Consider `hls.js` only for adaptive playback. | Test codecs, moderation, captions, signed segments and browser support. Select an encoding service only after volume and privacy review. |
| 1F · §10 | Use application-owned Postgres orders, statement matching and Laravel Go notifications. No payment SDK. | Test manual approval, reversals and duplicate detection. Gateway work is deferred. |
| 1G · §§6–7 | Zoom or Google Meet via approved API, `net/http` and optionally `golang.org/x/oauth2`. | Check scopes, license, token refresh, attendance availability, recording defaults and outage handling. |
| 1I, 2B, 2D · §§13–15 | Laravel Go mail, notifications, queues and scheduling. Database inbox initially. Optional broadcasting and approved SMS or WhatsApp APIs. | Confirm sender, deliverability, consent and cost. Calculate analytics from permission-scoped Postgres queries. |
| 2A · §12 | Evaluate `github.com/skip2/go-qrcode` for verification codes using opaque references. | Review maintenance and scan printed bilingual certificates. Do not encode learner data. |
| 3A–3C · §17 | Choose mobile SDKs, push provider, speech recognition and assistant APIs during funded pilots. | Record exact packages, licenses, accessibility, retention and residency decisions before accessing any learner data. |

### Cloudflare R2 integration and staging proof

**Storage path.** Browser → authorized Laravel Go handler on Laravel Cloud → Spatie Media Library → Laravel Go S3 disk → Cloudflare R2. Postgres owns model associations and permissions. R2 stores bytes. Use [Laravel Go’s S3 configuration](https://github.com/laravel/go-framework/blob/v0.4.0/docs/filesystem.md#s3-compatible-disks) and [v0.4.0 driver](https://github.com/laravel/go-framework/blob/v0.4.0/storage/s3.go). No separate AWS SDK, Workers binding or PHP Flysystem adapter is needed for this path.

For future staging use `FILESYSTEM_DISK=s3`, `MEDIA_DISK=s3`, `AWS_BUCKET` set to the private environment bucket, `AWS_DEFAULT_REGION=auto`, `AWS_ENDPOINT=https://<ACCOUNT_ID>.r2.cloudflarestorage.com` and path style enabled via `AWS_USE_PATH_STYLE_ENDPOINT=true`. Confirm the [correct endpoint and bucket-scoped credentials](https://developers.cloudflare.com/r2/api/tokens/) for the selected jurisdiction. Keep `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in Laravel Cloud secrets for authorized server and worker processes only. Leave `AWS_URL` unset on the private disk. Codex plugin authorization does not provide application credentials.

The [v0.4.0 disk configuration](https://github.com/laravel/go-framework/blob/v0.4.0/config/filesystems.go) uses shared AWS environment names. If another service needs different AWS credentials or a different region, define a named R2 disk with dedicated secrets and point both defaults to that disk. Verify the resolved configuration in the web and queue processes without printing secrets. Confirm the conversions disk follows the original or is explicitly private. Never allow an environment override to send private derivatives to a public disk.

Use isolated staging and production buckets. Keep [public access](https://developers.cloudflare.com/r2/buckets/public-buckets/) disabled on private buckets, including r2.dev and public custom domains. If needed, configure a separate named S3 disk and bucket for approved public assets. Do not depend on per-object ACLs, S3 object tags or AWS versioning behavior. Keep classification and retention metadata in Postgres. Validate independent recovery of deleted objects.

| Workflow | [R2 S3 compatibility](https://developers.cloudflare.com/r2/api/s3/api/) and limits | Required staging evidence |
|---|---|---|
| Upload and inspect | PutObject and HeadObject supported. Laravel’s driver switches to multipart at 8 MiB. | Upload below, exactly at and above 8 MiB, plus a file exceeding the configured business limit. Compare length, MIME and application checksum. Include Arabic names and spaces. |
| Multipart | CreateMultipartUpload, UploadPart, CompleteMultipartUpload and AbortMultipartUpload supported. [R2 rules](https://developers.cloudflare.com/r2/objects/multipart-objects/) require equal non-final parts of at least 5 MiB. | Verify an exact multiple of 8 MiB and a shorter final part. Inject a failed part and check the driver attempts abort. Retry the complete upload and reconcile orphans if abort fails. Check Cloud request limits and worker memory. Server multipart does not establish browser resume support. |
| Read and seek | HeadObject and GetObject with Range support reads and seeking. | Test full download, valid partial response, invalid range, seeking and playback after expiry. Verify retrieved bytes. |
| Organize and remove | CopyObject, ListObjectsV2 and DeleteObject supported. Driver may stream a copy when server-side copy is unavailable. | Check escaped keys, paginated prefix listings, copy integrity before source deletion, private derivative cleanup, missing keys, repeated deletion and failed database writes. |
| Private delivery | [Presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) support GET, HEAD, PUT and DELETE on the S3 endpoint. R2 presigning requires the S3 API hostname. A public custom domain cannot replace that hostname. HTML form POST signing is unsupported. | Issue only needed methods. Verify expiration, method mismatch and tampered keys. Prevent URL logging. Use authorized streaming for child records requiring immediate revocation. Test cross-family denial on every route. |
| Optional direct upload | Use short-lived PUT to a unique quarantine key. [CORS](https://developers.cloudflare.com/r2/buckets/cors/) is needed for cross-origin browser requests. | Allow only approved origins, methods and headers. Test preflight, prohibited origin, replay and forged completion. Copy into a new server-only key, inspect and scan that exact copy, then attach it once. A replayed PUT must never replace accepted bytes. |

**Limits and remaining gaps.** The framework writer uses 8 MiB parts and caps a stream at 10,000 parts (78.125 GiB). Set a lower business limit consistent with the application, Cloud request limits and worker capacity. The driver attempts server-side copy only for matching endpoint and region and objects up to 5 GiB. Test streamed fallback without loading entire videos into memory. Treat multipart ETags as opaque and compare independent checksums. Verify single-range playback through the application, including HTTP 206 and invalid-range handling. Storage-level seeking alone does not provide the browser response.

Spatie’s [installation guide](https://github.com/spatie/laravel-medialibrary-go/blob/v0.1.4/docs/installation-setup.md) excludes Pro upload components. Budget the React uploader and verify ingestion of externally uploaded objects separately before enabling direct PUT. A presigned URL can be reused until expiry. Restrict sensitive downloads to policy-checked application requests and test new requests after revocation. CORS controls browser access and cannot replace authorization.

**Release condition.** In 1B test real staging R2 with synthetic content through the application and a separate worker. In 1C repeat denial checks after family or role changes. In 1E and 1H repeat for reports, audio, conversions and recordings. In 1I repeat with a queued export whose requester loses access before delivery. In 1J restore objects and metadata together, compare checksums and recheck access after redeploy. Keep unsupported paths disabled. No bucket settings, account access, signing behavior or runtime results have been verified in this planning task.

<a id="phase-0"></a>

## Phase 0 — Scope, professional boundaries and commercial proposal

**Goal.** Give the owner enough information to authorize development and budget each release.

**Description.** The development lead coordinates design, engineering, finance and professional review. Resolve launch assumptions before committing to integrations.

**Dependencies.** Use the BRS, current owner decisions, synthetic catalog and estimates below. Neither final content nor demand or budget confirmation blocks drafting.

**BRS references.** §§1–3, 7, 10, 16–20.

### Owner portal coverage across the BRS

Use this index to test the §8.5 administration dashboard. In each phase, deliver the relevant controls through the portal so routine changes require neither code changes nor database access. The numbered checklists and acceptance criteria below are the work record.

| Administrative area | Phase responsibilities |
|---|---|
| Students, beneficiaries, parents, instructors, specialists, qualifications and permissions | 1C manages people, links, approvals, suspension and delegation. 1E limits access by assignment. 1I verifies staff queues and audit history. |
| Programs, specializations, pages, languages, files and curricula | 1B provides the bilingual interface and storage. 1D manages publication, pricing and media. 1H manages lessons. 2A extends the library. |
| Tests, assessments, individualized plans and certificates | 1E owns intake and template controls. 2A adds grading, certificate administration and separate Ijazah authority. 2B adds plan versions and parent resources. |
| Scheduling, sessions, assignments and attendance | 1G manages providers, capacity, external links, exceptions and attendance. 1H ties blended learning to progress. |
| Currency, subscriptions, payments and pricing | 1D configures USD packages. 1F manages bank versions, evidence, manual matching, renewals and refund records. 1I reconciles receipts. 2C adds provider statements. 2D adds campaigns. |
| Reports, support, messaging, ratings and reviews | 1I manages tickets, moderation, notifications, exports and settings. 2B adds authorized threads. 2C completes analytics. |
| Handover and future controls | 1J tests independent ownership. 3A–3C inherit the portal’s access rules for mobile, educational pilots and localized services. |

### Phase 0 input review

| Input | Settled basis | Remaining work and timing |
|---|---|---|
| Audience and languages | BRS overview, §§1–3, 16–17. Children and adults worldwide, English default LTR and Arabic RTL. The requester identified Egypt as the user location. | Exercise worldwide signup and different time zones. The owner reviews actual restricted-service jurisdictions before offering those services. |
| Catalog and people | §§1–5, 8.5. Four specializations, editable by administration. The owner manages uploads and publishing. | Start with fictional bilingual examples for all four areas. No final catalog, named instructor list, bank data or production assets are required to build. Verify rights, translations, actual staff and eligibility only for launch offerings. |
| Learning and live delivery | §§6–7, 17. Live, recorded and blended delivery with an external classroom. | Build the link-based path and test double now. Identify an authorized provider account and verify attendance and recording options before live use. |
| Payments | §§4, 8.5, 10, 15, 17 and 20.7 plus the current USD transfer decision. | Build owner settings with synthetic values. The owner verifies receipt of international USD transfers, fees, reconciliation and terms before accepting money. See 1F. |
| Responsibility and approval | §§3.4, 7–8, 16, 18–20 plus the requester’s role assignments above. Source, data and accounts belong to the owner. | Development lead approves design. Owner documents the operating entity, applicable jurisdictions, professional eligibility, consent, retention, administrative delegates, support and warranty arrangements before the affected release. |
| Optional business rules | §§8, 10, 13–15, 17. Family plans, referral rewards, provider payment management and external messaging are conditional. | Keep off unless the owner approves rates, incentives or channels. Basic notifications, reporting and subscriptions remain in scope. |
| Sizing, schedule and cost | §§16, 18, 20.10–13 require estimates. No confirmed demand, deadline or budget was supplied. | Use the middle case below. The development lead refines engineering estimates. Owner reviews commitments before spending. |

### Provisional sizing and budget in USD

These are scenario calculations for planning, not measured demand, vendor quotes, a spending limit or authority to purchase. Active learners count distinct learners per month. Assume one in ten is online at peak and five learners per simultaneous class for estimating classroom capacity, with video meetings hosted externally. Individual appointments can increase the room count substantially.

| Scenario | Monthly learners | Peak web users | Concurrent rooms | MVP effort × assumed blended rate | MVP build | Services per month / year |
|---|---:|---:|---:|---|---:|---:|
| Low | 200 | 20 | 4 | 1,200 h × $30 | $36,000 | $150 / $1,800 |
| Middle | 500 | 50 | 10 | 1,500 h × $40 | $60,000 | $300 / $3,600 |
| High | 1,000 | 100 | 20 | 2,000 h × $50 | $100,000 | $600 / $7,200 |

Build sensitivity reflects staffing rates and integration complexity independently of traffic. The middle case allocates monthly allowances of $120 for application, database and workers, $40 for storage, media processing and recovery, $100 for classroom licenses and $40 for email and monitoring. Validate with [Laravel Cloud pricing](https://laravel.com/cloud/pricing), [R2 pricing](https://developers.cloudflare.com/r2/pricing/) and actual vendor terms. No gateway costs are assumed. Exclude course creation, teaching, administration, legal services, taxes, bank charges and ongoing engineering support. At the middle case, build plus twelve months of services is $63,600 before exclusions.

**Indicative effort by phase.** Assume 60 productive team hours per week and $40 per hour across engineering, design and QA. Each 60 hours equals one team-week. The baseline includes Phase 0. Calendar time can increase with external review, procurement or device access.

| Release | Phase allocations in hours | Effort / build estimate |
|---|---|---|
| Preparation and MVP | 0 = 60 · 1A = 120 · 1B = 120 · 1C = 150 · 1D = 150 · 1E = 120 · 1F = 180 · 1G = 150 · 1H = 150 · 1I = 120 · 1J = 180 | 1,500 h / 25 weeks / $60,000 |
| Enhanced experience | 2A = 240 · 2B = 180 · 2C = 120 · 2D = 60 | 600 h / 10 weeks / $24,000 additional |
| Technical expansion | 3A = 600 · 3B = 360 · 3C = 240 | 1,200 h / 20 weeks / $48,000 additional |

Re-estimate after the first tested course and transfer flow, before any vendor commitment, and after the first month of real usage. Measure peak concurrency, room license rules, stored video hours, delivery and conversion costs, support effort and outstanding transfers. Exercise 50 then 100 synthetic concurrent web users on approved staging. Start with a 30-minute steady load, under 1% unexpected errors, no duplicate grants or overbooking and p95 below one second for ordinary application requests excluding media and third-party waits. Propose daily backups, a 24-hour recovery point and a four-hour recovery time for rehearsal. Review tighter financial recovery and reconciliation needs before paid launch. Reprice mobile, AI and new-market operating costs before funding them.

### Execution order and session choice

Record decisions and assumptions first. Draft the proposal and permission matrix together. Separate the classroom sandbox and stakeholder review from design preparation.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 0.1–0.3, 0.6–0.8, 0.9 | Cloud | Draft scope, diagrams, concepts, assumptions and estimates from the BRS. Include the administrative duty map. |
| 0.4–0.5 | Cloud with access | Prepare the market review and run classroom trials with an authorized sandbox. Payment trials are deferred. |
| Local exception | Local only when needed | Only for private contracts or an interactive vendor login unavailable remotely. |

**Human input.** Owner reviews service scope and administration. Development lead approves design and technical targets.

### Implementation checklist

- [ ] 0.1 Record worldwide enrollment, Egypt-based use, English and Arabic, USD, child and adult profiles, the planning load and the owner’s responsibility for publishing.
- [ ] 0.2 Compare custom development on the existing stack with adapting an LMS. Price localization, protected records, booking, vendor lock-in and support for each.
- [ ] 0.3 Diagram users, family relationships, provider assignments, catalog, enrollments, sessions, plans, payments, files and audit history. Identify sensitive fields and retention owners.
- [ ] 0.4 Map each service and market to qualifications, license checks, review dates, consent authority, data handling and prohibited activities. Assign professional and privacy review to the owner. Document gaps and require evidence before enabling affected services.
- [ ] 0.5 Compare classroom options and test available sandbox accounts for attendance, recording, quotas and fallback links. Document the USD transfer workflow. Defer the BRS gateway comparison and payment trials.
- [ ] 0.6 Present bilingual concepts for home, discovery, program detail, checkout and each dashboard. Agree on usability, accessibility, speed, backup frequency, recovery time and acceptable data loss targets.
- [ ] 0.7 Estimate calendar duration, staffing, dependencies and separate costs per phase. Itemize hosting, email, media, storage, licenses, possible bank fees and monthly and annual totals at expected volumes.
- [ ] 0.8 Document source and data ownership, vendor account ownership, maintenance, warranty dates, response times and escalation contacts. Record decisions on family packages, payouts, referrals and messaging channels.
- [ ] 0.9 Map every §8.5 duty to a portal screen, authorized role, validation rule, audit record and acceptance case. Include content, USD pricing, bank instructions and delegated finance review.

**Deliverables.** Technical and financial proposal, concept boards, data diagram, market matrix, vendor comparison and decision log.

**Risks and controls.** Unsupported countries or hidden transaction costs can invalidate pricing. Require evidence for each launch market and state assumptions beside costs.

**Test and validation approach.** Walk one adult purchase and one child specialist booking through the proposed data flow. Recalculate totals and inspect vendor trial results with finance and operations.

### Acceptance criteria

- Trace every §8.5 duty to a phase. Identify the owner, delegate and forbidden action for each sensitive change.
- All 14 items in §20 have a recommendation or explicit deferral, including item 7. Route administrative matters to the owner and technical matters to the development lead.
- Each service type has a proposed scope and a named reviewer. Unverified regulated services remain disabled without blocking general enrollment or development.
- The owner can identify projected MVP cost, recurring commitments, exclusions and the proposed delivery sequence.

<a id="phase-1a"></a>

## Phase 1A — Visual identity, intuitive navigation and interactive prototypes

**Goal.** Let first-time visitors confidently find the right offering and understand the next step.

**Description.** Design a contemporary bilingual experience that feels welcoming to families and credible to professionals. Prototype the hardest decisions before coding screens.

**Dependencies.** Phase 0 concepts, audience and proposed targets. Use original placeholder branding if approved assets are unavailable.

**BRS references.** §§1–5, 8, 16, 17 Phase One items 1–4, 19 items 1 and 16. User direction on beauty, motion, 3D and usability.

### Execution order and session choice

Start with bilingual navigation. Prototype the learner and owner journeys before motion. Test the static version alongside the animated version.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1A.1–1A.8, 1A.10 (prototype) | Cloud | Create editable prototypes, Arabic layouts, motion and accessibility checks using sample content. |
| 1A.9, 1A.10 (observed test) | Cloud with access | Prepare tasks and analyze consented results from remote sessions. |
| Local exception | Local only when needed | Only for on-device observation or design originals available solely on the workstation. |

**Human input.** Development lead selects and approves designs. Recruit participants, Arabic readers and staff for usability review.

### Implementation checklist

- [ ] 1A.1 Explore two visual directions with realistic synthetic Arabic and English copy. Start with warm ivory, deep teal, restrained gold, generous spacing, editorial typography and original geometric artwork. Submit both directions to the development lead for design approval.
- [ ] 1A.2 Define paired Arabic and Latin fonts, readable Quran text with intact diacritics, color and contrast tokens, spacing, elevations, icons, radii and responsive grids. Review mixed-direction names, prices and times.
- [ ] 1A.3 Map all 19 destinations in §2. Use plain navigation labels, a persistent language switch, visible help and one primary action per decision. Show the next lesson, pending action and selected child prominently on dashboards.
- [ ] 1A.4 Prototype discovery → comparison → assessment if needed → USD transfer instructions → pending review → confirmation → first lesson. Show total, currency, renewal terms, learner, local time and edit controls before confirmation. Preserve choices on back, error and sign-in.
- [ ] 1A.5 Prototype provider scheduling, parent switching, specialist reporting and admin publishing. Include empty, loading, unavailable, permission denied, success and recoverable error states.
- [ ] 1A.6 Design a lightweight 3D open book or layered geometric illustration for the homepage. Add subtle pointer depth on capable devices, brief button feedback and gentle progress transitions. Keep study, reporting and checkout calm.
- [ ] 1A.7 Specify static artwork for reduced motion and slow devices. Disable parallax, tilt and nonessential transitions with reduced motion. Never require hover, motion or dragging to discover a control.
- [ ] 1A.8 Create an interactive component library and annotated desktop, tablet and phone layouts. Include keyboard focus, inline errors, touch targets of at least 44 × 44 CSS pixels for primary controls and accessible dialogs.
- [ ] 1A.9 Observe at least five first-time participants per language on discovery, booking and resuming a lesson. Include parents. Test staff workflows with representatives and revise confusing steps.
- [ ] 1A.10 Prototype the owner’s first session, including creating a course, uploading media, changing a package price, editing masked bank instructions and previewing both languages before publication.

**Deliverables.** Editable design files, bilingual prototypes, navigation map, component specifications, motion examples and usability findings.

**Risks and controls.** Decorative effects can distract or delay action. Keep the primary action visible without animation, reserve artwork dimensions and remove effects that degrade usability.

**Test and validation approach.** Run unprompted task tests. Capture completion, wrong turns, time and requests for help. Review at 360, 768 and 1440 CSS pixels, with keyboard, reduced motion and 200% zoom. Ask Arabic readers to review reading order.

### Acceptance criteria

- A representative administrator completes each prototype task without developer guidance and recognizes draft versus live values. The development lead records the design decision.
- At least four of five participants per language complete each core task unaided. Retest failures after revision.
- Participants identify the correct learner, total and session time before confirming. No unresolved wrong-child or unintended purchase errors remain.
- The development lead approves both language layouts, artwork, motion and static alternatives. Staff representatives can find their next task without coaching.

<a id="phase-1b"></a>

## Phase 1B — Application foundation and bilingual interface

**Goal.** Deliver a deployable, accessible shell that works equally well in both reading directions.

**Description.** Engineering translates the approved designs into reusable components and creates a safe staging environment.

**Dependencies.** 0 for infrastructure, 1A for interface implementation.

**BRS references.** §§2, 13, 16, 17 Phase One items 1–3, 18 items 5–8 and 12.

### Execution order and session choice

Prepare reproducible builds and synthetic data first. Exercise the UI separately from external staging checks. Retain Postgres and private R2 evidence before closing.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1B.3–1B.6, 1B.9 | Cloud | Build the bilingual shell, performance tests and diagnostics with a browser and sample artwork. |
| 1B.1–1B.2, 1B.7–1B.8 | Cloud with access | Prepare configuration and tests remotely. Verify authorized Laravel Cloud environments, Postgres, R2 and workers through staging. |
| Local exception | Local only when needed | For 1B.1 only a Mac-specific verification of the actual workstation needs local access. A reproducible development environment can be prepared remotely. Other checks stay remote unless access is workstation-bound. |

**Human input.** Development lead authorizes environment work and reviews deployment evidence. Owner controls account ownership.

### Implementation checklist

- [ ] 1B.1 Prepare local development and isolated Laravel Cloud staging and production configuration, private storage, HTTPS, database, email sandbox, workers and scheduler. Keep secrets outside source control.
- [ ] 1B.2 Automate build, migration, smoke checks and rollback to a compatible release. Seed staging with synthetic bilingual data. Schedule encrypted backups and alert on failures.
- [ ] 1B.3 Implement English default, Arabic RTL, persistent locale selection, localized validation and emails, logical spacing, mirrored directional icons and locale-aware dates and prices.
- [ ] 1B.4 Build shared public and authenticated layouts, navigation, forms, search, filters, tables, accessible notices and error recovery. Preserve context when switching languages.
- [ ] 1B.5 Implement the approved artwork and motion with static fallback. Load effects after essential content. Measure layout shift and interaction delays with effects enabled and disabled.
- [ ] 1B.6 Add structured error reporting, request identifiers, redacted logs, worker health checks and automated checks for missing translations and failed builds.

- [ ] 1B.7 Pin both required Spatie modules, register them, validate migrations and run stack checks 1–4 and 6 on synthetic models. Prove basic role assignment. Complete check 5 in 1C.
- [ ] 1B.8 Run the required disk-level R2 staging matrix with synthetic identities and record observed behavior, failed paths and retests. Confirm no private derivative is public.
- [ ] 1B.9 Build the shared admin layout, localized forms, accessible error summaries, upload progress and draft previews against synthetic data. Reserve permission checks for the server and hide unfinished actions.

**Deliverables.** Staging URL, reusable UI components, bilingual shell, deployment procedure, monitoring and backup jobs.

**Risks and controls.** RTL clipping and large assets often emerge late. Compare actual screens with 1A at every breakpoint and budget artwork separately.

**Test and validation approach.** Deploy twice from a clean checkout. Simulate a failed worker and failed deployment. Compare screenshots in both directions, inspect keyboard order and run mobile performance measurements.

### Acceptance criteria

- Test invalid and interrupted submissions in both directions. A failed upload preserves form data. No unfinished admin action is publicly reachable.
- Both Spatie packages work together with Postgres on Laravel Cloud. The required R2 operations pass the staging matrix and unauthorized access fails.
- Staging can be rebuilt and rolled back without production credentials or records.
- English opens by default. Arabic persists across navigation and reload. No clipped text, unintended horizontal scrolling or blocking animations appear.
- Proposed mobile targets are LCP ≤2.5 s, CLS ≤0.1 and interaction latency ≤200 ms on agreed test flows. Record device and network conditions.

<a id="phase-1c"></a>

## Phase 1C — Accounts, family permissions and staff verification

**Goal.** Give each user access only to the people and actions they are authorized to manage.

**Description.** Implement identity and permission checks before introducing sensitive records. Create the five dashboard entry points and fill them as features ship.

**Dependencies.** 1B and the draft service and consent matrix from 0. Use hypothetical jurisdictions for fixtures. Block only the affected real service pending review.

**BRS references.** §§3.4, 5, 8.1–8.5, 16, 19 items 2–3 and 14–15.

### Execution order and session choice

Define permissions before route handlers. Seed isolated families and staff, then check relationship changes, MFA and audit redaction.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1C.2–1C.6, 1C.8 | Cloud | Implement family links, consent, provider approval, grants and audit using synthetic users and private test files. |
| 1C.1, 1C.7 | Cloud with access | Verify cross-instance revocation, R2 and queued confirmations with staging workers and a test mailbox. |
| Local exception | Local only when needed | Only for a device-bound MFA or private sign-in step with no remote equivalent. |

**Human input.** Owner defines administrative roles and reviews consent and credentials before real activation.

### Implementation checklist

- [ ] 1C.1 Complete stack check 5 with the application’s actual policies. Use Spatie Permission for role grants and resource policies for record access. Implement registration, verification, sign-in, logout, recovery, profile editing, time zone and language preferences. Rate-limit attempts and require administrator MFA.
- [ ] 1C.2 Separate login identity from learner records. Support adult learners, multiple children per parent, verified links, child switching and revocation. Prevent self-assignment of staff rights.
- [ ] 1C.3 Capture consent purpose, policy version, authorized guardian, child, time, evidence and withdrawal. Recheck consent before restricted actions and keep recording consent separate.
- [ ] 1C.4 Create distinct instructor and specialist onboarding. Store credentials privately. Require administrator review of qualifications, Ijazah authority, services, country and expiry before activation.
- [ ] 1C.5 Model assignments and explicit administrative exceptions with scope, reason and end date. Enforce permissions on page data, mutations, search, file retrieval and export.
- [ ] 1C.6 Build administrator tools for users, roles, approvals, suspension and audit history. Record actor, target, time and change without copying sensitive notes.
- [ ] 1C.7 Send localized account confirmations through queued email. Register the enrollment template for 1F. Add dashboard shortcuts for assigned work and support.
- [ ] 1C.8 Separate owner, content editor, scheduler, finance reviewer and support permissions. Require recent MFA for bank and permission changes. Prevent removing the last active owner or granting oneself additional access.

**Deliverables.** Account and family management, access matrix, credential review queue, consent history, dashboard shells and audit trail.

**Risks and controls.** Stale links can expose a child’s history. Recheck active relationships on every request and invalidate access on revocation.

**Test and validation approach.** Exercise registration and recovery by role. Attempt cross-family reads and writes, expired exceptions, reused reset links and admin access without MFA. Inspect returned page data as well as visible controls.

### Acceptance criteria

- A delegated editor cannot change bank details, grant permissions or retrieve a child file. Owner status alone cannot read clinical notes. Revocation applies to the next request and queued work.
- All four non-admin account types can be created. Providers require approval and administrators must complete MFA.
- A parent can switch between two linked children. A revoked parent and unassigned specialist lose access immediately.
- Approval, exception, consent withdrawal and suspension are traceable. Expired qualifications block affected new services.

<a id="phase-1d"></a>

## Phase 1D — Public website, catalog and provider discovery

**Goal.** Help families compare options and let administrators maintain the entire public offering.

**Description.** Replace the welcome page with bilingual discovery and publishing workflows. Connect registration and booking actions to the chosen learner and offering.

**Dependencies.** 1A–1C, synthetic bilingual copy, fictional provider profiles and provisional prices. Require approved copy and media rights only for publication to real users.

**BRS references.** §§2–5, 8.5, 13, 16, 19 item 4.

### Execution order and session choice

Build draft records and price versions first. Connect pages and filters next. Verify publication, SEO and cache refresh in both languages.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1D.1–1D.9 | Cloud | Build and test the entire public site and owner editor with synthetic assets, sample slots and analytics fakes. |
| 1D.8 (integration) | Cloud with access | Use an authorized preview for actual crawler and analytics checks when enabled. |
| Local exception | Local only when needed | Only for unpublished originals held exclusively on the owner’s device. |

**Human input.** Development lead approves design. Owner decides what to publish at launch.

### Implementation checklist

- [ ] 1D.1 Build draft, preview, publish, edit and deactivate actions for localized specializations, programs, services, curricula, packages and landing pages. Retain historical enrollment details.
- [ ] 1D.2 Seed editable outlines for every topic in §§3.1–3.3. Create dedicated speech and communication, learning difficulties and behavior development sections covering §3.4 A–C. Publish only approved offerings.
- [ ] 1D.3 Render every §4 field including image, objectives, audience, ages, level, prerequisites, curriculum, length, session count and duration, mode, provider, currency, billing terms, reports, certificate eligibility and enrollment action.
- [ ] 1D.4 Explain assessment-dependent plans on specialist pages. Prevent publication of restricted services or Ijazah offers without appropriate authorization.
- [ ] 1D.5 Build provider profiles with photo, name, nationality, languages, education, qualifications, experience, specialties, relevant license status, Ijazahs, age groups, optional video, rates, slots and verified reviews. Keep supporting files private.
- [ ] 1D.6 Add filters for specialization, language, age and availability. Test with sample slots and approved reviews until 1G and 1I supply live data. Preserve search state when returning from profiles.
- [ ] 1D.7 Enable administrators to create, edit, publish and withdraw blog articles, marketing content, FAQs and policies in both languages. Publish home, about, pricing, blog, FAQ, contact, support, privacy, terms, refund and applicable cookie pages. Add trial and inquiry forms with spam protection, confirmation and an admin queue.
- [ ] 1D.8 Implement language-specific URLs, metadata, canonical and alternate links, sitemap, social previews, approved social profile and sharing links and indexing exclusions for private pages. Add consent-aware public conversion events without personal data.
- [ ] 1D.9 Create owner controls for localized uploads, reuse, preview, replacement, alt text, drafts and archiving. Add USD package price, units, term, effective date and active status. Validate required translations, positive paid amounts, explicit free offers and non-overlapping versions.

**Deliverables.** Bilingual public site, content editor, directory, service pages, legal pages, inquiry queue and SEO configuration.

**Risks and controls.** Stale offers can sell unavailable services. Revalidate publication, provider eligibility and price at checkout.

**Test and validation approach.** Have an administrator create a fifth specialization and deactivate a test service. Check every §4 and §5 field, search combinations, translated URLs, form routing and public crawler output.

### Acceptance criteria

- Using synthetic media, the owner publishes and unpublishes a bilingual offer, edits its package from $60 to $65 and sees the new price on a fresh visit. Invalid prices and unauthorized changes fail. Referenced assets remain intact.
- All four specializations and three developmental service groups are discoverable. Staff can maintain pages and prices without code.
- Deactivated offers disappear from discovery and registration. Verify the same restriction at payment in 1F. Existing records remain available to authorized users.
- Search returns only eligible matches. Each published detail page leads to the correct next step in both languages.

<a id="phase-1e"></a>

## Phase 1E — Placement, intake and individual beneficiary plans

**Goal.** Route learners to the right starting point and give specialists a private record of progress.

**Description.** Separate educational placement from professional assessment. Support basic plans and parent reporting at launch.

**Dependencies.** 1C–1D and sample questions, templates and service restrictions. Require qualified review before real assessments.

**BRS references.** §§3.4, 8, 9, 12, 16, 19 items 11–13 and 15.

### Execution order and session choice

Define review states before authoring tools. Use synthetic text and audio, then test approval, publication and withdrawal end to end.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1E.1–1E.3, 1E.5–1E.7, 1E.8 | Cloud | Build assessment, review, plan and report flows with test rubrics and generated audio. |
| 1E.4 | Cloud with access | Use staging R2 and scanning tools for real file isolation and revocation tests. |
| Local exception | Local only when needed | Only if a required microphone or browser cannot be exercised remotely. |

**Human input.** Owner reviews service scope. Qualified specialists validate professional templates and individual assessments.

### Implementation checklist

- [ ] 1E.1 Create versioned Arabic placement, Quran reading and recitation, optional Islamic Studies tests and separate developmental intake forms. Configure prerequisites by offering.
- [ ] 1E.2 Support multiple choice, true/false, written answers and authorized audio submission. Save drafts, validate required answers, score objective questions and route subjective work to a reviewer.
- [ ] 1E.3 Store attempts, rubric, reviewer, results and recommendation. Explain the next step and enforce required review before program activation while allowing an initial assessment booking.
- [ ] 1E.4 Create one private beneficiary profile with assessment history, observations, proposed plan and assigned specialist. Use Spatie Media Library on private R2 for beneficiary documents. Validate file type and size, quarantine uploads pending checks and authorize each retrieval.
- [ ] 1E.5 Require professional review where applicable. Distinguish educational findings from diagnosis. Disable medical activity outside the approved professional scope.
- [ ] 1E.6 Record baseline, measurable goals, target dates, exercises, home assignments, session observations and progress updates. Preserve plan revisions.
- [ ] 1E.7 Separate private notes from published parent reports. Include objectives, progress, recommendations and next review date. Notify authorized recipients without embedding sensitive content.
- [ ] 1E.8 Let authorized administrators version intake forms, questions, thresholds and reviewer assignments. Separate template administration from individual assessment decisions and private records.

**Deliverables.** Placement engine, intake forms, review queue, private files, basic individual plans and parent reports.

**Risks and controls.** Automated placement may imply a clinical finding. Use reviewed wording and prevent intake alone from satisfying professional assessment.

**Test and validation approach.** Submit known scores at placement boundaries, an interrupted audio upload and a pending specialist review. Test R2 originals and derivatives after reassignment and after consent withdrawal. Compare private and published views for siblings.

### Acceptance criteria

- Change a test threshold and reassign the reviewer. Earlier attempts retain their scoring version. The previous reviewer loses file access and an editor cannot finalize a clinical assessment.
- Each specialization supports its intended assessment and an explainable outcome or pending review.
- An assigned specialist can record a baseline, update an objective and publish a report. The linked parent sees only released content.
- Direct links fail for unauthorized users. The eligibility check blocks activation pending professional review. Exercise it from checkout in 1F.

<a id="phase-1f"></a>

## Phase 1F — Enrollment, subscriptions and one-time payments

**Goal.** Recognize each verified USD transfer once and grant the correct learner the promised access.

**Description.** Connect catalog prices and family accounts to a verified transaction history and access rules shared by live and recorded learning.

**Dependencies.** 1C–1E, synthetic USD account instructions, editable price versions and test policies. Confirm live terms before paid launch.

**BRS references.** §§8, 10, 13–16, 19 items 5–6.

### USD transfer workflow and defaults

**Provisional owner-editable examples.** Seed synthetic drafts only. Use $0 for a free preview, $20 for one lesson, $60 for four lessons over 30 days, $110 for eight over 30 days and $35 for one recorded course. These are test values, not launch prices. Keep monthly and multi-month subscriptions as calendar terms with explicit manual renewal. Let the owner configure price, unit count, access duration, renewal terms and availability. Require an explicit published price version before a paid order. Do not infer specialist rates.

1. Let the owner enter the beneficiary name, bank name and country, account identifier or IBAN as applicable, SWIFT/BIC where needed, USD routing notes, reference format and bilingual instructions. Encrypt sensitive fields, validate required fields for the chosen route and reject secrets such as bank passwords or PINs. Only the authorized payer may view the required recipient details for an eligible order. Mask admin lists and notify the owner of changes.
2. Snapshot payer, learner, USD cents, package terms, price version, instruction version and unique order reference. A missing or suspended bank configuration blocks new paid instructions while free enrollment continues. Preserve historical versions. Suspend unsafe instructions on pending orders and require reviewed reissue rather than silently changing destinations.
3. Start pending. A payer declaration or optional private proof moves the order to review only. A permitted reviewer independently matches a cleared statement entry to the order, amount, currency and reference. Store a unique bank transaction identifier and record mismatches for resolution. Do not grant access from uploaded evidence alone.
4. Confirm once in a database transaction. Record the reviewer and time, grant eligible access once, then deliver the receipt through a retry-safe job. Prevent duplicate references from settling two orders. Permit a reasoned rejection and a reviewed correction with retained history. Record refunds only after separately authorized external action. Never initiate a bank transaction from this workflow.
5. Start with a proposed 48-hour pending-order window and a reminder seven days before subscription expiry. Do not hold a live seat throughout bank settlement. Default to selection after confirmation with a 15-minute booking hold. On expiry release the hold. Put late funds in a review queue for rebooking or refund. Renew only after another verified transfer. Proposed grace period is zero until approved.

**Operational decisions before paid launch.** The owner must validate actual receiving details and international USD reach with the bank, confirm who handles intermediary fees and currency differences, name authorized reviewers, set review hours and response times, and approve treatment of short, excess, unmatched, late and reversed payments, cancellation, refunds and renewal terms. Confirm whether proof uploads are needed and set retention rules. Keep all live details out of fixtures. No live funds or bank connection are needed for development.

### Execution order and session choice

Build versioned instructions and order snapshots before settlement. Implement matching, atomic grants, receipt delivery, renewals and late exceptions in that order.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1F.1–1F.8 | Cloud | Build the USD transfer workflow, settings, statements, matching and concurrency tests with synthetic transfers and Postgres. No bank login is needed. |
| 1F.6 (delivery) | Cloud with access | Use staging workers and a test mailbox for receipt delivery. |
| Local exception | Local only when needed | Only for owner-controlled banking or identity checks that require a particular device. Keep those outside Codex. |

**Human input.** Owner validates receiving instructions and sets approval, refund and reconciliation rules before paid launch.

### Implementation checklist

- [ ] 1F.1 Configure free enrollment, single courses, lessons, specialist sessions, paid materials, packages, monthly and multi-month subscriptions, monthly lesson allowances and developmental bundles. Enable family plans only if approved.
- [ ] 1F.2 Store payer and beneficiary separately. Snapshot price, discount, currency, quantity, coverage dates and terms. Enforce basic discount codes server-side and display renewal and refund conditions before payment.
- [ ] 1F.3 Create pending orders with unique references and versioned USD transfer instructions. Require independent cleared-fund verification. Keep payer evidence private and never request banking credentials.
- [ ] 1F.4 Match statement entries in the finance queue. Deduplicate bank references, reject conflicts and handle pending, under review, confirmed, rejected, expired and refunded states with auditable adjustments.
- [ ] 1F.5 Apply access grants and package credits atomically. Enforce start, renewal, cancellation, expiry and refund policy. Preserve historical transactions and record credit adjustments.
- [ ] 1F.6 Expose learner and parent receipts, subscription controls and administrator transaction search, refund actions and reconciliation. Send enrollment confirmations, payment outcomes and pre-expiry reminders.
- [ ] 1F.7 Define reservation expiry and late-payment recovery with 1G. If a paid seat is unavailable, prevent overbooking and route to a visible rebooking or refund case.
- [ ] 1F.8 Add owner-only bank instruction settings and a separate transfer review queue. Support draft, validation, masked preview, recent MFA, publish, suspend and version history. Keep routing changes independent of permission to confirm funds.

**Deliverables.** USD transfer instructions, manual reconciliation, enrollment and credit records, subscription controls, financial history and reconciliation queue.

**Risks and controls.** Duplicate approvals and forged transfer evidence can misstate balances. Enforce unique bank references and independent matching to cleared funds.

**Test and validation approach.** Attempt purchases for deactivated offers and premature program activation while allowing assessment-only bookings. Use synthetic statement entries for exact, short, excess, unmatched, reversed, wrong-currency and late transfers. Race two confirmations. Test proof-only submission, rejected and expired orders, manual renewal, cancellation and refund. Compare the statement, ledger and grants.

### Acceptance criteria

- With fictitious details, publish bank version A, create an order, change the price and publish version B. A new order uses B and the new price. The original order retains its agreed price and instruction version. Evidence alone, duplicate submission and a mismatched transfer cannot create a grant. Original evidence remains traceable. A content editor cannot publish bank changes and a finance reviewer cannot redirect funds. No real transaction is required.
- One subscription and one single purchase each produce exactly one matching grant and receipt, even after replay.
- Deactivated offers reject purchases. Pending professional reviews block program access while allowing assessment bookings. Pending and failed orders grant no paid access. Refunds and expirations apply approved rules and remain auditable.
- Parents can pay for a selected child. The other child receives no unintended access. No card data appears in application records.

<a id="phase-1g"></a>

## Phase 1G — Live booking and external classrooms

**Goal.** Let users book, join and complete a live session in their own time zone.

**Description.** Manage schedules and session records inside the platform. Use the selected external classroom service for audio and video.

**Dependencies.** 1C–1F eligibility and transfer contracts. Start with a meeting test double and require an authorized external classroom for acceptance.

**BRS references.** §§3.4, 5, 6.1, 7–8, 14, 19 items 5 and 7–11.

### Execution order and session choice

Prove the reservation transaction first. Connect the classroom adapter and calendars, then reconcile cancellations, attendance and late transfers.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1G.1–1G.2, 1G.7, 1G.8 | Cloud | Implement availability, holds and dashboards with simulated time and ledger states. |
| 1G.3–1G.6 | Cloud with access | Exercise creation, privacy, changes and attendance with licensed classroom accounts, callbacks and separate test identities. |
| Local exception | Local only when needed | Only for a native meeting client or device check unavailable through a remote lab. |

**Human input.** Owner authorizes provider accounts. Staff verify the room experience and consent controls.

### Implementation checklist

- [ ] 1G.1 Connect the 1D directory and filters to live availability. Build recurring provider availability, exceptions, session lengths, capacity and individual or group slots. Store instants with source time zone and display each participant’s local date and zone.
- [ ] 1G.2 Implement temporary holds, conflict checks and atomic seat and credit reservation. Recheck assignment, consent, eligibility and payment before confirmation.
- [ ] 1G.3 Create provider meetings or attach approved links. Restrict join details to participants. Retry failed provisioning without duplicate rooms and expose unresolved cases to administrators.
- [ ] 1G.4 Keep recording off by default. Require documented explicit authorization from all required parties before enabling it. Disable recording entirely when controls cannot be enforced.
- [ ] 1G.5 Synchronize rescheduling and cancellation with calendars, classroom links, credits and reminder jobs. Notify affected learners, guardians and providers of changes.
- [ ] 1G.6 Record actual duration, status, attendance and absence. Import attendance when supported and provide audited manual correction. Save lesson reports, notes, assignments and feedback.
- [ ] 1G.7 Show upcoming, join, reschedule and history actions for each role. Support individual specialist appointments and parent guidance sessions.
- [ ] 1G.8 Give authorized schedulers controls for availability exceptions, capacity, substitutions, rescheduling, cancellation, room failures and attendance corrections. Require a reason for overrides and notify affected users.

**Deliverables.** Availability calendar, booking workflow, provider integration, attendance register and session history.

**Risks and controls.** Concurrent booking, daylight saving changes and provider outages can strand users. Use capacity constraints, explicit zones and a visible recovery queue.

**Test and validation approach.** Verify directory availability before and after a booking. Simulate a verified transfer after a hold expires and confirm a recovery case without an extra seat. Race two requests for one seat. Test a group at capacity, daylight saving transitions, midnight boundaries, expired holds, provider timeouts, rescheduling and canceled reminders. Join a staging room with separate accounts.

### Acceptance criteria

- A scheduler reschedules across Cairo and another time zone. Conflicts, unqualified substitutions and canceled join links are rejected. Credits and reminder counts reconcile without duplicate messages.
- Only one final seat is sold and one credit consumed. All participants see the same instant in their own zones.
- Authorized participants can join the correct room. Outsiders cannot obtain the link. Recording defaults off.
- Cancellation removes obsolete reminders. Staff can record absence, attendance, duration, assignments and a report visible to the correct family.

<a id="phase-1h"></a>

## Phase 1H — Recorded courses and blended learning

**Goal.** Let a learner start, resume and complete lessons across devices.

**Description.** Build a structured course player with free, paid and blended access. Capture completion evidence for later certificates.

**Dependencies.** 1C–1F, synthetic video, private delivery configuration and 1G for blended schedules. Obtain rights before live publication.

**BRS references.** §§4, 6.2, 8, 11–12, 19 items 9 and 11.

### Execution order and session choice

Author a synthetic course, enforce access on every asset, then test player recovery and blended completion.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1H.3–1H.6, 1H.7 | Cloud | Build playback, progress and blended views with synthetic videos and browser automation. |
| 1H.1–1H.2 | Cloud with access | Exercise private delivery, expiry and seeking on R2 using an authorized worker. |
| Local exception | Local only when needed | Only for phone-to-desktop tests without remote devices or a required hardware codec. |

**Human input.** Owner clears media rights before publication. Teachers validate progression rules.

### Implementation checklist

- [ ] 1H.1 Use private R2 media collections for lesson assets. Build module and lesson editors for recorded video, documents, supporting files, quizzes and assignments. Validate ordering, upload status, publication and prerequisite cycles.
- [ ] 1H.2 Define free previews, paid access, completion rules and quiz thresholds. Check authorization before serving media, attachments or assessments.
- [ ] 1H.3 Build a distraction-free bilingual player with captions where provided, keyboard controls, replay, lesson outline and a prominent continue action.
- [ ] 1H.4 Save viewing position per learner and lesson. Handle interrupted connectivity and stale updates. Keep completion separate from the current playback position.
- [ ] 1H.5 Show quiz feedback, retry rules, assignments and instructor comments. Calculate completion percentages against the applicable curriculum version.
- [ ] 1H.6 Combine recorded work and live appointments on blended dashboards. Store completion dates and eligibility for 2A.
- [ ] 1H.7 Provide an owner course builder for uploading and reordering modules, lessons, quizzes, captions and files. Preview as a learner and publish a version with free, paid or prerequisite-based access.

**Deliverables.** Course editor, protected player, quiz workflow, progress history and blended dashboard.

**Risks and controls.** Replays or changes to published courses can corrupt progress. Version completion rules and test returning learners.

**Test and validation approach.** Verify the R2 seek, expiry and multipart cases with a representative private video. Start on a phone, interrupt playback, resume on desktop and replay a completed lesson. Attempt locked URLs with free, expired and paid accounts. Score quizzes just below and at the threshold.

### Acceptance criteria

- The owner builds a synthetic course without code. Invalid prerequisites prevent publication. A new version preserves existing progress and an expired learner cannot reopen private media.
- Use a proposed 10-second save interval. Learners resume within one interval. Replaying never erases earned completion.
- Only eligible learners open protected content. Prerequisites hold even on direct navigation.
- A known three-lesson course shows one-third completion after one lesson and 100% only when all required work passes.

<a id="phase-1i"></a>

## Phase 1I — Daily operations, email and basic reporting

**Goal.** Enable administrators and families to manage ordinary requests without developer help.

**Description.** Complete dashboard navigation and connect events across all MVP workflows. Provide operational visibility before launch.

**Dependencies.** 1C–1H, mail sink and documented metric fixtures. Verify the sender for delivery testing.

**BRS references.** §§2, 8, 13–15, 17 Phase One items 14–16, 19 item 14.

### Execution order and session choice

Connect staff queues and event delivery first. Reconcile report fixtures and validate exports after revoking a role.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1I.1–1I.3, 1I.6, 1I.8 | Cloud | Implement dashboards, moderation and reporting against known fixtures. |
| 1I.4–1I.5, 1I.7 | Cloud with access | Check mail retries, R2 export revocation, PDF fonts and analytics using authorized test services. |
| Local exception | Local only when needed | Only for a restricted mailbox or desktop viewer unavailable remotely. |

**Human input.** Owner and administrative staff validate daily tasks, reports and delegated access.

### Implementation checklist

- [ ] 1I.1 Verify all 19 §2 destinations against the release map, including role-specific dashboards and support. Deliver the full library in 2A. Walk every §8 role action. Link schedules, assessments, progress, assignments, reports, payments and support from the relevant dashboard. Keep future features hidden.
- [ ] 1I.2 Provide staff controls to assign providers, edit curricula, manage tests and plans within authorized scope, and send targeted administrative messages. Provide staff queues for approvals, content, tests, permissions, pricing, languages, currencies, refunds, failed meetings, inquiries and technical support. Assign owners and track resolution.
- [ ] 1I.3 Publish approved reviews on 1D profiles. Allow verified beneficiaries or parents to rate completed services. Moderate reviews and prevent duplicate or fabricated ratings.
- [ ] 1I.4 Centralize localized email for account creation, registration, payment outcomes, booking changes, reminders, assignments, feedback, expiry, admin messages and released reports. Add certificate events in 2A.
- [ ] 1I.5 Deduplicate notifications, retry temporary failures and expose failed deliveries. Recheck recipients and cancel stale reminders before dispatch.
- [ ] 1I.6 Report total, active and new learners, country, program, specialization, completed and canceled sessions, attendance, absence, new and expired subscriptions, revenue and refunds by period and currency.
- [ ] 1I.7 Enable permission-filtered Excel and PDF exports. Validate Arabic rendering and audit downloads. Verify public trial, inquiry and purchase conversion events exclude private records.
- [ ] 1I.8 Consolidate portal navigation for all §8.5 controls. Add settings for language visibility, USD display, notifications and support routing. Link to price and bank versions, moderation, assignment, audit and filtered export screens. Add reconciliation of unmatched transfers.

**Deliverables.** Five usable dashboards, admin queues, ratings, email templates, basic reports and exports.

**Risks and controls.** Duplicate counts, mixed currencies and confidential emails can mislead or expose data. Define counting units, separate currencies and send secure links.

**Test and validation approach.** Use a known set of enrollments, cancellations and refunds. Compare database expectations, dashboard and both export formats. Simulate mail outages, permission loss while exporting and duplicate event delivery. Verify the export worker and download handler both recheck access.

### Acceptance criteria

- Run the §8.5 matrix as owner and restricted staff. Verify each MVP action and denial. The certificate screen remains deferred to 2A. Unverified transfers appear in exceptions and never inflate revenue.
- An administrator completes a registration-to-report scenario and resolves a support ticket without database access.
- A verified rating appears on the correct profile. Staff cannot publish unrelated or duplicate ratings. Each applicable MVP §14 event delivers one intended email per recipient after retry. Canceled reminders stay canceled.
- Dashboard and export totals match the fixture by currency. Restricted roles cannot retrieve broader data through exports.

<a id="phase-1j"></a>

## Phase 1J — MVP acceptance, deployment and owner handover

**Goal.** Prove the platform is ready for real families and can be operated and recovered by the owner.

**Description.** Use a production-like staging release for formal acceptance. Hand over operational control and verify production after deployment.

**Dependencies.** 1A–1I for the release candidate. Start rehearsals with synthetic data. Require approved policies and launch content for selected offerings, verified owner accounts and a release window before going live.

**BRS references.** §§16–19, all Phase One requirements.

### Execution order and session choice

Complete 1J.1–1J.7 and the 1J.10 owner rehearsal before the 1J.8 release decision. Run 1J.9 only after the approved rollout. Obtain technical and administrative sign-offs separately before any authorized rollout. Record outstanding exclusions and smoke tests.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 1J.5 (preparation) | Cloud | Prepare source, guides, access inventory and handover records from the release revision. Prepare the administrative test script. |
| 1J.1–1J.4, 1J.5 (delivery), 1J.6–1J.9, 1J.10 | Cloud with access | Run authorized staging checks, recovery, remote device testing and training. Production operations need separate release authorization and observability access. |
| Local exception | Local only when needed | 3 requires physical device access if no remote real-device lab exists. For 6 use local owner login only where identity verification requires it. |

**Human input.** Development lead approves design and technical release. Owner accepts administrative readiness and custody. Users and administrators perform observed tests.

### Implementation checklist

- [ ] 1J.1 Freeze the candidate revision. Execute all 18 rows below and attach dated evidence, tester, result and defect references. Repeat affected tests after fixes.
- [ ] 1J.2 Complete functional, accessibility, privacy, security and load testing at the agreed concurrency. Inspect MFA, account recovery, throttling, file restrictions, audit coverage, TLS, secrets and logging.
- [ ] 1J.3 Compare implemented pages against approved designs on real phones, tablets and desktops. Repeat unassisted tasks in both languages and disable motion. Resolve confusing actions and visual regressions.
- [ ] 1J.4 Restore matching Postgres and R2 backups into an isolated environment. Measure data loss window and recovery time. Verify object checksums, model associations, counts, permissions and representative workflows.
- [ ] 1J.5 Deliver the operational website, dashboards, access matrix, complete source, owner-controlled database, database schema and migrations, design originals, infrastructure inventory, deployment and recovery instructions, administrator guide and support escalation process.
- [ ] 1J.6 Verify and, if necessary, transfer owner control of domain, hosting, repository, integrations and license accounts through secure channels. Verify owner login and recovery. Finalize recurring costs, warranty and maintenance dates.
- [ ] 1J.7 Train administrators to manage a family, publish a program, review credentials, handle refunds, reschedule sessions and export reports. Have them repeat the tasks independently.
- [ ] 1J.8 Rehearse rollback, including queued jobs and payment reconciliation. Confirm production settings, backups, alerts and support coverage. Deploy after staging approval and run non-destructive smoke checks.
- [ ] 1J.9 Monitor sign-in, payment confirmation, meeting provisioning, media, queues and errors during launch. Assign incident owners and trigger rollback on access leaks, incorrect charges or broken core journeys.
- [ ] 1J.10 Rehearse owner administration on staging. Require actual approved materials only for selected live offers. Check rights, staff eligibility, policy publication, USD prices, receiving instructions and finance coverage before enabling each relevant paid flow.

**Deliverables.** Accepted website and administration system, signed test record, recoverable backup, complete §18 handover inventory, training record and deployment log.

**Risks and controls.** Environment differences and incomplete ownership can block recovery. Verify access using owner accounts and rehearse restoration before launch.

**Test and validation approach.** Run an adult purchase through recorded completion, a parent-paid assessment through specialist follow-up and a group class through absence reporting. Include a rejected transfer, corrected match and canceled booking. Independently verify the handover inventory.

### Acceptance criteria

- The owner can publish a course, change settings, resolve a simulated transfer and delegate safely without code. Paid checkout stays disabled when receiving details are unverified. Synthetic content never appears in production.
- All 18 §19 checks pass for the current release scope with the transfer substitution documented for row 6. No critical operating defect, unauthorized disclosure or incorrect charge remains.
- All 15 §18 deliverables have evidence. Recovery meets agreed targets and administrators complete the training scenarios independently.
- Production smoke checks pass. The owner can access services, locate backups and initiate support or rollback.

### MVP acceptance record guide

Use one result per row. Record the tested revision and environment in the evidence log. These checks supplement the phase criteria.

| §19 | Phase | Demonstration and required evidence |
|---|---|---|
| 1 | 1B | Switch English → Arabic → English mid-task. Capture direction, labels and preserved choices. |
| 2 | 1C | Create student, parent, instructor and specialist accounts. Show correct dashboard and approval status. |
| 3 | 1C | Register and link a child. Confirm unrelated parent denial. |
| 4 | 1D | Add, edit and deactivate both a program and a service. Compare public and admin views. |
| 5 | 1F–1H | Enroll a learner and book a session. Match access and reservation to the intended beneficiary. |
| 6 | 1F | Match a simulated USD statement entry to an order, receipt and one grant. Reject duplicate and unmatched entries. Record the §10.3 gateway deferral. |
| 7 | 1G | Schedule a lesson and specialist session. Join each approved external room. |
| 8 | 1G | Compare two users’ local dates and times against the stored instant. |
| 9 | 1H | Play, leave, resume and complete recorded content. Compare saved progress. |
| 10 | 1G | Mark one attendee present and another absent. Reopen the register. |
| 11 | 1E, 1G–1H | Publish an assignment and report. Confirm correct learner visibility. |
| 12 | 1E | Create a plan, set an objective and compare baseline with follow-up. |
| 13 | 1C, 1E | Show a linked parent the published report. Withdraw permission and retry. |
| 14 | 1C, 1I | Compare full and restricted administrators performing the same operation. |
| 15 | 1E, 1I | Deny unauthorized file, report and export retrieval, including copied links. |
| 16 | 1A–1B, 1J | Record bilingual core flows on phone, tablet and desktop. |
| 17 | 1B, 1J | Create and restore backup. Attach timing, record counts and file checks. |
| 18 | 1J | Review defect register and rerun critical journeys on the final build. |

## BRS Phase Two · Enhanced educational and developmental experience

Use launch feedback, task completion data, support requests and staff interviews to validate priorities before starting these phases.

<a id="phase-2a"></a>

## Phase 2A — Advanced assessment, library and verifiable certificates

**Goal.** Give learners richer practice, controlled resources and reliable proof of completion.

**Description.** Extend 1E and 1H with advanced learning tools and an administrator-managed credential process.

**Dependencies.** 1J, market validation, content rights, approved rubrics and issuing authority.

**BRS references.** §§3.2, 6.2, 9, 11–12, 14, 17 Phase Two items 1–5 and 9.

### Execution order and session choice

Implement academic evidence first. Attach the library and issue credentials only from eligible completions.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 2A.1–2A.2, 2A.6, 2A.7 | Cloud | Build grading, Quran tracking and grantor restrictions with reviewed samples. |
| 2A.3–2A.5 | Cloud with access | Test library permissions, issuance, QR verification and delivery with R2, renderer and mail sandbox. |
| Local exception | Local only when needed | Only if physical print scanning requires a local printer and camera. |

**Human input.** Owner approves publication. Qualified instructors validate content and Ijazah authority.

### Implementation checklist

- [ ] 2A.1 Add question banks, rubrics, manual grading, retakes, result history and detailed progress by skill and module.
- [ ] 2A.2 Track Quran passages, memorization status, revision dates and teacher feedback. Add reviewed recitation examples and interactive Tajweed practice with accessible controls.
- [ ] 2A.3 Catalog PDFs, books, worksheets, audio, video, supporting materials and downloadable exercises. Separate view and download permissions for free and subscriber content.
- [ ] 2A.4 Recheck completion evidence before issuing one certificate per qualifying completion. Include learner, course, date, organization, unique reference and QR verification.
- [ ] 2A.5 Provide administrator issue, correct and revoke actions, learner downloads and issuance email. Limit verification to approved public fields.
- [ ] 2A.6 Keep Ijazah issuance separate and restricted to qualified authorized grantors. Exclude developmental follow-up reports from educational certification.
- [ ] 2A.7 Provide library upload and download controls, versioned rubrics, certificate templates, authorized issuers, revocation reasons and verification previews. Restrict Ijazah actions to verified grantors.

**Deliverables.** Advanced tests, searchable library, Quran tracker, detailed progress views and certificate verification.

**Risks and controls.** Public verification can reveal private data. Minimize disclosure and test revoked and unknown references.

**Test and validation approach.** Compare graded attempts against rubrics. Test free, subscriber and expired file permissions. Scan valid, revoked and invalid QR codes and retry the same completion event.

### Acceptance criteria

- An owner updates a template and revokes a synthetic certificate. The QR result changes, previous issue details persist and an ordinary administrator cannot grant Ijazah.
- Teachers can review passage history and assign revision. Learners see progress and feedback.
- View-only materials have no download action and direct download requests are denied. Explain that authorized viewers can still capture rendered content. Expired subscriptions lose protected access.
- One qualifying completion produces one verifiable certificate. No ordinary completion produces an Ijazah or developmental certificate.

<a id="phase-2b"></a>

## Phase 2B — Enhanced family dashboard and developmental follow-up

**Goal.** Help parents understand changes over time and carry out the next home activity.

**Description.** Extend each specialist workflow with structured measurements and clearer family communication.

**Dependencies.** 1J, validated parent needs, specialist-approved templates and reviewed sharing rules.

**BRS references.** §§3.4, 8.3–8.4, 12, 14, 17 Phase Two items 6, 8 and 10–13.

### Execution order and session choice

Version the plan first, add family summaries and exercises, then test reassignment and messaging controls.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 2B.1–2B.5, 2B.7 | Cloud | Implement goals, family views and messaging with synthetic records and test attachments. |
| 2B.6 | Cloud with access | Compare channels remotely and test only approved integrations with sandbox access. |
| Local exception | Local only when needed | Only for device-bound channel enrollment or handset delivery checks without a remote device. |

**Human input.** Owner approves communication policy. Specialists and parents review usability and report boundaries.

### Implementation checklist

- [ ] 2B.1 Create separate goal templates for communication, learning difficulties and behavior. Record units, frequency, baseline, target, observation source and review schedule.
- [ ] 2B.2 Version plans and preserve historical measures. Show progress over time with accessible tables and distinguish missing observations from zero progress.
- [ ] 2B.3 Add per-child summaries of attendance, learning, exercises, payments and upcoming reviews. Include caregiver guidance, training materials and guidance bookings.
- [ ] 2B.4 Let parents submit home exercise feedback. Let specialists review it and publish periodic reports with achieved objectives, observations, recommendations and next actions.
- [ ] 2B.5 Add private parent–specialist threads, administrator announcements and an in-platform inbox. Recheck membership for every message, attachment and notification.
- [ ] 2B.6 Evaluate WhatsApp Business, SMS or support integrations against cost, feasibility and privacy. If approved, send minimal alerts linking back to authenticated content.
- [ ] 2B.7 Allow administrators to manage template versions, parent resources, channel availability and escalation rules. Limit private conversations and report publication to authorized participants.

**Deliverables.** Enhanced parent dashboard, measurable plans, periodic reports, parent training and controlled messaging.

**Risks and controls.** Family switching and reassignment may expose previous messages. Scope all queries and clear cached views after a switch.

**Test and validation approach.** Run two review cycles in all three service groups. Switch siblings, revoke a guardian mid-thread and reassign a specialist. Compare charts and reports with raw observations.

### Acceptance criteria

- Disable a channel and reassign a specialist. No further delivery goes to revoked participants. Prior plans retain their versions and administrative settings reveal no private conversation.
- Each published report traces to a dated plan version and measurements. Draft notes remain private.
- Parents can find the next exercise and respond for the correct child. Revoked users cannot reopen threads or attachments.
- In-platform notifications reach only current recipients and respect approved channel settings.

<a id="phase-2c"></a>

## Phase 2C — Provider operations and financial reporting

**Goal.** Explain provider performance, revenue, refunds and entitlements from the underlying records.

**Description.** Extend operational reports to cover all §15 measures and the approved compensation model.

**Dependencies.** 1I–1J, 2A for detailed learning outcomes, 2B for developmental measures, synthetic rate and reporting definitions until the owner approves actual rates.

**BRS references.** §§8.2–8.5, 10, 15, 17 Phase Two item 14.

### Execution order and session choice

Agree on calculation definitions using sample rules. Reconcile a synthetic period before enabling statement visibility.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 2C.1–2C.5 | Cloud | Calculate and reconcile synthetic USD periods with approved rate fixtures and available PDF and XLSX tools. |
| 2C.4 (staging) | Cloud with access | Validate production-like renderer and export permissions in an authorized environment. |
| Local exception | Local only when needed | Only for restricted records or a required workstation viewer. Prefer anonymized fixtures. |

**Human input.** Owner approves rate rules, disputes and statements. No actual payouts form part of testing.

### Implementation checklist

- [ ] 2C.1 Define provider performance, completion denominators, performance periods and treatment of cancellations, refunds and rescheduling.
- [ ] 2C.2 Add completion rates, provider performance, goal progress, parent and student ratings and entitlement reports. Filter by period, country, program, specialization and provider where applicable.
- [ ] 2C.3 Calculate entitlements from approved rate history and eligible sessions. Record adjustments and disputes. If managed internally, show provider statements and track approved payments.
- [ ] 2C.4 Extend protected Excel and PDF exports to all §15 measures. Record filter scope, reporting date, currency and access history.
- [ ] 2C.5 Let authorized finance staff configure effective-dated rates, review exceptions, lock periods and record reasoned adjustments. Keep financial reporting separate from initiating payments.

**Deliverables.** Complete reporting catalog, provider statements and reviewed reconciliation procedure.

**Risks and controls.** Retroactive rate edits can change prior statements. Preserve applicable rates and post separately traceable adjustments.

**Test and validation approach.** Reconcile a USD period containing changed rates, absences, a refund and partial completion. Repeat as a provider and restricted administrator.

### Acceptance criteria

- Recompute the same USD period twice and compare totals. Editing a rate does not alter a locked statement. Support staff cannot export entitlements.
- Every §15 measure maps to a report and both export formats. Financial totals reconcile to source records.
- Providers see only their permitted statements. Repeated processing cannot pay the same entitlement twice.

<a id="phase-2d"></a>

## Phase 2D — Campaigns, referrals and conversion measurement

**Goal.** Measure which campaigns result in valid enrollments at the intended price.

**Description.** Extend the MVP discount and inquiry tools after validating demand.

**Dependencies.** 1D, 1F, 1I, 1J, approved incentive rules and consent settings.

**BRS references.** §§10, 13–15, 17 Phase Two item 7.

### Execution order and session choice

Test discount eligibility before adding optional rewards. Attribute only confirmed payments and reconcile reversals.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 2D.1–2D.2, 2D.4, 2D.5 | Cloud | Implement limits, conditional referral rules and totals using simulated transfers. |
| 2D.3 | Cloud with access | Test opt-out and attribution with authorized analytics and mail sandboxes. |
| Local exception | Local only when needed | Only for a workstation-bound campaign account login. |

**Human input.** Owner decides whether to activate referrals and approves incentives and messaging.

### Implementation checklist

- [ ] 2D.1 Add coupon eligibility, redemption limits, expiry, package exclusions and stacking rules. Preview final amounts before activation.
- [ ] 2D.2 If approved, track referrals through qualifying payment, reward, reversal and dispute. Block self-referrals and duplicate rewards.
- [ ] 2D.3 Connect campaign pages, trial requests and email follow-up to consent-aware conversion reporting. Honor opt-out and exclude sensitive data.
- [ ] 2D.4 Provide administrators with redemption, conversion and refund-adjusted campaign totals.
- [ ] 2D.5 Let the owner preview, schedule, cap and pause coupons and approved campaigns. Default referrals to disabled. Store the rule version applied to each order.

**Deliverables.** Campaign editor, discount engine, optional referral ledger and conversion report.

**Risks and controls.** Concurrent redemptions can exceed limits. Reserve uses atomically and reconcile abandoned purchases.

**Test and validation approach.** Race the last coupon, retry a qualifying payment, refund a referral and withdraw marketing consent.

### Acceptance criteria

- Pause a campaign mid-checkout. Fresh orders cannot redeem it. Existing orders retain the approved snapshot and duplicate transfer confirmation creates no second reward.
- Only eligible purchases receive the displayed discount. Redemption totals match paid orders and reversals.
- Opted-out users receive no marketing follow-up. Disabled referral features create no rewards.

## BRS Phase Three · Technical expansion

<a id="phase-3a"></a>

## Phase 3A — Dedicated iOS and Android applications

**Goal.** Carry the same access rules and learning progress onto mobile devices.

**Description.** Define mobile contracts from validated web journeys and deliver platform-specific releases.

**Dependencies.** 2A–2D for the approved scope, funded mobile release, store accounts, target OS versions and stable web workflows.

**BRS references.** §§6–8, 10, 16, 17 Phase Three item 1.

### Execution order and session choice

Test API contracts before implementing client storage. Validate both languages and revocation on each platform before beta release.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 3A.2, 3A.5 | Cloud | Specify and test versioned APIs with shared authorization fixtures. |
| 3A.1, 3A.3–3A.4 | Cloud with access | Develop clients remotely with suitable SDKs. Use authorized macOS build capacity, signing service, device lab and store access for release checks. |
| Local exception | Local only when needed | Use a local Mac for iOS build or signing only without an authorized remote Mac. Use physical devices for any uncovered device tests. |

**Human input.** Development lead selects technology. Owner handles account and store agreements. Beta users provide evidence.

### Implementation checklist

- [ ] 3A.1 Select native or shared client technology after testing Arabic layouts, media, classroom handoff and store purchase requirements.
- [ ] 3A.2 Version API contracts for identity, family context, catalog, access, scheduling, playback, reports and notification preferences. Reuse existing policy checks.
- [ ] 3A.3 Build iOS and Android journeys with protected credentials, sign-out cleanup, deep links, consent-aware push and resilient progress synchronization.
- [ ] 3A.4 Run device betas, resolve store review requirements and prepare staged rollout, support and rollback procedures.
- [ ] 3A.5 Reuse portal-controlled offers, prices and access policies through versioned APIs. Provide owner controls for published mobile notices and feature visibility without granting release-signing access.

**Deliverables.** Versioned mobile API, tested iOS and Android builds, release records and support guide.

**Risks and controls.** Cached child records can survive account switches. Minimize local data and clear it on revocation or logout.

**Test and validation approach.** Test both platforms with slow networks, revoked sessions, interrupted playback, family switching and RTL screen readers. Compare results with the web account.

### Acceptance criteria

- Change a notice and retire a package in the portal. Both clients refresh on reconnect, preserve earlier orders and reject an unauthorized purchase through a stale link.
- Both apps complete approved learner and parent journeys with consistent permissions and progress.
- Release builds pass device and store checks. Existing web users retain access during rollout.

<a id="phase-3b"></a>

## Phase 3B — Educational assistant and interactive practice

**Goal.** Provide reviewed learning support grounded in approved educational content.

**Description.** Pilot assistance, pronunciation, listening and level-based recommendations independently before wider release.

**Dependencies.** 2A, separate Phase Three approval, validated curriculum and progress data, consent and processor review, approved evaluation benchmarks and budget.

**BRS references.** §§3, 6, 9, 16, 17 Phase Three items 2–5.

### Execution order and session choice

Start with 20 reviewed prompts per language, including unsupported requests. Propose at least 18 appropriate answers per language and zero privacy or unauthorized advice failures as pilot criteria, subject to educator review. Run the smallest opt-in pilot and compare results with the agreed rubric before expansion.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 3B.1, 3B.4, 3B.5 | Cloud | Prepare evaluation cases, restrictions and recommendation logic against approved examples. |
| 3B.2–3B.3 | Cloud with access | Run controlled assistant and speech pilots with authorized endpoints, test audio and usage limits. |
| Local exception | Local only when needed | Only for required microphone tests or consented material restricted to a specific workstation. |

**Human input.** Owner reviews processing and consent. Qualified educators assess outputs and pilot participants opt in.

### Implementation checklist

- [ ] 3B.1 Define permitted content, age settings, instructor escalation, evaluation rubrics and cost ceilings. Exclude protected specialist records from assistant inputs.
- [ ] 3B.2 Build a curriculum-grounded assistant that identifies its lesson sources and defers unsupported questions to staff.
- [ ] 3B.3 Pilot opt-in pronunciation and listening exercises with replay, retention limits and teacher review. Keep automated feedback separate from certification.
- [ ] 3B.4 Recommend unlocked practice from learner level and progress. Explain recommendations, allow dismissal and add interactive exercises with independent enable controls.
- [ ] 3B.5 Provide separate owner switches for the assistant, recording, recommendations and practice pilots. Limit approved sources, audiences and usage. Require staff review of flagged outputs.

**Deliverables.** Restricted pilot, evaluation dataset, reviewer findings, cost report and disable controls.

**Risks and controls.** Incorrect religious instruction, accent bias and unintended data sharing require qualified reviewers, representative samples and strict data boundaries.

**Test and validation approach.** Evaluate bilingual prompts, out-of-syllabus requests, different accents, refused consent and provider outages. Compare recommendations with prerequisites and teacher judgments.

### Acceptance criteria

- Disable speech for one pilot group. New audio collection stops for that group while ordinary lessons continue. No private beneficiary file enters assistant retrieval.
- Reviewers confirm pre-agreed accuracy and suitability thresholds. No restricted record appears in evaluation outputs.
- Declining audio or disabling the pilot leaves normal learning intact. Recommendations respect access and prerequisites.

<a id="phase-3c"></a>

## Phase 3C — Additional markets, languages and specialist tools

**Goal.** Expand localized offerings for worldwide learners while restricting regulated services to verified scopes.

**Description.** Repeat the market readiness process for each locale and proposed professional tool.

**Dependencies.** 2B, separate Phase Three approval, market demand, local professional review, language reviewers, supported vendors and funded rollout.

**BRS references.** §§3.4, 5, 9–10, 16, 17 Phase Three items 6–7.

### Execution order and session choice

Define eligibility separately from language. Validate one pilot locale and its rollback before enabling additional services.

| Tasks | Codex session | Work and prerequisites |
|---|---|---|
| 3C.1–3C.2 | Cloud | Draft market rules and translations and test locales with fixtures. Prepare admin permission tests. |
| 3C.3–3C.4, 3C.5 | Cloud with access | Run restricted pilots and rollout rehearsals with authorized staging, vendor and monitoring access. |
| Local exception | Local only when needed | Only for region-bound or physical-device checks unavailable in approved remote environments. |

**Human input.** Owner leads country review. Language reviewers and qualified professionals validate localized tools. Development lead controls technical rollout.

### Implementation checklist

- [ ] 3C.1 Extend the market matrix for local qualifications, permitted services, data handling, consent, payments, refunds and support hours.
- [ ] 3C.2 Translate content, navigation, emails, forms, reports and policies. Validate currency formatting, time zones and text direction.
- [ ] 3C.3 Pilot each new specialist tool with assigned professionals. Document intended use, evidence, limits and human review.
- [ ] 3C.4 Enable approved combinations of market, language, provider and service progressively. Monitor incidents and rehearse disabling one market independently.
- [ ] 3C.5 Let the owner manage localized copy, service eligibility, provider restrictions and feature availability by jurisdiction. Require evidence and expiry dates for restricted services. Preserve worldwide registration.

**Deliverables.** Market readiness file, translated release, approved tool register and rollout evidence.

**Risks and controls.** A translated page may imply service availability. Enforce eligibility in discovery, checkout, booking and professional actions.

**Test and validation approach.** Run local reviewer journeys, an unsupported purchase, expired license, report export and market rollback. Repeat original bilingual smoke tests.

### Acceptance criteria

- Disable one restricted service in a test country. A learner there can still register and access an eligible course. Direct booking for the disabled service fails and other countries remain unaffected.
- Only approved market and service combinations are purchasable. Unapproved tools are inaccessible.
- Local reviewers accept the full journey. Disabling the new market preserves earlier markets and records.

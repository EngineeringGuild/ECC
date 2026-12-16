CONCEPT - NO LICENSING VALUE - NO SAFETY CLAIM


DOCUMENT STATUS: DRAFT - NOT ACCEPTED (PLN5 does not self-accept its own deliverables).
GOVERNANCE CHAIN: CFO11 reviews -> CTO1 approves -> Owner (Caio Castilho, CLI01 / COL01; legacy seed alias HUM01 pending OD-PM-02) decides all Class C gates.
EXECUTION POSTURE: Read-only repository Opening Tab, SUPER SWEEP, DIAGNOSIS, Guild-standard architecture, interface/synchronization baseline (reactor first), and lane-executable upgrade/disposition plan. Zero GitHub edits, zero commits to main, zero force pushes, zero Class C usurpation, zero external contacts, zero invented PRJ/CLI/COL/HUM/IDEA numbers. Everything not substantiated by inspected files is explicitly marked NOT VERIFIED. Paid international standard clauses are never quoted or paraphrased.
PLN5-PROJ-ECC-WS01_v1.0.0 — Opening Tab: Super Sweep, Diagnosis, Architecture & Upgrade Plan (ECC)
Document Control
Field
	Value
	Document ID
	PLN5-PROJ-ECC-WS01_v1.0.0.md
	Version (SemVer 2.0.0)
	1.0.0 (Opening Tab baseline under the 2026-12-14 1-repo-per-PRJ model)
	Date
	2026-12-15 (-03:00)
	Target Repository
	EngineeringGuild/ECC (https://github.com/EngineeringGuild/ECC, Public fork of affaan-m/ECC, MIT License, JavaScript)
	Local Checkout
	None in the 28-repo local checkout set (~/ProjectsAI/engineering-guild, confirmed by prompt & PROJECT-INVENTORY.md)
	Drive Reading Copy / Bundle Check
	VERIFIED ABSENT in 00_PUBLICADO/projetos/leitura/ and VERIFIED ABSENT in 00_PUBLICADO/projetos/copia/ (checked 2026-12-15)
	Register Anchor (v0.1.0 Active Seed)
	REPO-048 / PRJ48 / PRJ48-WS01 (state: active, priority: 3, wave_lane: candidate - not tabled, version: GitHub @ 2026-06-11, last_push: 2026-06-11, size_kb: 36797, owner_agent: unassigned - PLN5 to confirm, per PROJECTS-REGISTER_v0.1.0.csv L49)
	Register Anchor (v1.1.0 Reconciled Draft)
	PRJ48 / PRJ48-WS01 (seed_prj_v0_1_0: PRJ48, seed_id: REPO-048, priority_tier: P3_PORTFOLIO, state: active, frozen_flag: FALSE, client_id: CLI01, owner_col_id: COL01, per PLN5-NUMBERING-PM-ARCH_v1.1.0.md L135/L193; zero PRJ drift; pending Owner Class C Gate OD-PM-01)
	Legacy IDEA Binding
	NONE ASSIGNED (REPOSITORY_RATIONALIZATION_MATRIX.md L27349: "Do not classify as product without IDEA ratification")
	GitHub Disk Usage / Idle Age
	36,797 KB (~35.93 MiB; #6 largest of 53 org repos) / 187 calendar days idle since 2026-06-11 as of 2026-12-15 (public GitHub org card shows Updated on Jun 10)
	Author / Planner
	PLN5 (Engineering Guild Planner / PMO)
	Mechanical Executor
	CRD8 (Hermes; seed pointer: 10_COMPONENT_MASTER/t1/handoffs/PLN5-PROJECTS/ — local host directory NOT VERIFIED from Drive)
	Governance Chain
	CFO11 reviews -> CTO1 approves -> Owner (CLI01 / COL01) decides all Class C gates
	Delivery Target
	Google Drive 02_ENTREGAS (PLN5-PROJ-ECC-WS01_v1.0.0.md)
	Primary PMO Recommendation
	DO NOT ASSUME GREEN (RED / OPAQUE / STALLED FORK). Keep ECC strictly quarantined from upstream-branch edits per GUILD_REPO_MAP.md §3.5. Execute WV01 LN01 (read-only mirror, commit-SHA inventory, and Gitleaks/hook safety audit via CRD8), then resolve Disposition & IDEA Binding via Owner Class C Gate OD-ECC-01 (Option A — Recommended: retain as a read-only pinned-SHA reference mirror consumed by ops-247/agent-os/memory-AI/Library-AI with Guild governance hosted externally; Option B: archive/remove the org fork and consume affaan-m/ECC directly by pinned commit/plugin).
	0. Evidence Read, Verification Boundary & Declared Surfaces
0.1 Primary Evidence Opened and Verified (2026-12-15)
Source
	Location / Identifier
	Verified State
	Key Facts Established
	PROJECTS-REGISTER_v0.1.0.csv
	Drive 01_PEDIDOS/ (53 rows, 15 cols)
	VERIFIED (L1, L49)
	Row REPO-048 / PRJ48 / PRJ48-WS01: ECC, purpose "Agent harness performance optimization (fork)", state: active, priority: 3, wave_lane: candidate - not tabled, version: GitHub @ 2026-06-11, last_push: 2026-06-11, size_kb: 36797, owner_agent: unassigned - PLN5 to confirm. Ranks #6 of 53 repos by disk size.
	PROJECT-INVENTORY.md
	Drive 01_PEDIDOS/ (2026-12-14)
	VERIFIED (L65)
	Confirms ECC is GitHub-only (absent from the 28-repo local checkout set under ~/ProjectsAI/engineering-guild), 36797 KB, 2026-06-11 push, PRJ48, PRJ48-WS01, priority: 3.
	PLN5-NUMBERING-PM-ARCH_v1.1.0.md
	Drive 02_ENTREGAS/ (2026-12-14)
	VERIFIED (L135, L193)
	Reconciled 53-repo draft preserves PRJ48 -> PRJ48 (REPO-048, P3_PORTFOLIO, active, frozen_flag: FALSE, CLI01, COL01, PRJ48-WS01), subject to Owner Class C Gate OD-PM-01 and the 5-open-project-lane cap (pln5_gate.py) with PRJ02 critical-path exemption.
	CTO1-PROJECTS-PROGRAM-REQUEST_v1.0.0.md
	Drive 01_PEDIDOS/ (2026-12-12)
	VERIFIED
	Places ECC in Priority 3 ("the rest"); mandates reactor-first synchronization and instructs PLN5 to propose freeze/archive when a repo does not serve the reactor or a base project (Owner decides).
	Engineering-Guild Reading Copy (Engineering-Guild__docs__01.txt)
	Drive 00_PUBLICADO/projetos/leitura/Engineering-Guild/ (rebuilt 2026-12-14)
	VERIFIED (6 exact hits)
	(1) docs/guild/audit/REPOSITORIES.json L30404–30408: "repository": "EngineeringGuild/ECC", "default_branch": "main", "github_archived": false, "coverage": "INVENTORY_ONLY". (2) docs/guild/GUILD_REPO_MAP.md §3.5 L26810: "Forks (third-party)... Do not touch their branches; decide whether they stay in the organization." (3) docs/guild/REPOSITORY_RATIONALIZATION_MATRIX.md L27349 & L27394–27395: "Retain pending portfolio binding / Do not classify as product without IDEA ratification / bind to a canonical IDEA/support role or formally retain as independent infrastructure." (4) docs/guild/audit/INSTRUCOES_LIMPEZA_DE_BRANCHES.md L29949: "Cópias de projetos de terceiros... As branches são do projeto original." (5) docs/executions/sites-online/PRIORITY_LIST.md L21199: excluded from web release queue as "third-party or template."
	ops-247 Reading Copy (ops-247__docs__01.txt & ops-247__runlog__01.txt)
	Drive 00_PUBLICADO/projetos/leitura/ops-247/ (rebuilt 2026-12-15 00:52 -0300)
	VERIFIED (L44, L667–703, L1616; runlog 2026-06-11)
	docs/08_EXTERNAL_TOOLKITS.md (updated 2026-07-12) documents incorporation on 2026-06-11 (ENG-128, MIT license, commercial use allowed): org fork EngineeringGuild/ECC with weekly sync-upstream.yml (Mondays 04:00 UTC, merge-upstream), local clone originally at C:\Users\caioa\guild-tools\ECC (later mapped to _toolkits/ECC in STANDARDIZATION_PROGRAM.md L1616), Claude Code plugin install (/plugin marketplace add affaan-m/ECC -> /plugin install ecc@ecc) marked ⏳ pending, reported upstream inventory (64 agents, 261 skills, 29 rules, hooks, MCP configs, AgentShield / 1,282 tests), usage map across Library-AI, BOSS, agent-os, memory-AI, ops-247, and 004/eng geral, and strict untrusted-third-party-content rule (L699).
	PLN5-E1-INTEGRATION-MATRIX.yaml
	Drive 02_ENTREGAS/ (2026-12-09)
	VERIFIED (L1211–1217)
	Lists ECC under third_party_forks with disposition: "Third-party forks; do not integrate or modify branches (GUILD_REPO_MAP.md §3.5)."
	PLN5-WV32-STANDARDS-REGISTER_v1.0.0.md & CTO1-WV32-STANDARDS-REGISTER-REVIEW_v1.0.0.md
	Drive 02_ENTREGAS/ (2026-12-10/11)
	VERIFIED
	Confirms paid/not-on-shelf status of ISO 10007:2017, ISO/IEC/IEEE 15289:2019, IEC/ISO 81346 series, and ANSI/ANS-5.1; free on-shelf status of IAEA SSR-3.
	Public GitHub Org Listing (https://github.com/EngineeringGuild)
	Live search capture (2026-12-15)
	VERIFIED (org card only)
	Confirms EngineeringGuild/ECC is Public, "Forked from affaan-m/ECC", description "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.", primary language JavaScript, MIT license, Updated on Jun 10.
	Drive Mirror Folders (00_PUBLICADO/projetos/leitura & copia)
	Drive folder queries (2026-12-15)
	VERIFIED ABSENT
	Zero reading-copy folders and zero .bundle archives exist for ECC.
	0.2 Hard NOT VERIFIED Boundaries
Direct inspection of https://github.com/EngineeringGuild/ECC returned access blocked from cloud browse tools, and no Drive reading copy, Git bundle, or local checkout exists. Accordingly, the following items are strictly NOT VERIFIED until CRD8 executes WV01 LN01:


* Live HEAD commit SHA, commit history, branch list, tag list, and exact divergence (commits ahead/behind) relative to upstream affaan-m/ECC.
* Exact internal directory tree, file count, binary/media breakdown explaining the 36,797 KB disk footprint, and whether git-lfs is used.
* Actual current counts and contents of agents, skills, rules, hooks, MCP configs, and AgentShield (the 64 agents / 261 skills / 29 rules / 1,282 tests figures in ops-247:docs/08_EXTERNAL_TOOLKITS.md are secondary 2026-06-11 notes, not a live audit of EngineeringGuild/ECC).
* package.json, package-lock.json / pnpm-lock.yaml, Node.js engine version, third-party npm dependencies, and npm audit / CVE status.
* .github/workflows/sync-upstream.yml contents, Actions run history, failure logs, GitHub branch protection rules, Dependabot/secret-scanning alerts, open PRs, and open issues.
* Presence or absence of .guild/project.yaml, .boss/app.manifest.yaml, LOCK.yaml, VERSION, CHANGELOG.md, SECURITY.md, and per-file SPDX/MIT license headers.
* Current host-side existence and dirty state of _toolkits/ECC (formerly C:\Users\caioa\guild-tools\ECC), Claude Code plugin status (ecc@ecc), and 10_COMPONENT_MASTER/t1/handoffs/PLN5-PROJECTS/.
* All paid clause text of ISO 10007, ISO 19650, ISO/IEC 81346, ISO/IEC/IEEE 42010, ISO/IEC/IEEE 15289, ISO 21511, ISO 31000, and ASME codes (never paraphrased).
0.3 Declared Surfaces (Owner Surfaces Rule 2026-12-09 & GSP-0019)
Per the Owner Surfaces Rule (CTO1-STD-PROJECT_UPGRADE_PACK.md v1.1.0), every Guild project has a backoffice surface and is never declared as having "no web surface." Because ECC is a third-party fork whose upstream branches must not be mutated (GUILD_REPO_MAP.md §3.5), its surfaces are structured as follows:


Surface
	Type
	Current State (2026-12-15)
	Target State (Guild Standard)
	Exposure & Access Control
	Public Upstream Fork Repository
	Public GitHub repo (EngineeringGuild/ECC)
	ACTIVE / STALLED (Public, main, last push 2026-06-11, INVENTORY_ONLY)
	Pinned read-only provenance mirror of affaan-m/ECC (if retained under OD-ECC-01 Option A) or archived (OD-ECC-01 Option B); zero Guild-internal files or secrets committed
	Public (read-only mirror of MIT upstream; zero Class B/C Guild data permitted)
	Level-0 Backoffice Surface (GSP-0019)
	Guild Portfolio Backoffice page (backoffice.engguild.com/projeto/ecc/) + static JSON feed hosted in Guild hub/ops (Engineering-Guild or ops-247, not on ECC's upstream main)
	MISSING (PRIORITY_LIST.md L21199 excludes ECC as third-party; no .boss/app.manifest.yaml verified)
	Read-only Level-0 backoffice card tracking pinned upstream SHA, last sync date, hook-audit status, consuming Guild repos (LOCK.yaml refs), open Class C gates (OD-ECC-01..04), and security scan date
	Private — behind Cloudflare Access (backoffice.engguild.com)
	Drive Mirror Surface (00_PUBLICADO)
	00_PUBLICADO/projetos/copia/ECC.bundle + selective index in leitura/ECC/
	ABSENT (0 files)
	Read-only .bundle + metadata/manifest index (excluding bulk binaries/node_modules if any) generated by CRD8 in WV01 LN01
	Internal Guild Drive (GUILD-MIRROR, read-only)
	1. SUPER SWEEP (Repository As-Is)
Operational Readiness Verdict: RED / OPAQUE (INVENTORY_ONLY) — STALLED EXTERNAL FORK
Do not assume a green state. EngineeringGuild/ECC is a 36.8 MB public third-party fork that has received zero verified pushes in 187 days, has zero local or Drive mirrors, carries executable hook/MCP/script surfaces classified as untrusted by Guild operations policy, and sits at the center of a four-way portfolio governance contradiction.
1.1 Structure & Disk Footprint
* Origin & Visibility: Public fork of affaan-m/ECC ("The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond"), primary language JavaScript, MIT license, default_branch: "main", github_archived: false.
* Footprint Anomaly: 36,797 KB (~35.93 MiB) makes ECC the 6th largest repository in the entire 53-repo EngineeringGuild organization (larger than engineering-forge, heroes_crypto, uranium-park, and parque-uranio-plataforma). The exact cause of this 36.8 MB footprint (historical git packs, bundled media/docs, vendor libraries, or test fixtures) is NOT VERIFIED.
* Reported Composition (ops-247 Secondary Record, 2026-06-11): ops-247:docs/08_EXTERNAL_TOOLKITS.md L683 records 64 agents, 261 skills, 29 rules, hooks, MCP configs, and AgentShield. Current tree structure and file counts on EngineeringGuild/ECC HEAD are NOT VERIFIED.
1.2 Age & Synchronization Health
* Idle Duration: last_push: 2026-06-11 in PROJECTS-REGISTER_v0.1.0.csv (187 calendar days idle as of 2026-12-15); public GitHub org card shows Updated on Jun 10 (1-day timezone or pushedAt/updatedAt offset).
* Stalled Auto-Sync Proof: ops-247:docs/08_EXTERNAL_TOOLKITS.md L673 states that EngineeringGuild/ECC was configured with .github/workflows/sync-upstream.yml to run merge-upstream every Monday at 04:00 UTC. Because no push has occurred since 2026-06-11, either (a) sync-upstream.yml was never merged/enabled on the fork, (b) GitHub automatically disabled scheduled Actions after 60 days of inactivity or blocked them under the Guild's GitHub Actions billing/spending-limit issue, or (c) upstream merge conflicts broke the job. The exact root cause in GitHub Actions logs is NOT VERIFIED.
1.3 Quality, Tests & Documentation
* Code & Harness Quality: NOT VERIFIED (no readable tree or bundle).
* Automated Tests: ops-247:docs/08_EXTERNAL_TOOLKITS.md L694 cites AgentShield with 1,282 tests for auditing Claude configurations, but zero tests have been executed or verified by Guild CI or CRD8 on EngineeringGuild/ECC.
* Documentation & Guild Standards: Upstream README.md, SKILL.md format, and license files are NOT VERIFIED. Guild-standard documents (.guild/project.yaml, .boss/app.manifest.yaml, VERSION, CHANGELOG.md, CONCEPT banner) are NOT VERIFIED and should not be injected into upstream-tracking main while GUILD_REPO_MAP.md §3.5 remains in force.
1.4 Security & Supply-Chain Posture
* Untrusted Executable Surface: Unlike passive Markdown reference repos, ECC explicitly includes Claude Code / agent hooks, scripts, and MCP server configurations (ops-247 L683). ops-247 L699 establishes a hard security rule: "Conteúdo de terceiros = dados não confiáveis até revisão: hooks/scripts só ativados após leitura." No line-by-line hook/script security review record exists in Drive.
* Public Exposure Hazard: Because EngineeringGuild/ECC is Public, any accidental push of Guild internal paths, .env files, tokens, or proprietary MNR1/client context would become immediately public.
* Vulnerability & Secret Scanning: Gitleaks, Trivy, Semgrep, and npm audit results are NOT VERIFIED.
* Licensing: Public GitHub card and ops-247 L669 confirm MIT license at the repository level (permitting commercial use), but per-file license headers, third-party sub-components, and NOTICE requirements are NOT VERIFIED.
1.5 Versioning & Dependencies
* Versioning: Register records GitHub @ 2026-06-11. Upstream Git tags, SemVer adherence, and release cadence are NOT VERIFIED.
* Dependencies: package.json, lockfiles, Node.js/npm/pnpm versions, and external API/MCP server runtime dependencies are NOT VERIFIED.
1.6 Operational State Summary
Dimension
	Verified State (2026-12-15)
	Status
	Visibility & Archive Flag
	Public, github_archived: false, default_branch: main
	AMBER (public exposure guard required)
	Mirror & Inspection Coverage
	Absent in leitura/, copia/, and local checkout set (INVENTORY_ONLY)
	RED (opaque)
	Upstream Sync (sync-upstream.yml)
	Stalled since 2026-06-11 (187 days idle)
	RED (broken/inactive)
	Security & Hook Audit
	Untrusted third-party hooks/MCP configs; zero audit record
	RED (unverified supply chain)
	Portfolio & IDEA Governance
	4-way contradiction across Register, Repo Map, Rationalization Matrix, and ops-247
	RED (governance drift)
	Reactor (PRJ02) Critical-Path Impact
	Zero direct dependency; indirect developer-tooling reference only
	GREEN (no reactor blocker)
	2. DIAGNOSIS (Findings Table)
ID
	Severity
	Domain
	Verified Evidence
	What Is Missing
	What Is NOT VERIFIED
	Proposed Fix
	ECC-F01
	BLOCKER
	Mirror / Visibility / Supply Chain
	REPOSITORIES.json L30404–30408 (coverage: INVENTORY_ONLY); Drive leitura/ & copia/ queries (0 matches); PROJECT-INVENTORY.md L65 (no local checkout); ops-247 L683/L699 (hooks, scripts, MCP configs = untrusted third-party code).
	Read-only Git bundle (copia/ECC.bundle), file-tree census, commit-SHA pin, and static hook/script/MCP security audit.
	Full file tree, commit SHA, hook/script source code, MCP configs, and actual agent/skill/rule counts.
	Execute WV01 LN01 (CRD8 read-only clone -> ECC.bundle + Gitleaks + hook/MCP inventory) before any consumption or activation.
	ECC-F02
	HIGH
	Operations / CI Sync
	ops-247:docs/08_EXTERNAL_TOOLKITS.md L673 documents weekly Monday 04:00 UTC sync-upstream.yml; PROJECTS-REGISTER_v0.1.0.csv L49 shows last_push: 2026-06-11 (187 days idle).
	Working sync mechanism or formal decision to replace automatic upstream merges with manual pinned-SHA pulls.
	.github/workflows/sync-upstream.yml contents, GitHub Actions billing/run logs, and upstream affaan-m/ECC commit delta.
	Inspect workflow & upstream delta in WV01 LN01; lock sync policy (pinned-SHA manual update recommended over blind auto-merge) in OD-ECC-02.
	ECC-F03
	HIGH
	Portfolio Governance
	Four-way contradiction: (1) PROJECTS-REGISTER_v0.1.0.csv L49 = active; (2) GUILD_REPO_MAP.md §3.5 L26810 & PLN5-E1-INTEGRATION-MATRIX.yaml L1211–1217 = "do not integrate or modify branches; decide whether they stay"; (3) REPOSITORY_RATIONALIZATION_MATRIX.md L27349 = "Retain pending portfolio binding; do not classify as product without IDEA ratification"; (4) ops-247 L685–695 = active reference for 6 Guild projects.
	Single ratified portfolio disposition (retain-reference-mirror vs. archive/remove), assigned owner_agent, and canonical binding to an approved Guild role/IDEA.
	Owner's current strategic preference on retaining vs. archiving third-party org forks (OD-ECC-01).
	Submit Class C Decision Paper OD-ECC-01 in WV01 LN02 to unify all four registers under one state.
	ECC-F04
	HIGH
	Surfaces / Backoffice (GSP-0019)
	PRIORITY_LIST.md L21199 excludes ECC as "third-party or template"; CTO1-STD-PROJECT_UPGRADE_PACK.md v1.1.0 mandates a Level-0 Backoffice for every project; GUILD_REPO_MAP.md L26810 forbids modifying fork branches.
	Externalized Level-0 Backoffice telemetry record (backoffice.engguild.com/projeto/ecc/) hosted in Guild hub/ops so ECC satisfies the Surfaces Rule without polluting upstream main.
	Presence of .guild/project.yaml or .boss/app.manifest.yaml in ECC.
	Create externalized ecc registry/backoffice descriptor in Engineering-Guild / ops-247 during WV02 LN01 (zero commits to ECC main).
	ECC-F05
	MEDIUM
	Security / Local Host Drift
	ops-247:docs/08_EXTERNAL_TOOLKITS.md L683 lists Claude Code plugin install (/plugin install ecc@ecc) as ⏳ pending; STANDARDIZATION_PROGRAM.md L1616 relocates local clones to _toolkits/ECC.
	Verified inventory of which Guild hosts (PC-GUILD, DELL-I5, Mac) currently have _toolkits/ECC or the ecc@ecc plugin installed and whether any hooks are active.
	Live host filesystem _toolkits/ECC, ~/.claude/ plugin configs, and active hook execution on workstations.
	CRD8 checks local host paths and Claude plugin state (read-only) in WV01 LN01; require Owner Class C gate OD-ECC-03 before enabling any hook.
	ECC-F06
	MEDIUM
	Disk Footprint / Binary Hygiene
	PROJECTS-REGISTER_v0.1.0.csv L49 records 36,797 KB (~35.93 MiB), #6 largest repo in EngineeringGuild.
	Size breakdown by directory/file type and verification that ECC does not carry unwanted binaries, vendored node_modules, or oversized git history.
	Packfile size, largest blobs, binary asset ratio, and git-lfs usage.
	Run git count-objects -v and top-20 blob size audit during WV01 LN01.
	ECC-F07
	MEDIUM
	Quality / Tests / Dependencies
	ops-247 L694 references AgentShield (1,282 tests) and JS/TS/Python rules; zero Guild-verified test runs exist.
	Verified dependency manifest (package.json), lockfile integrity, npm audit report, and baseline test pass/fail status (specifically AgentShield if retained for ops-247).
	package.json, lockfiles, Node.js version, CVE counts, and actual test execution results.
	Run offline/isolated dependency & license inspection + AgentShield smoke check in WV02 LN02 (only if OD-ECC-01 = Retain).
	ECC-F08
	LOW
	Metadata / Timestamp Drift
	PROJECTS-REGISTER_v0.1.0.csv L49 records last_push: 2026-06-11; public GitHub org card displays Updated on Jun 10.
	Exact UTC pushed_at and HEAD commit timestamp reconciled in PROJECTS-REGISTER.
	Exact GitHub API pushed_at vs. updated_at timestamps.
	Reconcile exact HEAD commit date and SHA in WV01 LN01 and update register rows upon approval.
	ECC-F09
	LOW
	Licensing / Attribution Hygiene
	Public org card & ops-247 L669 confirm MIT license at repo level; ops-247 L690 plans selective indexing into Library-AI (Creator Buddy corpus).
	SPDX license verification and upstream attribution manifest before any selective ingestion of ECC skills/rules into Library-AI or skills.
	Presence of mixed-license sub-directories, third-party NOTICE files, or non-MIT scripts inside ECC.
	Generate SPDX/license inventory in WV01 LN01 and require attribution check in WV03 LN01 before any downstream ingestion.
	3. Upgrade / Improvement Plan (Smallest First, Task Control & WS + WV + LN Structure)
3.1 Priority & Capacity Governance
* Priority Tier: Priority 3 (P3_PORTFOLIO) — strictly subordinate to Priority 1 (P1_REACTOR / PRJ02 parque-uranio critical path) and Priority 2 (P2_GUILD_BASE).
* 5-Lane Cap Enforcement: Subject to the Guild 5-open-project-lane cap (pln5_gate.py). PRJ48-WS01 must never preempt an active PRJ02 reactor lane or a P2_GUILD_BASE blocker.
* Branch & Fork Safety Rule: Zero direct edits to EngineeringGuild/ECC main or upstream branches (GUILD_REPO_MAP.md §3.5). All Guild-owned manifests, pins, and Level-0 backoffice records live in Guild-owned repositories (Engineering-Guild, ops-247, Library-AI, agent-os, memory-AI) unless the Owner explicitly authorizes a detached Guild fork under OD-ECC-01.
3.2 WS + WV + LN Phased Plan (Smallest First)
WS
	Wave (WV)
	Lane (LN)
	Priority
	Goal & Deliverable
	Entry Gate
	Exit Gate
	PRJ48-WS01
	WV01 (Inventory, Security Audit & Disposition)
	LN01
	P3-1 (Start Here)
	Read-only mirror (ECC.bundle), top-20 blob/size census, HEAD SHA vs. upstream affaan-m/ECC delta, Gitleaks/hook/MCP/SPDX static scan, and local host _toolkits/ECC check (CRD8).
	CFO11 review + CTO1 approval of this Opening Tab + free slot in 5-lane cap
	PLN5-PROJ-ECC-WS01-ADDENDUM_v1.1.0.md + ECC.bundle in 00_PUBLICADO/projetos/copia/
	PRJ48-WS01
	WV01
	LN02
	P3-2
	Owner Class C Disposition & Governance Package (OD-ECC-01..OD-ECC-04): Retain as pinned reference mirror vs. Archive/Remove fork; IDEA/role binding; sync policy; hook-activation policy.
	WV01 LN01 audit complete
	Owner (CLI01/COL01) signed decision on OD-ECC-01..04
	PRJ48-WS01
	WV01
	LN03
	P3-3
	Register & Hub Reconciliation: align PROJECTS-REGISTER, GUILD_REPO_MAP.md, REPOSITORY_RATIONALIZATION_MATRIX.md, PLN5-E1-INTEGRATION-MATRIX.yaml, and assign owner_agent.
	OD-ECC-01 signed
	Zero contradictions across all 4 Guild registers (PR to staging, never main)
	PRJ48-WS01
	WV02 (Target Architecture & Contracts — only if OD-ECC-01 = Retain)
	LN01
	P3-4
	Externalized Guild Metadata & Level-0 Backoffice: publish read-only ecc manifest + GSP-0000 LOCK.yaml pinned-SHA contract + backoffice.engguild.com/projeto/ecc/ JSON feed in Guild hub/ops (zero commits to ECC main).
	OD-ECC-01 = Retain
	Backoffice JSON validates against Guild schema; zero edits to ECC upstream branches
	PRJ48-WS01
	WV02
	LN02
	P3-5
	Dependency, CVE & AgentShield Verification: offline/sandbox audit of package.json/lockfiles + isolated test run of AgentShield to verify whether ops-247 can safely use it for Claude config auditing.
	WV02 LN01 complete
	Signed AgentShield & CVE audit report reviewed by CFO11/CTO1
	PRJ48-WS01
	WV03 (Controlled Downstream Consumption — only if OD-ECC-01 = Retain)
	LN01
	P3-6
	Selective Reference Mapping & Attribution: map specific audited patterns (orch-* -> agent-os, memory hooks -> memory-AI, SKILL.md+meta -> Library-AI, rules -> skills) with MIT/SPDX provenance and pinned commit SHA.
	WV02 LN02 green + OD-ECC-04 signed
	ECC-CONSUMPTION-MAP_v1.0.0.md with zero blind hook copies
	PRJ48-WS01
	WV03
	LN02
	P3-7
	Sync Runbook & Drift Guard: replace stalled sync-upstream.yml (or disable it per OD-ECC-02) with a documented quarterly/on-demand pinned-SHA review + LOCK.yaml drift check.
	OD-ECC-02 signed
	Tested CRD8 sync runbook; zero unreviewed upstream auto-merges
	PRJ48-WS01
	WV04 (Baseline Release / Closure)
	LN01
	P3-8
	Baseline Release Tag / Archive Closure: cut v1.0.0 governance baseline (in Guild wrapper/register, not upstream main) OR execute REPOSITORY_RATIONALIZATION_MATRIX.md §9 No-Loss Archive Gate if OD-ECC-01 = Archive.
	WV03 complete (or OD-ECC-01 = Archive)
	CFO11 review + CTO1 approval + Owner final sign-off
	3.3 Task Control Table (pup-tasks/1 Aligned)
Task ID
	WV / LN
	Title (Imperative)
	Size
	Class
	Executor
	Depends On
	Acceptance Criteria
	Negative Test
	Evidence Anchor
	ECC-T01.01
	WV01 LN01
	Mirror EngineeringGuild/ECC read-only into 00_PUBLICADO/projetos/copia/ECC.bundle and capture SHA/size census
	S (<2h)
	A
	CRD8
	None (after tab approval)
	ECC.bundle exists in Drive copia/; git bundle verify passes; exact HEAD SHA, commit date, branch/tag count, and top-20 blobs recorded.
	Fail if any write/push is issued to GitHub or main, or if git bundle verify exits non-zero.
	ECC-F01, ECC-F06, ECC-F08
	ECC-T01.02
	WV01 LN01
	Run static security, secret, hook/MCP, and SPDX license scan on read-only ECC checkout
	S (<2h)
	A
	CRD8
	ECC-T01.01
	Gitleaks report (0 exposed Guild secrets), complete inventory of all hooks/scripts/MCP configs, and SPDX license list saved to 02_ENTREGAS.
	Fail if any hook/script is executed during scan or if any secret value is printed in output.
	ECC-F01, ECC-F05, ECC-F09
	ECC-T01.03
	WV01 LN01
	Inspect local host _toolkits/ECC and Claude Code ecc@ecc plugin state (read-only)
	S (<1h)
	A
	CRD8
	None
	Written host status note (PC-GUILD / DELL-I5) confirming presence/absence of _toolkits/ECC and whether ecc@ecc hooks are active.
	Fail if any plugin is installed, enabled, or modified without OD-ECC-03.
	ECC-F05, ops-247 L683/L1616
	ECC-T01.04
	WV01 LN02
	Author Owner Class C Decision Paper (OD-ECC-01..OD-ECC-04)
	S (<2h)
	B (draft) / C (sign)
	PLN5 -> CFO11 -> CTO1 -> Owner
	ECC-T01.01, ECC-T01.02, ECC-T01.03
	Decision paper presents Retain vs. Archive options, IDEA/role binding, sync policy, and hook policy with concrete risks and zero PLN5 self-decision.
	Fail if PLN5 marks any Class C gate as decided without explicit Owner sign-off.
	ECC-F02, ECC-F03, ECC-F05
	ECC-T01.05
	WV01 LN03
	Reconcile ECC status across all 4 Guild registers on a staging PR
	S (<1h)
	B
	CRD8
	ECC-T01.04
	PROJECTS-REGISTER, GUILD_REPO_MAP.md, REPOSITORY_RATIONALIZATION_MATRIX.md, and PLN5-E1-INTEGRATION-MATRIX.yaml match OD-ECC-01 verbatim.
	Fail if PR targets main or leaves conflicting state strings across the 4 files.
	ECC-F03
	ECC-T02.01
	WV02 LN01
	Publish externalized GSP-0019 Level-0 Backoffice feed and GSP-0000 LOCK.yaml pin for ECC
	S (<2h)
	B
	CRD8
	ECC-T01.05 (OD-ECC-01=Retain)
	Static JSON telemetry for backoffice.engguild.com/projeto/ecc/ and pinned-SHA LOCK.yaml validate cleanly in Guild hub/ops.
	Fail if any commit is pushed to EngineeringGuild/ECC main or if SHA is unpinned (latest/HEAD).
	ECC-F04, GSP-0000, GSP-0019
	ECC-T02.02
	WV02 LN02
	Audit package.json, CVEs, and AgentShield in an isolated sandbox
	M (<1d)
	B
	CRD8
	ECC-T02.01
	Reproducible sandbox report showing dependency CVE counts and AgentShield pass/fail output without network/host side effects.
	Fail if run directly on a production or parque-uranio working tree.
	ECC-F07, ops-247 L694
	ECC-T03.01
	WV03 LN01
	Build ECC-CONSUMPTION-MAP_v1.0.0.md linking audited patterns to consumer repos
	M (<1d)
	B
	PLN5
	ECC-T02.02, OD-ECC-04
	Every consumer (agent-os, memory-AI, BOSS, Library-AI, ops-247, skills) lists exact pinned SHA, file path, MIT attribution, and review status.
	Fail if any unreviewed hook or unattributed file is approved for ingestion.
	ECC-F09, ops-247 L685–695
	ECC-T03.02
	WV03 LN02
	Implement approved sync runbook (OD-ECC-02) and drift check
	S (<2h)
	B
	CRD8
	ECC-T03.01, OD-ECC-02
	Documented manual pinned-SHA review runbook (or verified Actions fix) tested dry-run with zero auto-merges into consumer repos.
	Fail if upstream changes propagate to Guild repos without human/CTO1 review.
	ECC-F02
	ECC-T04.01
	WV04 LN01
	Execute Baseline Governance Release (v1.0.0) or No-Loss Archive Gate (§9)
	S (<2h)
	C
	CRD8 + CTO1 + Owner
	ECC-T03.02 (or OD-ECC-01=Archive)
	Either v1.0.0 governance baseline accepted by CFO11/CTO1/Owner, or all 4 checks of REPOSITORY_RATIONALIZATION_MATRIX.md §9 passed before GitHub archive.
	Fail if repo is archived without bundle/history backup or without Owner Class C approval.
	REPOSITORY_RATIONALIZATION_MATRIX.md §9
	3.4 Open Owner Class C Decision Gates (Owner Decides Exclusively)
Gate ID
	Decision Question
	Options
	PLN5 Recommendation (Advisory Only)
	OD-ECC-01
	Repository Disposition & IDEA Binding: Keep EngineeringGuild/ECC as an org fork or archive/remove it?
	Option A: Retain as read-only pinned-SHA reference mirror bound as infrastructure support (ops-247 / Library-AI / agent-os, no standalone product IDEA). Option B: Archive/remove org fork after ECC.bundle backup and reference upstream affaan-m/ECC directly by commit SHA/plugin.
	Option A if the Guild wants immutable provenance and offline mirror continuity for Library-AI/agent-os/ops-247; Option B if the Owner prefers minimizing org repo count (36.8 MB freed from active register). Decide after WV01 LN01 census.
	OD-ECC-02
	Upstream Sync Policy: How should EngineeringGuild/ECC track affaan-m/ECC?
	Option A: Disable sync-upstream.yml and update only via deliberate, reviewed, pinned-SHA pulls when a consumer needs a new upstream release. Option B: Repair and re-enable weekly Monday 04:00 UTC sync-upstream.yml auto-merge.
	Option A — eliminates silent supply-chain drift and avoids GitHub Actions billing failures.
	OD-ECC-03
	Claude Code Plugin & Hook Activation: Should ecc@ecc plugin or any ECC hooks be enabled on Guild workstations?
	Option A: Keep all third-party hooks/scripts disabled; allow read-only pattern consultation and isolated AgentShield scans only. Option B: Enable curated plugin/hooks on non-reactor hosts after WV01 LN01 line-by-line review.
	Option A until WV01 LN01 audit completes; never enable unverified third-party hooks on parque-uranio (PRJ02) calculation/licensing workspaces.
	OD-ECC-04
	Downstream Ingestion Boundary: Permit selective, attributed ingestion of ECC schemas/skills into Library-AI (IDEA-012) and skills (IDEA-013)?
	Option A: Selective, attributed, pinned-SHA ingestion only (zero blind bulk copy). Option B: Reference-only (zero copying into Guild repos).
	Option A (strictly after SPDX verification in WV01 LN01).
	4. Architecture to the Guild Standard
4.1 Standards Compliance & Paid-Clause Disclosure Matrix
Per PLN5-WV32-STANDARDS-REGISTER_v1.0.0.md and CTO1-WV32-STANDARDS-REGISTER-REVIEW_v1.0.0.md, no paid international standard clauses are quoted or paraphrased below. Paid standards not on the Guild shelf are explicitly flagged PAID / NOT VERIFIED.


Standard
	Free / Paid & Shelf Status
	Applicability to ECC (PRJ48)
	Current Compliance & Guild Alignment Rule
	ISO 10007:2017 (Configuration Management)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED)
	Applicable (High): Configuration identification, baseline control, and change control of third-party upstream references.
	Currently NON-COMPLIANT (unpinned HEAD, stalled sync, 4-way register drift). Align via pinned commit SHAs in external LOCK.yaml and formal OD-ECC-01..04 change gates.
	ISO 19650 (Information Management / CDE)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED)
	Applicable (Medium): CDE state separation (00_PUBLICADO published mirror vs. 01_PEDIDOS orders vs. 02_ENTREGAS WIP deliveries).
	Currently NON-COMPLIANT (ECC absent from 00_PUBLICADO/projetos/copia/ and leitura/). Align via WV01 LN01 read-only bundle export.
	ISO/IEC 81346 Series (Reference Designation Systems)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED; IEC 81346-2 Ed. 3.0 revision pending)
	LOW / NOT DIRECTLY APPLICABLE to a third-party JavaScript/Markdown agent-harness fork (applies primarily to physical/plant systems such as PRJ02 MNR1).
	Record as NOT_APPLICABLE for internal ECC code; Guild portfolio identification uses PRJ48 / REPO-048 / PRJ48-WS01.
	ISO/IEC/IEEE 42010 (Architecture Description)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED)
	Applicable (Medium): Explicit stakeholder viewpoints (Context, Container, Deployment, Governance) in Section 4.3.
	Partially addressed by this Opening Tab; full view verification pending WV01 LN01.
	ISO/IEC/IEEE 15289:2019 (Lifecycle Information Items)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED)
	Applicable (Low-Medium): Documentation taxonomy for externalized Guild wrapper/runbooks.
	Align externalized ECC runbooks and consumption maps to GUILD-DOC-STANDARD headers.
	ISO 21511 (Work Breakdown Structures) & ISO 31000 (Risk Management)
	PAID — Not on Guild shelf (Clauses NOT VERIFIED)
	Applicable (High): WS -> WV -> LN -> Task decomposition and supply-chain risk register.
	Applied at intent level in Sections 2 and 3; paid clause verification NOT VERIFIED.
	ASME (BPVC / NQA-1) & IAEA SSR-3
	ASME: PAID (NOT VERIFIED); IAEA SSR-3: FREE (on Guild shelf)
	NOT APPLICABLE to ECC itself (non-nuclear software harness fork). Hard Isolation Boundary: ECC has zero nuclear QA pedigree and must never execute as a safety-related tool in PRJ02 (parque-uranio).
	Enforced via Section 5.1 reactor isolation firewall.
	SemVer 2.0.0 (semver.org)
	FREE / OPEN
	Applicable (High): Versioning of Guild governance deliverables (v1.0.0) and externalized LOCK.yaml consumption manifests.
	ECC upstream tag discipline is NOT VERIFIED; Guild wrapper artifacts enforce 3-part SemVer MAJOR.MINOR.PATCH.
	C4 Model (c4model.com) & MIT / SPDX
	FREE / OPEN
	Applicable (High): Level 1–2 architecture views and open-source license provenance.
	C4 L1–L2 defined in Section 4.3; SPDX per-file audit queued in WV01 LN01.
	Guild Standards (GSP-0000, GSP-0019, GUILD_REPO_MAP §3.5)
	INTERNAL (VERIFIED)
	Mandatory: LOCK.yaml versioned pins, Level-0 Backoffice, and no-mutation rule on third-party fork branches.
	Enforced across Sections 0.3, 3, 4.3, and 5.
	4.2 PLM / PDM & Configuration Control Boundary
* Single-Owner / No-Fork-Pollution Rule: Upstream affaan-m/ECC is the authoritative source of ECC code. EngineeringGuild/ECC acts strictly as an immutable-by-default provenance mirror (PDM vault copy).
* Configuration Pinning (GSP-0000): Every Guild repository that references an ECC pattern, rule, or AgentShield check MUST pin an exact 40-character commit SHA in its own LOCK.yaml (or consumption manifest) rather than tracking a floating main branch.
4.3 Target Architecture (C4 Level 1–2 & Full-Stack Layer Matrix)
* C4 Level 1 — System Context:


   * External Upstream (affaan-m/ECC, MIT): Publishes agent harness skills, rules, hooks, MCP configs, and AgentShield.
   * Guild Provenance Mirror (EngineeringGuild/ECC, PRJ48): Read-only GitHub fork + Drive ECC.bundle snapshot (no Guild edits on main).
   * Guild Governance & Backoffice Layer (Engineering-Guild + ops-247 + backoffice.engguild.com/projeto/ecc/): Hosts the GSP-0000 pinned-SHA lock, security/SPDX audit records, and GSP-0019 Level-0 Backoffice telemetry card.
   * Downstream Guild Consumers (Read-Only / Selective Attribution): agent-os (IDEA-008), memory-AI (IDEA-009), ops-247 (IDEA-011), Library-AI (IDEA-012), BOSS (IDEA-002), and skills (IDEA-013).
   * Isolated Flagship (parque-uranio, PRJ02 / MNR1): Strictly firewalled from untrusted third-party hooks/scripts; receives zero direct runtime input from ECC.


* C4 Level 2 — Containers (Target State if OD-ECC-01 = Retain):


   1. Mirror Repository Container (EngineeringGuild/ECC): Upstream-only Git repository (main), updated only via reviewed pinned-SHA pulls (OD-ECC-02).
   2. Drive Backup Container (00_PUBLICADO/projetos/copia/ECC.bundle): Offline Git bundle generated by CRD8 for reproducible audits.
   3. Governance Wrapper Container (inside Engineering-Guild / ops-247): Holds ecc-lock.yaml, ECC-CONSUMPTION-MAP_v1.0.0.md, Gitleaks/SPDX audit logs, and static Level-0 backoffice JSON.
   4. Isolated Audit Sandbox Container (PC-GUILD / DELL-I5 ephemeral workspace): Runs static scanners and optional AgentShield checks against non-reactor targets without host hook injection.


* Full-Stack Layer Matrix (CTO1-STD-PROJECT_UPGRADE_PACK.md v1.1.0):


Layer
	Status
	Target Specification / Reason
	Frontend
	NOT_APPLICABLE (as standalone app)
	ECC is a CLI/agent-harness toolkit fork, not a standalone web app. Its web surface is fulfilled exclusively by the Guild Level-0 Backoffice card (backoffice.engguild.com/projeto/ecc/).
	Backend
	NOT_APPLICABLE
	No hosted backend API or service is operated by the Guild for ECC (local CLI/plugin/MCP templates only; never deploy untrusted MCP servers to Guild production).
	Database
	NOT_APPLICABLE
	Zero Supabase or persistent database slot allocated (PLN5-E1-INTEGRATION-MATRIX.yaml L1211–1217).
	Integration
	ACTIVE (Reference / Pin Only)
	Strictly one-way, read-only, pinned-SHA consumption via GSP-0000 LOCK.yaml + MIT/SPDX attribution. Zero bidirectional runtime coupling.
	Delivery
	DECOUPLED / READ-ONLY
	No deploys from ECC main; disable or gate sync-upstream.yml per OD-ECC-02; all Guild governance PRs target staging in Engineering-Guild / ops-247.
	Level-0 Backoffice (GSP-0019)
	REQUIRED (Externalized)
	Static JSON feed (backoffice.engguild.com/projeto/ecc/) displaying pinned SHA, last audit date, hook quarantine status, consumer count, and open Class C gates (OD-ECC-01..04).
	5. Interfaces & Synchronization (Reactor First)
5.1 Reactor-First Assessment (PRJ02 parque-uranio — MNR1 Critical Path)
* Direct Dependency: NONE. parque-uranio (PRJ02), parque-uranio-plataforma (PRJ03), atomic-park, uranium-park, reactor-encyclopedia, and gam-program have zero code, data, neutronics, CAD, or safety-dossier dependency on ECC.
* Indirect Support (Strictly Gated): ECC can indirectly support general engineering hygiene (TypeScript/Python review rules, TDD patterns, and AgentShield Claude-config security checks per ops-247 L694–695), but only after WV01 LN01 static security verification and OD-ECC-03.
* Reactor Isolation Firewall: Under no circumstances may unverified ECC hooks, scripts, or MCP servers be activated in a parque-uranio (PRJ02) working tree or licensing-study environment, and PRJ48-WS01 must never consume agent or CI capacity needed by the MNR1 critical path (T7.2-35, T7.4-90, T7.5-11, T7.7-01).
5.2 Interface, Contract & Lock Matrix
Direction
	Counterparty Repo
	Interface / Data Flow
	Contract & Version
	Lock Mechanism
	Data Owner
	Upstream -> ECC
	affaan-m/ECC (External)
	Upstream MIT agent-harness code, skills, rules, AgentShield
	MIT License + Git commit SHA (v0.0.0-unpinned -> GSP-0000)
	Pinned 40-char SHA in Guild ecc-lock.yaml (no blind auto-merge)
	Upstream (affaan-m)
	ECC -> Engineering-Guild (PRJ01)
	Hub / PMO Registers
	Portfolio state, PRJ48 metadata, Level-0 backoffice feed
	GSP-0019 (1.0.0) + PROJECTS-REGISTER (v0.1.0 / v1.1.0)
	staging PR + CTO1 approval + OD-PM-01 / OD-ECC-01
	Engineering-Guild (PLN5/CTO1)
	ECC -> ops-247 (IDEA-011)
	24/7 Ops & Security Hygiene
	08_EXTERNAL_TOOLKITS.md registry + optional isolated AgentShield audit
	ECC-OPS-REF/1.0.0 (proposed)
	LOCK.yaml pinned SHA + OD-ECC-03 hook gate
	ops-247
	ECC -> agent-os (IDEA-008)
	Agent OS Runtime
	Architectural reference only (orch-* family, agent registry, instincts)
	ECC-ARCH-REF/1.0.0 (read-only design reference)
	Cited commit SHA in agent-os ADR
	agent-os
	ECC -> memory-AI (IDEA-009)
	Memory OS
	Reference patterns for memory persistence & continuous-learning hooks
	ECC-MEM-REF/1.0.0 (read-only design reference)
	Cited commit SHA in memory-AI ADR; zero blind hook copy
	memory-AI
	ECC -> Library-AI (IDEA-012)
	App Library / Corpus
	Selective indexing of SKILL.md+meta format & skill catalog
	ECC-CORPUS-REF/1.0.0 (gated on OD-ECC-04 + SPDX)
	Pinned SHA + SPDX attribution manifest
	Library-AI
	ECC -> BOSS (IDEA-002) & skills (IDEA-013)
	EPMO Hub & Skills OS
	Reference planner/orchestration patterns & TS/Python engineering rules
	ECC-SKILL-REF/1.0.0 (gated on OD-ECC-04)
	Pinned SHA + MIT header preservation
	BOSS / skills
	ECC <-> parque-uranio (PRJ02)
	MNR1 Reactor (Flagship)
	ISOLATED / ZERO DIRECT INTERFACE
	Hard firewall (NO-UNTRUSTED-HOOKS)
	Enforced by OD-ECC-03 & PRJ02 critical-path precedence
	parque-uranio (CTO1/Owner)
	5.3 Synchronization Order (Reactor First)
1. Step 0 — Reactor Protection Check (Always First): Confirm PRJ02 (parque-uranio) critical-path lanes are unblocked and that opening PRJ48-WS01 respects the 5-open-project-lane cap (pln5_gate.py).
2. Step 1 — Mirror & Security Baseline (WV01 LN01): CRD8 produces 00_PUBLICADO/projetos/copia/ECC.bundle, HEAD SHA census, Gitleaks/hook/MCP scan, and SPDX report.
3. Step 2 — Class C Disposition Lock (WV01 LN02): CFO11 reviews -> CTO1 approves -> Owner decides OD-ECC-01..OD-ECC-04.
4. Step 3 — Hub Register Sync (WV01 LN03): Reconcile Engineering-Guild registers (PROJECTS-REGISTER, GUILD_REPO_MAP.md, REPOSITORY_RATIONALIZATION_MATRIX.md, PLN5-E1-INTEGRATION-MATRIX.yaml) via staging PR.
5. Step 4 — Governance Wrapper & Backoffice Sync (WV02): Only if OD-ECC-01 = Retain, publish ecc-lock.yaml pinned SHA and backoffice.engguild.com/projeto/ecc/ feed in Guild hub/ops and verify AgentShield in isolation.
6. Step 5 — Downstream Consumer Sync (WV03): Update ops-247, agent-os, memory-AI, Library-AI, BOSS, and skills references strictly against the locked SHA (never floating main).
6. Master Register Rows
6.1 Human-Readable Register Row
PRJ
	State
	Priority
	WS
	Wave/Lane
	Version
	Last Push
	Size (KB)
	Links
	Owner
	Next Action
	PRJ48 (v0.1.0 seed REPO-048 & v1.1.0 draft PRJ48; zero drift)
	active (OPAQUE / STALLED FORK; disposition pending OD-ECC-01)
	3 (P3_PORTFOLIO)
	PRJ48-WS01
	WV01 LN01 (mirror/security audit) -> WV01 LN02 (OD-ECC-01..04)
	GitHub @ 2026-06-11 (HEAD SHA NOT VERIFIED)
	2026-06-11 (org card: Jun 10)
	36797
	https://github.com/EngineeringGuild/ECC · 02_ENTREGAS/PLN5-PROJ-ECC-WS01_v1.0.0.md · local: none
	unassigned - PLN5 to confirm (CRD8 executor; CLI01/COL01 Owner)
	CRD8 runs WV01 LN01 read-only bundle + Gitleaks/hook/SPDX audit; CFO11 reviews; CTO1 approves; Owner decides OD-ECC-01..04
	6.2 PROJECTS-REGISTER_v0.1.0.csv Row (15-Column Schema)
REPO-048,ECC,Agent harness performance optimization (fork - MIT; stalled upstream sync; disposition pending OD-ECC-01),active,3,PRJ48-WS01,WV01 LN01 (mirror/security audit) -> WV01 LN02 (OD-ECC-01..04),GitHub @ 2026-06-11 (HEAD NOT VERIFIED),2026-06-11,36797,https://github.com/EngineeringGuild/ECC,unassigned - PLN5 to confirm,CRD8 WV01 LN01 read-only bundle + Gitleaks/hook/SPDX audit; CFO11 review; CTO1 approve; Owner OD-ECC-01..04,v0.1.0,PRJ48
6.3 PLN5-NUMBERING-PM-ARCH_v1.1.0.md Reconciled Row (17-Column Schema)
PRJ48,PRJ48,REPO-048,ECC,P3_PORTFOLIO,active,FALSE,CLI01,COL01,PRJ48-WS01,WV01 LN01 (mirror/security audit) -> WV01 LN02 (OD-ECC-01..04),GitHub @ 2026-06-11 (HEAD NOT VERIFIED),2026-06-11,36797,unassigned - PLN5 to confirm,CRD8 WV01 LN01 read-only bundle + Gitleaks/hook/SPDX audit; CFO11 review; CTO1 approve; Owner OD-ECC-01..04,1.1.0

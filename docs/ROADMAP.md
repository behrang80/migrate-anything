# Roadmap to 1.0

Migrate Anything is in development. This document says what version 1.0 is, what is built on the
way, in which order, and what is deliberately left out. It is a plan, not a promise of dates.

## What the project is for

**The migration you can prove.** Move data between two systems and get evidence that nothing was
lost, under an approval no AI agent can grant, entirely on your own machine.

Moving data is a commodity. Proof that it arrived is not. Every item below either strengthens
that sentence or waits until after 1.0.

## What 1.0 means

1.0 is a stability promise, not a feature count:

* the migration certificate format and the command line stay compatible from 1.0 on;
* ten real migrations have been completed by people outside the project, and none lost a record;
* someone other than the authors has reviewed the security design.

Until then versions are numbered 0.x and may change between releases.

## The one number

**Real migrations completed by people other than the maintainers.** Stars, downloads and
connectors are side effects. A release is done when its "done when" line below is true, and that
line is always evidence from outside the project.

## Releases

### 0.9 — Public and usable without building

Goal: a stranger finishes the demo in ten minutes.

| Work | Notes |
|---|---|
| ✅ Version renumbered from `1.0.0-rc.1` to `0.9.0` | Done 2026-11-29: workspace version, lock file, documents, the draft release notes |
| Green CI on every platform | Tests on Windows, macOS and Linux; PostgreSQL run; release builds; benchmark smoke |
| Release workflow | Builds binaries for Windows x86-64, macOS arm64 and Linux x86-64 when a version tag is pushed; attaches checksums |
| Third-party notices | Generated from the dependency tree and shipped with every binary |
| One-line install in the README | Directly under the animated run; "build from source" moves below it |
| `migrate-anything demo` from a bare binary | Must need nothing else on the machine |
| Guide: adding a connector | The natural first contribution; a handful of issues labelled "good first issue" |
| Readiness document brought up to date | Reflects CI results and the secret scan |

Done when: a person who has never seen the project downloads a binary and reaches the demo
report without help.

### 0.10 — Proof

Goal: every run ends in a document someone can sign off on.

| Work | Notes |
|---|---|
| Migration certificate | One signed file per job: plan hash, systems, connector versions, counts per object, content checksums, rejected and set-aside records, who approved and when |
| `migrate-anything verify <certificate>` | Checks signature and internal consistency offline, without the source or destination |
| Published format | `docs/migration-format/` describes the certificate so that others can write a verifier |
| Printable view | The certificate as a page in Studio, for people who do not read JSON |
| Tamper tests | A certificate altered by one byte fails verification |

Done when: three people who sign off on migrations in their work (for example an auditor, an IT
lead, a consultant) have verified a certificate themselves and said whether they would accept it.
If they would not, the format changes before anything else is built.

### 0.11 — Certainty

Goal: cutover problems are found weeks early instead of on the day.

| Work | Notes |
|---|---|
| Rehearsal | The whole migration against a scratch destination, with no write to the real one |
| Readiness report | Records that would be rejected, unmapped values, broken links, expected duration |
| Rehearsal comparison | What changed between two rehearsals |
| Rehearsal starts by itself | As soon as a mapping exists; the report is waiting when the person reaches the plan step |

Done when: a rehearsal has predicted exactly the records the real run rejected, in the finance
demonstration and for at least one outside user.

### 0.12 — Reach

Goal: the systems people actually leave.

Candidates, in the order we would take them without other information: MySQL, SQL Server, Excel
files, creating destination tables, OAuth 2.0 sign-in, attachments, OpenAPI 2.0.

The order is decided by what the first users were blocked by, not by this list. Each addition
passes the same contract tests and demonstrations as PostgreSQL.

Done when: no user of 0.11 is still waiting for a connector they asked for.

### 1.0 — The promise

| Work | Notes |
|---|---|
| Compatibility policy | What stays stable, how changes are announced |
| Upgrade path | A workspace from any 0.x opens in 1.0 |
| Outside security review | Findings fixed or documented |
| Complete documentation | Every command and every Studio step |

Done when: the conditions under "What 1.0 means" hold.

## Rules for the work

1. **Never lose a record.** Reliability work comes before every feature. A defect that can lose
   or alter data without notice stops the release.
2. **One release at a time.** Each is finished, tested and used before the next starts.
3. **Evidence from outside ends a release.** Not code, not the maintainers' own tests.
4. **Honest documents.** What is tested, what is not, and the known limitations stay in the
   README.

## After 1.0, pulled by users

* An exit kit for software vendors who must let customers take their data with them.
* Playbooks: one migration saved and repeated for many customers.
* Personal data rescue: importers for export archives of consumer services.
* A shorter path in Studio when the rehearsal is clean.
* Shared workspaces: PostgreSQL state and remote, authenticated MCP.
* Optional AI mapping providers that see metadata only.
* GraphQL.

## Deliberately not planned

* Ongoing synchronisation between systems. Other tools do that well.
* AI mapping as the reason to choose the product. It is a convenience, not the point.

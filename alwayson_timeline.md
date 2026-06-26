# AlwaysON — Project Roadmap

**Last reviewed:** 25 Jun 2026
**Project Lead:** Edwin
**Status:** In progress

---

## Team

| Name | Role |
|------|------|
| Edwin | Project Lead / Lead Data Engineer |
| Shalom | Data Engineering / Infrastructure |
| Awal | Data Engineering |
| Kenechukwu | DevOps |
| Godswill | DevOps |
| Dev (full-stack) | Website development |

---

## Phase 1 — Website completion

**Status:** In progress

| # | Task | Owner | Priority | Due date | Done |
|---|------|-------|----------|----------|------|
| 1 | Waitlist page: location capture on registration | Dev (full-stack) | High | 30 Jun 2026 | [ ] |
| 2 | "Coming soon to [city]" page for non-Abuja users | Dev (full-stack) | High | 30 Jun 2026 | [ ] |
| 3 | Savings calculator — long-run projection math | Dev (full-stack) | High | 2 Jul 2026 | [ ] |
| 4 | 20% initial payment display on savings screen | Dev (full-stack) | High | 2 Jul 2026 | [ ] |
| 5 | Internal website review & sign-off | Edwin | Medium | 5 Jul 2026 | [ ] |

---

## Phase 2 — Infrastructure setup

**Status:** Not started

| # | Task | Owner | Priority | Due date | Done |
|---|------|-------|----------|----------|------|
| 1 | Create and configure AWS account | Kenechukwu | High | 5 Jul 2026 | [ ] |
| 2 | Define scalable IT architecture (current + growth plan) | Shalom | High | 8 Jul 2026 | [ ] |
| 3 | Select core AWS services (compute, storage, networking) | Shalom | High | 8 Jul 2026 | [ ] |
| 4 | Set up dev, staging, and production environments | Kenechukwu / Godswill | High | 12 Jul 2026 | [ ] |
| 5 | CI/CD pipeline configuration | Godswill | Medium | 14 Jul 2026 | [ ] |
| 6 | IAM roles, access policies, and security baseline | Kenechukwu | High | 14 Jul 2026 | [ ] |

---

## Phase 3 — Data engineering

**Status:** Not started

| # | Task | Owner | Priority | Due date | Done |
|---|------|-------|----------|----------|------|
| 1 | Define data model and schema for AlwaysON | Edwin / Awal | High | 16 Jul 2026 | [ ] |
| 2 | Set up data pipelines (ingestion + transformation) | Awal / Shalom | High | 20 Jul 2026 | [ ] |
| 3 | Database provisioning on AWS (RDS / DynamoDB TBD) | Shalom | Medium | 20 Jul 2026 | [ ] |
| 4 | Data governance and backup strategy | Edwin | Medium | 23 Jul 2026 | [ ] |

---

## Phase 4 — Prototype & testing

**Status:** Not started

| # | Task | Owner | Priority | Due date | Done |
|---|------|-------|----------|----------|------|
| 1 | Deploy prototype to staging environment | Kenechukwu / Godswill | High | 25 Jul 2026 | [ ] |
| 2 | End-to-end functional testing (all user flows) | Edwin | High | 28 Jul 2026 | [ ] |
| 3 | Load and scalability testing on AWS | Kenechukwu | High | 30 Jul 2026 | [ ] |
| 4 | Bug fixes and iteration | Dev (full-stack) / team | Medium | 4 Aug 2026 | [ ] |
| 5 | Final review and go-live approval | Edwin | High | 8 Aug 2026 | [ ] |

---

## Notes

- Non-Abuja users should see a city-specific "coming soon" page after location capture
- Savings calculator must show long-run projections and the 20% initial payment on the same screen
- Shalom to lead infrastructure architecture decisions with scalability as the primary constraint
- AWS account setup is a blocker for phases 3 and 4

---

*To update this file: edit the `Done` column — change `[ ]` to `[x]` when a task is complete. Add rows directly to any phase table as new tasks arise.*

# ADR-0004: Docs-as-code in repos, business docs in Confluence

- **Status:** Accepted
- **Date:** 2026-12-02
- **Decider(s):** Syed
- **Related:** —

## Context

There was no documentation. AAEM needs a place to record decisions and architecture that contractors
and employees can rely on, at zero or near-zero cost.

## Options considered

1. **Everything in Confluence** — familiar to corporate clients, but technical docs drift from the code.
2. **Everything in the repos** — versioned with code, but awkward for proposals, client notes and non-developers.
3. **Split** — technical docs in repos (Markdown + Mermaid + ADRs); business docs in Confluence Free + Jira Free.

## Decision

We will **split documentation**:
- **Repos:** `README.md`, `/docs` (architecture with Mermaid diagrams, ADRs, runbooks). Company-wide decisions live in `engineering-handbook`.
- **Confluence Free + Jira Free:** proposals, client notes, policies, onboarding checklists, tasks.

Confluence Free limits (as of 2026-12-02): 10 users, 2 GB storage, unlimited spaces/pages, **no space or page permissions** —
so nothing client-confidential is shared with outside users from it.

## Consequences

- **Positive:** technical docs reviewed in PRs and move with the code; free for up to 10 people.
- **Negative:** two places to look — mitigated by Confluence pages linking to repo docs.
- **Follow-ups:** create Confluence spaces and Jira projects; add "ADR needed?" to the PR template.

## Revisit when

The team exceeds 10 people or needs per-client permissions → Confluence Standard.

# 1. Record architecture decisions

**Status:** Accepted

**Date:** 2026-11-26

## Context

mainstreet-digital is being built in the open over 30 days. Many early choices (language, framework,
storage, LLM provider integration, deployment model) will be costly to reverse. Contributors and
future maintainers need to know not just what was decided, but why, and what alternatives were
considered. Without a record, that reasoning lives only in chat logs and memory, and gets lost.

## Decision

We will record significant architecture decisions as Architecture Decision Records (ADRs), following
the format described by Michael Nygard.

- ADRs live in `docs/adr/`, one Markdown file per decision, named `NNNN-short-title.md` and
  numbered in order.
- Each ADR has: Title, Status (Proposed / Accepted / Superseded by NNNN), Date, Context, Decision,
  and Consequences.
- An accepted ADR is not edited to change its decision. A new ADR supersedes it, and the old one's
  status is updated to point to the new one.

## Consequences

- The reasoning behind the architecture is kept in the repository, versioned alongside the code.
- New contributors can read the ADRs to understand why the system is shaped the way it is.
- Each significant decision takes a little extra time to write up.
- We need judgment about what counts as "significant"; the rule of thumb is anything costly to
  reverse or that affects a public interface.

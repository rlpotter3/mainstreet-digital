# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

**mainstreet-digital** is an open-source application that will be built using Claude, licensed under
Apache 2.0 (see `LICENSE`). It is not the platform: the platform is built in the separate
[agentforge](https://github.com/rlpotter3/agentforge) repository, so platform code belongs there.

The project is at an early stage: no tech stack or build tooling has been chosen yet. When those
decisions are made, record them as ADRs (see below) and add the build/test commands to this file.

## About the developer

The maintainer is an experienced software architect who is relearning hands-on coding after about
25 years away. Architecture concepts (layering, coupling, trade-offs) are familiar; modern languages,
frameworks, tooling and idioms may not be.

- **Explain non-obvious code.** When you write or change code that uses a modern idiom, a framework
  convention, async/concurrency, type-system tricks, or tooling configuration, explain briefly what
  it does and why — in your response, and in a code comment where it would help a future reader.
- Don't explain the obvious. Plain loops, conditionals and assignments need no commentary.
- When there are several reasonable approaches, say which you picked and why, in one or two lines.

## How to work

- **Make small changes.** Keep each change focused on one thing, so it is easy to review and easy to
  revert. If a task needs a large change, propose splitting it into steps first.
- **Add tests with every feature.** New behavior ships with tests that cover it; bug fixes come with
  a test that would have caught the bug. Run the tests and report the result honestly, including
  failures.
- **Never commit secrets.** No API keys, tokens, passwords, or `.env` files in git. Read secrets from
  environment variables or a local untracked file, and provide a `.env.example` with placeholder
  values instead. If you spot a secret about to be committed, stop and flag it.

## Architecture Decision Records

Record significant decisions as ADRs in `docs/adr/`.

- One file per decision, numbered in order: `docs/adr/NNNN-short-title.md`
  (e.g. `0001-use-python-for-the-agent-runtime.md`).
- Each ADR has these sections: **Title**, **Status** (Proposed / Accepted / Superseded by NNNN),
  **Date**, **Context**, **Decision**, **Consequences**.
- Write an ADR for choices that are costly to reverse: language, framework, storage, LLM provider
  integration, deployment model, major dependencies, and public interfaces.
- Don't edit an accepted ADR to change its decision; write a new ADR that supersedes it.

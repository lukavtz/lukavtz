<p align="center">
  <img src="./assets/bannerGithub.png" width="1200" alt="Lukavtz — build, automate, play, scale.">
</p>

## What I do

Most agent tooling optimizes for generation. I work on the other half — the part that decides whether the output is right.

- **Scaffolds** that reject a bad spec before any code gets written
- **Gates** that fail loudly and stop the commit
- **Proofs** that run end to end instead of asking for trust

## Selected work

**[redfirst](https://github.com/lukavtz/redfirst)** — Go CLI that reverts a change's source to the base branch and reruns its tests. If they still pass, CI fails. `Go`

**[aurifex](https://github.com/lukavtz/aurifex)** — Telegram bot tooling for coding agents. Standalone grammY and aiogram projects, Bot API 10.4, webhook security, and a verification gate. `TypeScript` `Python`

**[byte-guardian](https://github.com/lukavtz/byte-guardian)** — Telegram bot for a life-safety course: 59 cards, tests, search, and LLM answers grounded in official sources. `Python`

**[assay](https://github.com/lukavtz/assay)** — CRAP, structural duplication, and mutation testing behind one commit guard. `TypeScript`

**[steerloop](https://github.com/lukavtz/steerloop)** — One commit gate and fifteen skill files that keep a coding agent on one slice. `JavaScript`

## Proof

- [byte-guardian](https://github.com/lukavtz/byte-guardian) runs 692 tests in CI, deploys on merge, and is live as [@ByteTisbi_bot](https://t.me/ByteTisbi_bot).
- [aurifex](https://github.com/lukavtz/aurifex) ships 29 static checks; two reference bots pass their own suites and `aurifex verify`.
- [redfirst](https://github.com/lukavtz/redfirst) fails the build when a change's tests pass without the change.
- [steerloop](https://github.com/lukavtz/steerloop) rejects a commit whose message carries no verification report.

## Stack

`Go` · `TypeScript` · `Python` · `PostgreSQL` · `Docker` · `Linux`

## Elsewhere

Digital Plateau — building and shipping systems.

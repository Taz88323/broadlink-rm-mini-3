# Agent guide: broadlink-rm-mini-3

Python scripts and a Home Assistant package for setting up a Broadlink RM mini 3 without the vendor cloud, and driving a Roberts MP-23 from HA. Finished, public, MIT. Human guide: `README.md`.

> Drafted 29 Nov 2026 from the overnight survey. The commands were not run when this was written: correct anything that is wrong.

## Commands

```sh
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/flipper2broadlink.py --help
```

## What to know

- This repo is public: no addresses, hostnames or tokens from the home network in any commit.
- Agents never connect to Home Assistant. Hand the owner YAML and instructions (`knowledge/shared/agent-rules.md`).

## Handoff

Rewrite `STATUS.md` before stopping (shape: `kit/repo-kit/templates/STATUS.md`): decisions settled,
verified against not verified, waiting on the owner, next steps in order.

## Shared resources (source of truth: ~/Projects/knowledge)

- Conventions: `shared/dev-conventions.md`. Rules: `shared/agent-rules.md`. Delegation: `shared/tooling.md`.
- Hosts, IPs and ports: `~/Projects/knowledge/inventory/kb host <name>`. Do not hard-code them here.
- Secrets never go in the repo or in a prompt. See `SECRETS.md` at the top of the projects folder.

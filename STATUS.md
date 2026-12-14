# Status: broadlink-rm-mini-3

**As of 2026-12-15.** Finished: phone-free setup scripts, Flipper Zero code converter and a Home Assistant
package for the Roberts MP-23. State: finished.
Read this, then `AGENTS.md`.

## Pile (15 Dec 2026 overnight sort)

**Done.** The RM mini 3 was set up without the vendor app, and the power code works. Optional ideas: if not done
yet, add the Broadlink integration and `homeassistant/packages/roberts_mp23.yaml` to Home Assistant (the home
notes still say "Broadlink pending"); try the other 31 buttons from HA.

## Goal

Set up a Broadlink RM mini 3 without the Broadlink app or a cloud account, and control a Roberts MP-23 from
Home Assistant.

## Done and verified

| What | Proof |
|---|---|
| Provisioning, discovery, sending a code, Flipper `.ir` to Broadlink conversion | `scripts/`, commit 2fac228 (14 Nov 2026); the power code works on the real radio |
| HA package (all 32 buttons) and a remote-style dashboard card | `homeassistant/`, commit 2fac228 |

## Built but not verified

- The HA package and dashboard on the real HA (not recorded as installed).

## Waiting on the owner

1. The repo is public on GitHub (MIT). Whether it stays public is the owner's decision (open items, "Now" item 8).

## Uncommitted or unpushed

Clean (15 Dec 2026).

# Where docs live

Split by **what breaks if it is wrong**, not by “human vs robot.”

| If it is wrong… | Put it |
|---|---|
| A PR ships a lying HUD or formula | Git: nested `AGENTS.md`, tests, engine package |
| A visitor does not understand the game | This wiki (short) + a README blurb that links here |
| Delivery order / phase gates | [`.cursor/plans/`](https://github.com/movahedan/fivenines/tree/main/.cursor/plans) |
| How to run the machine | [README](https://github.com/movahedan/fivenines/blob/main/README.md), [CHEATSHEET](https://github.com/movahedan/fivenines/blob/main/docs/CHEATSHEET.md) |
| How agents must behave | [`.cursor/rules/`](https://github.com/movahedan/fivenines/tree/main/.cursor/rules), [AGENTS.md](https://github.com/movahedan/fivenines/blob/main/AGENTS.md) |

Do not paste cheatsheet tables, port maps, or economy numbers into the wiki.

`docs/planning/16_TODO_ROADMAP_PLANNING.md` is a different, older product (Zitadel / Next, etc.). Ignore it for Five Nines. Prefer `fivenines-engine-*.plan.md`, `fivenines-economy-delivery.plan.md`, `ops-console-hub-ui.plan.md`. Stale names in old plans (`simulation-engine`, `timezoneHours`) lose to live `AGENTS.md`.

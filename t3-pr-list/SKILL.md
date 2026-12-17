---
name: t3-pr-list
description: Emit a table of open PRS
---

Helps me figure out what's on my plate, by replying with a markdown table, showing what PRs are open. Each PR is one row, and the colums are Github PR Link, T3 Thread Link, Branch Name, Status, and Next Action. The top of the table should indicate what my next piece of work is.


## Columns

### Github PR Link:
Example: [#999 - Title](https://github.com/user/repo/pull/999)

### T3 Thread Link:
Example: [Thread title](https://app.t3.codes/threads/{uuid})

### Branch Name:
Example: fix-999

### Status:
  A colored dot, and 1 or 2 words.
  Green - ready for a human to review. CI passes and the branch descends from main.
  Yellow - Unsure. maybe the PR is a draft, for example
  Red - an agent needs to act before a human can review the PR. this may be to finish implementation

### Next Action:
what needs to be done, by either a human, or an agent?


## Example Table:

| Github PR Link | T3 Thread Link | Branch Name | Status | Next Action |
| --- | --- | --- | --- | --- |
| [#317 — TIFF writer race](https://github.com/OncoBLAZE/sphynxvision2/pull/317) | [Fix flaky test\_io\_failure\_stops\_kinetic\_capture race](https://app.t3.codes/threads/013deca9-9c28-484a-a5e6-ea9f40d18b97/mcp%3Alaunch%3A47804614ded7c02c7d8e6ecb8fe4d332b4d495d4ce324df3ddbad6a324f7dc13) | `fix/tiff-stack-writer-error-race` | 🟢 Ready | Review & Comment |
| [#314 — NIR duty cycle](https://github.com/OncoBLAZE/sphynxvision2/pull/314) | [Set NIR Flash Duty Cycle to 20%](https://app.t3.codes/threads/013deca9-9c28-484a-a5e6-ea9f40d18b97/cc298dc3-de4b-4cd3-afc8-b91c166ab4e7) | `t3/set-nir-flash-duty-cycle` | 🔴 Behind main | Merge main into topic |
| [#310 — Radiometry](https://github.com/OncoBLAZE/sphynxvision2/pull/310) | [Radiometry](https://app.t3.codes/threads/013deca9-9c28-484a-a5e6-ea9f40d18b97/f5e62750-3217-493c-88cc-93d667f9b23e) | `t3/si-units-function-placement` | 🔴 Behind main | Reply to Dieter |
| [#312 — Timed capture](https://github.com/OncoBLAZE/sphynxvision2/pull/312) | [Trio and Image Pair Capture Settings](https://app.t3.codes/threads/013deca9-9c28-484a-a5e6-ea9f40d18b97/617182bf-64a3-47f5-97f2-581787cc14a4) | `timed-pair-capture` | 🔴 Failing | Investigate hardware test failures |
| [#313 — Telemetry](https://github.com/OncoBLAZE/sphynxvision2/pull/313) | [Telemetry, Logging](https://app.t3.codes/threads/013deca9-9c28-484a-a5e6-ea9f40d18b97/mcp%3Alaunch%3Aae157fd040643c37a344fefa18e26fef1402eb106c5952ced649346635d9654f) | `t3/telemetry` | 🔴 Conflicts | Resolve merge conflicts |
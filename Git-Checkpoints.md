# 🏷️ Git Checkpoints

> 📌 **TL;DR:** Every Spec Kit stage of the Heltec project is preserved as a Git tag, from `01-start` to `09-hardware-verified`. Check them out one by one and read what changed at each stage. That is how the talk never depends on an AI step completing live.

## 🗂️ The nine checkpoints

| Tag | Stage |
|---|---|
| [`01-start`](https://github.com/ronyronen/speckit-claude-presentation/tree/01-start) | Empty repository skeleton |
| [`02-prompt-only`](https://github.com/ronyronen/speckit-claude-presentation/tree/02-prompt-only) | Vague-prompt implementation, unedited |
| [`03-spec-created`](https://github.com/ronyronen/speckit-claude-presentation/tree/03-spec-created) | Constitution + `/speckit-specify`: spec with open clarification markers |
| [`04-spec-clarified`](https://github.com/ronyronen/speckit-claude-presentation/tree/04-spec-clarified) | `/speckit-clarify`: all ambiguities resolved |
| [`05-plan-created`](https://github.com/ronyronen/speckit-claude-presentation/tree/05-plan-created) | `/speckit-plan`: architecture, research, data model, contracts |
| [`06-tasks-created`](https://github.com/ronyronen/speckit-claude-presentation/tree/06-tasks-created) | `/speckit-tasks`: dependency-ordered task list |
| [`07-analysis-complete`](https://github.com/ronyronen/speckit-claude-presentation/tree/07-analysis-complete) | `/speckit-analyze`: finds the SC-004/FR-005 inconsistency |
| [`08-implemented`](https://github.com/ronyronen/speckit-claude-presentation/tree/08-implemented) | `/speckit-implement`: builds cleanly, 11/11 native tests pass |
| [`09-hardware-verified`](https://github.com/ronyronen/speckit-claude-presentation/tree/09-hardware-verified) | Verified on the physical board with the DHT22 (OK and WARNING photos) |

Tags `01` to `08` were all created on **2026-09-10**: specify through implement ran on one day. `09` followed on 2026-09-14.

> ⚠️ **Heads-up when replaying:** at tags `03` to `08` the spec still uses the **original** decisions: BME280 only, a 30 °C / 28 °C band, and sampling once per second. DHT22 support (issue #2, PR #3), the 2-second cadence and the 27 / 25 band were added later and are in place by `09-hardware-verified`. Read the dated `## Clarifications` sessions in `spec.md` to see each change.

## ▶️ Replay it

```bash
git clone https://github.com/ronyronen/speckit-claude-presentation.git
cd speckit-claude-presentation
git log --oneline --all --decorate    # every checkpoint with its message
git checkout 03-spec-created          # then 04-spec-clarified, ...
git checkout main                     # back to the latest
```

## 👀 What to look at in each stage

- **`02-prompt-only`** → `examples/prompt-only/`: what the vague prompt produced.
- **`03` vs `04`** → `specs/001-heltec-monitor/spec.md`: the `[NEEDS CLARIFICATION]` markers disappear and a `## Clarifications` section appears.
  ```bash
  git diff 03-spec-created 04-spec-clarified -- specs/001-heltec-monitor/spec.md
  ```
- **`05`** → `plan.md`, `research.md` (verified OLED pins and `Vext`), `data-model.md`, `contracts/`, `quickstart.md`.
- **`06`** → `tasks.md`.
- **`07`** → `analysis-report.md`: the contradiction found, not yet fixed.
- **`08`** → `firmware/`: run `pio test -e native` to see 11/11.
- **`09`** → photos in `docs/images/` and the DHT22 build environment.

<details>
<summary>🔎 See the exact fix that analyze triggered</summary>

From the textbook, chapter 15. This prints the diff where SC-004 changes from "within one sampling interval" to "within 3 sampling intervals":

```bash
git show $(git log 07-analysis-complete..08-implemented --oneline -- \
  specs/001-heltec-monitor/spec.md | tail -1 | cut -d' ' -f1) \
  -- specs/001-heltec-monitor/spec.md
```

</details>

## 📦 Releases

The talk materials are released separately, as `v1.x` versions. Each [release](https://github.com/ronyronen/speckit-claude-presentation/releases) attaches both decks and both transcripts.

| Release | Notes |
|---|---|
| `v1.0.0` | SDD theory talk (EN + HE) |
| `v1.0.1` | README refresh |
| `v1.1.0` | New look, dividers, diagrams and the Spec Kit cake |
| `v1.1.1` | Transcripts as a reader's edition (latest) |

<details>
<summary>🌿 Branches: main vs dev</summary>

`main` is the published edition: always working, safe to hand to someone. `dev` is the draft desk where work lands first. The rule from the talk: merge into `main` only after the tests pass. This is a one-person project; there is no automated test server and `main` is not locked. A real team would add those.

There is also a `pre-theory-deck` tag ("Link the slide deck from the top of the README"), which marks the repo before the theory-first deck was added.

</details>

---

➡️ **Next:** [[Try It Yourself]]

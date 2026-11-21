# ⚖️ Tool Comparison

> 📌 **TL;DR:** Spec Kit, Superpowers, BMAD and GSD are **not competitors**. They sit in two layers: **planning and governance** (Spec Kit, BMAD) and **execution discipline** (Superpowers, GSD). Start with one planning tool, and add a layer only when you feel its pain.

## 🏠 Four metaphors, two layers

| Tool | Metaphor | Layer |
|---|---|---|
| [Spec Kit](Spec-Kit-in-a-Nutshell) | The living document | Planning and governance |
| [Superpowers](Superpowers) | Discipline | Execution discipline |
| [BMAD](BMAD) | The team | Planning and governance |
| [GSD](GSD) | Fresh context | Execution discipline |

Building a house needs an architect and a site foreman. The architect decides what to build; the foreman keeps the work on track every day. Neither replaces the other.

- **Planning layer:** what are we building, why, and under which rules?
- **Execution layer:** how do we build it reliably, for hours, without the AI drifting or skipping tests?

Planning tools do not solve context rot; a planning agent can drift in a long session like any other. And none of the planning tools enforce TDD at the moment the code is written.

## 🚦 The decision rule

Start with a planning tool, for example Spec Kit. Then two independent tracks:

**🦸 Discipline track (Superpowers)**
- Does your team have a strong TDD habit that survives deadline pressure?
  - No → add Superpowers. Yes → skip it.

**🏃 Context track (GSD)**
- Are your AI sessions long, hours of work on their own?
  - Yes → add GSD.
  - No → does a human review the output after each phase?
    - Nobody does → add GSD. You review every phase → skip it.

> 💡 **Tip:** start with one planning tool; add a layer only when you feel its pain.

It is like choosing a vehicle. You do not buy a truck for a short commute, and you do not move house on a bicycle. The trip decides the vehicle.

## 🌡️ The rule applied to the Heltec project

| Question | Answer | Result |
|---|---|---|
| Strong TDD habit? | Yes: constitution Principle II requires tests first | Skip Superpowers |
| Long sessions? | No: each stage was short and focused | Go to next question |
| Human review per phase? | Yes: every document approved before the next stage | Skip GSD |

**Spec Kit alone, plus a human, was the right size for that job.**

<details>
<summary>🔍 Overlap and gaps</summary>

- Spec Kit's acceptance checklist is a light quality gate, and BMAD has a tester role. On smaller projects with careful human review, the planning layer's light gates may be enough on their own.
- Some practitioners argue that mature teams are converging on all four. The talk treats that as an opinion, and offers the decision rule instead.
- None of the four replaces a human reviewer, and hardware testing is still on you.

</details>

<details>
<summary>📦 Where to get each tool</summary>

| Tool | Install |
|---|---|
| [GitHub Spec Kit](https://github.com/github/spec-kit) | `uv tool install specify-cli` |
| [Superpowers](https://github.com/obra/superpowers) | `/plugin install superpowers@claude-plugins-official` inside Claude Code |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | `npx bmad-method install` (see its README) |
| [GSD (gsd-core)](https://github.com/open-gsd/gsd-core) | See its README |

Only Superpowers is a Claude Code plugin; the others install from their own repos.

</details>

<details>
<summary>🙅 Sometimes you need none of this</summary>

Skip the spec for throwaway experiments you will delete, for trivial unambiguous changes like renaming a variable, and when you do not yet know what is technically possible and need to explore first. That is research, not specification.

</details>

📚 The four-tool framing is adapted from Dwarampudi, V. (2026), [*Spec-Driven AI: BMAD, SpecKit, GSD & Superpowers*](https://vimal-dwarampudi.medium.com/spec-driven-ai-bmad-speckit-gsd-superpowers-2cae4512819a), cited in the talk as a reference.

---

➡️ **Next:** [[Heltec Case Study]]

# 🎂 Spec Kit in a Nutshell

> 📌 **TL;DR:** [GitHub Spec Kit](https://github.com/github/spec-kit) is GitHub's open-source toolkit for spec-driven development: a CLI (`specify`) plus a set of agent skills. It runs seven steps, `constitution → specify → clarify → plan → tasks → analyze → implement`, and every step writes a plain Markdown file into your repo. It does not write your code; your coding agent does.

![The Spec Kit workflow](images/diagram-speckit-workflow-en.svg)

## 🧁 One cake order, seven steps

The talk explains Spec Kit with a single birthday-cake order (slide 12), then maps each step to the real Heltec project (slide 13).

| Step | 🎂 Cake order | 🌡️ Heltec firmware |
|---|---|---|
| **constitution** | House rule: no nuts, ever | Decision logic must be testable without the board |
| **specify** | Chocolate, twelve people, "Happy 8th, Noa", Friday at five | Read the sensor, show the value, warn when too hot |
| **clarify** | Any allergies? One guest is gluten-free | Exact thresholds: warn above 27 °C, clear below 25 °C |
| **plan** | Two layers, a 20 cm tin, gluten-free flour | Keep decision logic apart from hardware code |
| **tasks** | Bake, make the cream, assemble, write the text | Numbered steps, tests written first |
| **analyze** | Twelve people, but a 20 cm tin feeds about eight | Error after one failed read, or after three? Caught on paper |
| **implement** | Bake, ticking off each task | Firmware built, 11 of 11 tests passing |

Every step wrote something down. That is the whole idea of Spec Kit.

> 💡 **Tip:** read your spec like a stranger; every question they would ask belongs in clarify.

## 📂 What each step produces

| Command (Claude Code) | Produces |
|---|---|
| `/speckit-constitution` | `.specify/memory/constitution.md` |
| `/speckit-specify` | `specs/NNN-feature/spec.md` with `[NEEDS CLARIFICATION]` markers |
| `/speckit-clarify` | A dated `## Clarifications` section in the same `spec.md` |
| `/speckit-plan` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` |
| `/speckit-tasks` | `tasks.md`: dependency-ordered, one checkbox per task |
| `/speckit-analyze` | A read-only consistency report |
| `/speckit-implement` | The code and tests, following `tasks.md` |

Codex runs the same skills with a dollar prefix: `$speckit-specify`, `$speckit-plan`, and so on. Note the **hyphen**: older tutorials show `/speckit.specify` with a dot. Trust what `specify init` installs in your project.

Two more commands exist for later: `checklist` (an optional quality gate after plan) and `converge` (assess existing code against its spec and append leftover work as tasks).

## 🧩 Spec Kit is not the AI

![Who does what: Spec Kit, the coding agent, the IDE and the repository](images/diagram-tool-relationship-en.svg)

- **Spec Kit** = the workflow, the specification files and the repository artifacts.
- **Claude Code / Codex** = the coding agent that reasons, edits files and runs commands.
- **IDE** = your workspace: editing, Git, terminal, build, debugging.

Because the artifacts are plain files, you can switch assistants mid-project and the spec stays. This repo has both the Claude Code and Codex integrations installed against the same `specs/` and `.specify/` folders.

<details>
<summary>⚙️ Install and initialize</summary>

Spec Kit needs [`uv`](https://docs.astral.sh/uv/getting-started/installation/) first. Then:

```bash
uv tool install specify-cli
specify check
```

Initialize into an existing repository (what this project did), then add a second agent:

```bash
specify init --here --force --integration claude
specify integration install codex
```

You do **not** need to run this to use this repo: `.specify/`, `.claude/skills/` and `.agents/skills/` are already committed. See [[Try It Yourself]].

</details>

<details>
<summary>⚠️ The most misunderstood stage: clarify</summary>

Clarify looks like it is just asking questions. What it actually does is force a human decision at the one point where making it is nearly free: before code exists to encode the wrong answer. In the Heltec project, the first clarify session asked five questions (sampling interval, exact-threshold behavior, failure debounce, error-display content, Serial frequency), each with a recommended default.

</details>

📚 Long form: [textbook chapters 4 to 15](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/textbook.md#4-what-is-github-spec-kit) · [Spec Kit docs](https://github.github.io/spec-kit/) · [Claude Code guide](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/claude-code.md) · [Codex guide](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/codex.md)

---

➡️ **Next:** [[Superpowers]]

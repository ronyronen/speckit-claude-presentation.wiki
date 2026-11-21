# 🦸 Superpowers

> 📌 **TL;DR:** [Superpowers](https://github.com/obra/superpowers) is a library of skills (written procedures) that a coding agent must follow. Its metaphor is **discipline**, and it sits in the **execution layer**. Its strictest rule is test-driven development: code written before its test gets deleted.

| | |
|---|---|
| 🏷️ Metaphor | Discipline |
| 🧱 Layer | Execution discipline |
| 👤 Created by | Jesse Vincent |
| 📦 Install | Claude Code plugin |

## ❓ What it is

Superpowers starts from a simple insight: the problem with AI coding is not intelligence, it is **discipline**. Think of a pilot's pre-flight checklist. Pilots are not short on skill; they read the checklist out loud on every flight because skipped steps are how accidents happen.

Superpowers packages those checklists as **skills**: procedures saved as files that the agent loads when it needs them.

## 🕐 When to use it

From the talk's decision rule (slide 17): ask **does your team have a strong TDD habit that survives deadline pressure?**

- **No** → add Superpowers and let the tool enforce it.
- **Yes** → skip it.

> 💡 **Tip:** ask for a failing test first, then only the code that makes it pass.

## ⚙️ How it works

Its README describes a seven-step workflow:

1. **Brainstorming** asks you questions before any design.
2. A **git worktree** gives the work its own isolated branch.
3. The **plan** splits the work into small tasks.
4. A **fresh subagent** takes each task.
5. **TDD**: first a failing test, then just enough code to pass it.
6. **Code review**, in two passes: does it match the spec? Is the code itself good?
7. **Finishing** with a merge or a pull request.

TDD (test-driven development) is the strictest part. Superpowers enforces it literally: code written before its test gets deleted.

<details>
<summary>📦 Installing it</summary>

Type this inside Claude Code (CLI or the VS Code panel):

```text
/plugin install superpowers@claude-plugins-official
```

Then restart Claude Code (or open a new session) so the plugin loads. Run `/plugin` on its own to browse, enable, disable or remove plugins. Plugin docs: [code.claude.com/docs/en/plugins](https://code.claude.com/docs/en/plugins).

</details>

## 🌡️ How it maps to the Heltec project

**It was not used, on purpose.** The decision rule's first question was already answered by the project itself: the constitution's **Principle II, "Test-First For Decision Logic (NON-NEGOTIABLE)"**, requires every threshold and state change to have a test written before or alongside the code. With that habit written into the rules, the discipline track said: skip Superpowers.

The result still looks like what Superpowers aims for: `tasks.md` puts the tests first, and the decision logic has 11 native unit tests that run with no board attached. See [[Heltec Case Study]].

<details>
<summary>🔍 Overlap with the other tools</summary>

None of the planning tools (Spec Kit, BMAD) enforce TDD at the moment the code is written; that gap is what Superpowers fills. On smaller projects with careful human review, Spec Kit's light quality gates may be enough on their own. None of the four tools replaces a human reviewer.

You have already met skills elsewhere in this repo: Spec Kit's own stages are installed as skills under `.claude/skills/` and `.agents/skills/`.

</details>

📚 Source: [github.com/obra/superpowers](https://github.com/obra/superpowers) · transcript [slide 14](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-en.md#slide-14--superpowers-discipline-the-ai-cant-skip)

---

➡️ **Next:** [[BMAD]]

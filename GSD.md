# 🏃 GSD

> 📌 **TL;DR:** GSD, short for "Get Sh*t Done" ([gsd-core](https://github.com/open-gsd/gsd-core)), is at heart a **context engineering** tool. Every task gets a fresh agent with a clean context window, so long projects never rot. Its metaphor is **fresh context**, and it sits in the **execution layer**. In the talk it is a backup slide (slide 38).

| | |
|---|---|
| 🏷️ Metaphor | Fresh context |
| 🧱 Layer | Execution discipline |
| 📦 Repo | [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) |
| 📦 Install | See its README |

## ❓ What it is

Think of a relay race. No runner tries to run the whole marathon; each one starts fresh, takes the baton, and runs one leg at full speed.

GSD's insight is the one from the context rot slide (slide 9): quality drops as the context window fills, so **never let it fill**. See [[What is Spec-Driven Development]] for context rot.

## 🕐 When to use it

From the talk's decision rule (slide 17), the context track:

1. **Are your AI sessions long, hours of work on their own?** If yes → add GSD, because you will hit context rot.
2. If no: **does a human review the output after each phase?** If nobody does → add GSD. If you review every phase → skip it; each review is a natural checkpoint.

> 💡 **Tip:** write decisions into files, not the chat, so a fresh session can pick them up.

## ⚙️ How it works

- Every task gets a **new, clean context**: a fresh agent that only sees what that task needs.
- **Independent tasks** can run side by side in parallel waves; dependent ones wait.
- Your **main session stays small** while the helpers do the heavy lifting.
- The project's **memory lives in files**, not in one long chat. That is what lets each fresh runner pick up the baton.

The gsd-core README describes this as a fresh 200,000-token context per task; that number is the project's own claim.

<details>
<summary>📜 A note on the repository's history</summary>

The original repository, `gsd-build/get-shit-done`, is now **archived**, and its README points to [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core). The original project was published under the name TÂCHES. Use gsd-core.

</details>

## 🌡️ How it maps to the Heltec project

**GSD was not used, on purpose.** Running the project through the context track:

- **Long sessions?** No. Each Spec Kit stage was a short, focused session.
- **Human review after each phase?** Yes. The author read and approved every document before the next stage started.

So the context track said: skip GSD. Spec Kit alone, plus a human, was the right size for that job.

The project still follows GSD's core habit: every decision lives in a file (`spec.md`, `plan.md`, `tasks.md`), so any fresh session can be handed the spec and pick up where the last one stopped.

<details>
<summary>🔍 Why the planning tools don't cover this</summary>

Planning tools do not solve context rot: a planning agent can drift in a long session like any other. Planning frameworks solve "what to build"; GSD and Superpowers solve "how to build it reliably for hours". None of the four replaces a human reviewer, and hardware testing is still on you.

</details>

📚 Sources: [gsd-core](https://github.com/open-gsd/gsd-core) · transcript [slide 38](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-en.md#slide-38--backup-gsd-a-fresh-start-for-every-task)

---

➡️ **Next:** [[Tool Comparison]]

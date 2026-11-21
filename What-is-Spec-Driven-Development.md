# 📘 What is Spec-Driven Development?

> 📌 **TL;DR:** Spec-Driven Development (SDD) means writing down what the software should do **before** an AI coding agent writes the code, and keeping those decisions in files inside the repository instead of in chat history. The spec, not the code and not the chat, is the source of truth.

A **spec** is simply a written description of what the software should do.

## 🎂 The problem: one prompt, many hidden questions

The case study starts from this prompt, word for word:

```text
Build an application for a Heltec WiFi Kit V3 that reads a sensor,
shows the value on the display, and shows a warning when the value is too high.
```

It sounds complete. But what does "too high" mean? At the number, or just above it? If the temperature hovers at the edge, does the warning flicker? Which sensor, and what if it stops answering?

The AI will not stop and ask. It answers every one of those questions anyway, silently, by guessing. It is like ordering a birthday cake by saying only "make it nice": every decision you skipped, the baker made for you.

## 🕳️ The intent gap

What you meant and what you typed are not the same thing. Humans used to fill that gap with conversation. An agent (an AI that can edit files and run commands on its own) fills it with guesses, at high speed. The faster the builder, the faster the gap grows.

The fix sounds almost boring: write the intent down first, in a form both people and the AI can read, and keep it up to date.

## 🧻 Vibe coding vs SDD

| Vibe coding | Spec-driven |
|---|---|
| Describe, accept, run, re-prompt | Write intent, review it, then generate |
| Decisions live in chat history | Decisions live in files next to the code |
| Fine for throwaway prototypes | Worth it once the code has to last |

It is a napkin sketch versus an architect's blueprint. This is not good versus bad. One question decides it: **will this code need to survive?** If yes, it deserves a spec.

![Direct prompting vs spec-driven development](images/diagram-prompt-vs-spec-en.svg)

## 🔁 The workflow (as Spec Kit runs it)

```mermaid
flowchart TD
    C[constitution<br/>house rules, once per project] --> S[specify<br/>what and for whom]
    S --> CL{{clarify<br/>answer the open questions}}
    CL --> P[plan<br/>how to build it]
    P --> T[tasks<br/>numbered to-do list]
    T --> A{{analyze<br/>cross-check the documents}}
    A --> I[implement<br/>code and tests]
    I -. learned something? update the spec .-> S
```

Clarify and analyze are the two checkpoints Spec Kit adds; they are optional but worth it. When you learn something while building, you do not quietly patch the code: you update the spec and regenerate from there.

> 💡 **Tip:** when the code and the spec disagree, fix the spec first.

## 🎒 Why context matters

At any moment the AI only sees what is on its "desk": your instructions, the files it opened and the conversation so far. That desk is the **context window**, and it has a fixed size. **Context engineering** is choosing what goes on the desk on purpose. A short spec and plan are ideal: dense, current and relevant.

In long sessions, early decisions get buried and quietly ignored. That is **context rot**. Researchers at Chroma tested 18 models and found performance becomes less reliable as input gets longer; the "Lost in the Middle" paper showed models use the start and end of a long input better than the middle.

> 💡 **Tip:** when the AI starts forgetting what you agreed, start a fresh session and hand it the spec.

<details>
<summary>🧱 What each stage catches (from the textbook)</summary>

| Stage | Catches |
|---|---|
| Specification | "We never agreed what this does" |
| Clarification | "We agreed on the happy path, not the edges" |
| Plan | "We agreed what, not how, and 'how' has real constraints" |
| Tasks | "We know the plan, not the order or the dependencies" |
| Analyze | "Two of our own documents quietly disagree with each other" |

</details>

<details>
<summary>🙅 When <b>not</b> to use a spec</summary>

From [textbook chapter 22](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/textbook.md#22-when-not-to-use-spec-kit):

- **Throwaway spikes or prototypes** you plan to discard.
- **Trivial, unambiguous changes**, like renaming a variable or bumping a dependency.
- **When you do not yet know what is technically possible** and need to explore first. That is research, not specification.

SDD earns its cost when getting the requirement wrong is expensive.

</details>

<details>
<summary>❓ "Isn't this just waterfall again?"</summary>

No. Waterfall freezes the document; here the spec is living, and the feedback loop updates it whenever you learn something.

</details>

📚 Long form: [docs/textbook.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/textbook.md), chapters 1 to 3.

---

➡️ **Next:** [[Spec Kit in a Nutshell]]

# 🎬 BMAD

> 📌 **TL;DR:** [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (Breakthrough Method for Agile AI-Driven Development) gives you a **team** of specialized AI agent roles instead of one general assistant. Where Spec Kit organizes documents, BMAD organizes agents. It sits in the **planning and governance layer**, and fits bigger projects that need serious planning up front.

| | |
|---|---|
| 🏷️ Metaphor | The team |
| 🧱 Layer | Planning and governance |
| 📦 Install | `npx bmad-method install` (see its README) |
| 📖 Docs | [docs.bmad-method.org](https://docs.bmad-method.org/) |

## ❓ What it is

Think of a film crew. The director, the camera operator and the editor each have one clear job, and they pass the work along in a known order.

BMAD's organizing idea is the **agile team**. You get several specialized agent roles, such as an **analyst**, a **product manager**, an **architect**, a **developer** and a **tester**. Each has a narrow job and its own focused context.

## 🕐 When to use it

- **Bigger projects** that need serious planning up front, with several roles and hand-offs.
- In the textbook's words, heavier multi-agent frameworks like BMAD bring "more structure, more process overhead, aimed at larger or more regulated efforts".
- On a small project the full crew is overkill.

> 💡 **Tip:** borrow only the roles you miss; a small project rarely needs the whole team.

## ⚙️ How it works

The key feature is the **handoff**. Each role produces a written document (a brief, a requirements document, an architecture, user stories) and passes it to the next role. That leaves an audit trail of every decision.

The work moves through four phases, left to right:

**1. Analysis → 2. Planning → 3. Solutioning → 4. Implementation**

In each phase, the agents write a document, and that document is what the next phase starts from. For the exact roles and documents per phase, see the [BMAD docs](https://docs.bmad-method.org/).

**Quick flow:** for a bug fix or a small feature you skip the first three phases and go straight to a short spec, a story and a review.

<details>
<summary>🧭 BMAD next to Spec Kit</summary>

Both live in the planning layer: "what are we building, why, and under which rules?" Spec Kit's niche is deliberately in between: more structure than a bare prompt, less ceremony than a multi-role framework. That is why the talk uses it, not because the alternatives are worse for every project.

There is real overlap: BMAD has a tester role and Spec Kit has an acceptance checklist, so on smaller projects with careful human review, the planning layer may be enough on its own. Planning tools do not solve context rot, though; see [[GSD]].

</details>

## 🌡️ How it maps to the Heltec project

**BMAD was not used.** The Heltec monitor is a small, single-feature firmware project, and the talk picked **Spec Kit** as its one planning tool. The decision rule starts with "pick one planning tool", and one was enough here.

If you squint, the Spec Kit artifacts play the role of BMAD's handoff documents: `spec.md` (the what), `plan.md` and `research.md` (the architecture), and `tasks.md` (the work items). The difference is that in Spec Kit one agent writes them all, stage by stage, with a human approving each one.

<details>
<summary>🎻 Related idea from the talk: teams of skills</summary>

Slide 30 describes a different, custom setup: the talk itself was planned by three AI roles (an architect who coordinated, a product owner who wrote the brief, and a senior developer who estimated the work and checked the facts). That was a custom setup on the author's machine, not BMAD and not a product you can download, but it shows the same "roles with handoffs" pattern.

</details>

📚 Sources: [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) · [BMAD docs](https://docs.bmad-method.org/) · transcript [slide 15](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-en.md#slide-15--bmad-an-ai-agile-team)

---

➡️ **Next:** [[GSD]]

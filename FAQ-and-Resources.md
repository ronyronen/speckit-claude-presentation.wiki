# ❓ FAQ and Resources

> 📌 **TL;DR:** Quick answers to the questions people ask after the talk, a learning path in order, and every reference the talk cites. Have a question that is not here? Open an [issue](https://github.com/ronyronen/speckit-claude-presentation/issues).

## 💬 FAQ

<details>
<summary><b>Isn't this just waterfall again?</b></summary>

No. Waterfall freezes the document; here the spec is living, and the feedback loop updates it whenever you learn something.

</details>

<details>
<summary><b>Which tool should I start with?</b></summary>

One planning tool. Spec Kit is the one used in this talk. Then use the [decision rule](Tool-Comparison) for the rest.

</details>

<details>
<summary><b>Does it work with my AI assistant?</b></summary>

Spec Kit supports several assistants, including Claude Code and Codex, and its files do not depend on any one of them. Claude Code uses `/speckit-<command>`; Codex uses `$speckit-<command>`.

</details>

<details>
<summary><b>How long did the Heltec spec take?</b></summary>

Specify through implement all ran on one day, 2026-09-10, per the tags and commit dates in the repo. See [[Git Checkpoints]].

</details>

<details>
<summary><b>Do I need the hardware?</b></summary>

No, not to learn. The 11 decision-logic tests and the firmware build both run without a board. You need a Heltec WiFi Kit V3 and a DHT22 only to flash and watch it run.

</details>

<details>
<summary><b>Is the BME280 version tested on hardware?</b></summary>

Not yet. The DHT22 path is verified on the physical board; the BME280 path builds cleanly but is still pending physical re-verification.

</details>

<details>
<summary><b>Is there a recording of the talk?</b></summary>

Not in this repo. Read the [transcripts](Slides-and-Transcripts) instead: one section per slide, numbered as in the deck.

</details>

<details>
<summary><b>Why does the textbook say 30 °C when the slides say 27 °C?</b></summary>

The first clarify session (2026-09-10) chose 30 / 28 °C. During hardware bring-up (2026-09-14) the band was lowered to 27 / 25 °C so a cupped hand can trigger it, and recorded as a new clarification in `spec.md`. Some older docs and diagrams still show the original band; `spec.md` is the source of truth.

</details>

<details>
<summary><b>Do I have to use all four tools?</b></summary>

No. Sometimes you need none of them: skip the spec for throwaway experiments, trivial changes, or pure exploration.

</details>

## 🧭 Where to go next

A learning path for after the talk, in order:

1. **Read the textbook:** [docs/textbook.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/textbook.md). It covers everything from the talk in long form.
2. **Replay the case study** tag by tag: [[Git Checkpoints]].
3. **Try Spec Kit on one small feature of your own:** [Spec Kit docs](https://github.github.io/spec-kit/) and GitHub's [introduction to spec-driven development](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/).
4. **Add Superpowers** and practise TDD with it: [[Superpowers]].
5. **Learn the fundamentals** (see the reading list below).
6. **Add other layers only when you feel the pain:** [BMAD docs](https://docs.bmad-method.org/) for up-front planning with roles, [GSD](https://github.com/open-gsd/gsd-core) for long sessions.

> 💡 **Tip:** learn one layer at a time: a spec first, tools only when you feel the pain.

## 📚 Reading list

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Liu, N. F. et al. (2024), [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172), TACL
- Chroma, [Context Rot](https://www.trychroma.com/research/context-rot) (2025)
- Martin Fowler's site, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- Anthropic, [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- Dwarampudi, V. (2026), [Spec-Driven AI: BMAD, SpecKit, GSD & Superpowers](https://vimal-dwarampudi.medium.com/spec-driven-ai-bmad-speckit-gsd-superpowers-2cae4512819a), Medium

<details>
<summary>🔗 Tool and platform links</summary>

- [Spec Kit](https://github.com/github/spec-kit) · [Superpowers](https://github.com/obra/superpowers) · [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) · [GSD (gsd-core)](https://github.com/open-gsd/gsd-core)
- [Claude Code documentation](https://code.claude.com/docs) · [Claude Code plugins](https://code.claude.com/docs/en/plugins)
- [Codex documentation](https://developers.openai.com/codex)
- [PlatformIO](https://platformio.org/) · [Heltec WiFi Kit 32 (V3)](https://heltec.org/project/wifi-kit32-v3/)

</details>

## 📦 This repo

- [Repository](https://github.com/ronyronen/speckit-claude-presentation) · [Releases](https://github.com/ronyronen/speckit-claude-presentation/releases) · [Issues](https://github.com/ronyronen/speckit-claude-presentation/issues)
- [Textbook](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/textbook.md) · [Setup](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/setup.md) · [Troubleshooting](https://github.com/ronyronen/speckit-claude-presentation/blob/main/docs/troubleshooting.md)
- [License (MIT)](https://github.com/ronyronen/speckit-claude-presentation/blob/main/LICENSE)

---

➡️ **Back to:** [[Home]]

# 🎤 Slides and Transcripts

> 📌 **TL;DR:** Two PowerPoint decks (English and Hebrew) with identical content, and a reader's edition of the talk in each language. Download them from the repo or from the [latest release](https://github.com/ronyronen/speckit-claude-presentation/releases/latest), which attaches all four files.

## 📥 Downloads

| File | Language |
|---|---|
| [speckit-workshop.pptx](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/speckit-workshop.pptx) | 🇬🇧 English deck |
| [speckit-workshop-he.pptx](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/speckit-workshop-he.pptx) | 🇮🇱 Hebrew deck |
| [transcript-en.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-en.md) | 🇬🇧 English transcript |
| [transcript-he.md](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-he.md) | 🇮🇱 Hebrew transcript |

> 📝 **There is no recording of the talk in this repo.** The transcripts are the closest thing: they are written to be read alongside the slides.

## 📖 What the transcripts are

Each transcript is a **reader's edition** of the talk, written like a paper: one section per slide, numbered as in the deck so you can read along, with numbered references at the end. Timings and presenter cues live only in the speaker notes inside the decks.

## 🧭 How the deck is organized

Each deck has **28 timed slides** (45:00, including 3:00 of Q&A) and **8 backup slides** at the end. A divider slide opens each of the six parts and the backup section, for **43 slides in all**. Tips appear on the slides as a light-bulb icon.

| Part | Time |
|---|---|
| Opening, the intent gap, vibe coding vs SDD | 8:00 |
| Context engineering and context rot | 4:00 |
| Spec Kit (with a cake-order walkthrough), Superpowers, BMAD and GSD as layers, plus the decision rule | 12:00 |
| Case study: Heltec firmware with Spec Kit | 8:00 |
| GitHub team workflow | 5:00 |
| What's next | 3:00 |
| Close and Q&A | 5:00 |

The vibe coding vs SDD, Spec Kit, Superpowers and BMAD slides each carry a diagram. One backup slide explains GSD as a relay diagram, and the last one is a learning path (see [[FAQ and Resources]]).

## 🇮🇱 בעברית

<div dir="rtl">

**פיתוח מבוסס spec עם AI**

*קודם כותבים מה רוצים. אחר כך ה-AI בונה.*

גרסת קריאה של ההרצאה, שנכתבה כדי לקרוא אותה לצד השקפים. כל סעיף מתאים לשקף אחד ונושא את המספר שלו, כך שקל לעקוב.

[המצגת בעברית](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/speckit-workshop-he.pptx) · [התמליל בעברית](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/transcript-he.md)

</div>

## 🔑 Five takeaways (slide 32)

1. Write the intent down before the AI writes the code. The spec, not the chat, is the source of truth.
2. Keep the AI's desk tidy. Context rots in long sessions, so keep sessions short and decisions in files.
3. Pick your layers by pain. Start with planning; add context isolation or enforced discipline only when you feel those problems.
4. On the Heltec project, Spec Kit plus a human reviewing each stage was enough.
5. Make it a team sport: issues, branches, pull requests and a shared `specs/` folder.

> 💡 **Tip from the talk:** before your next AI coding session, write a one-page spec. Who is it for, what should it do, and how will you know it works?

<details>
<summary>🛠️ Rebuilding the decks yourself</summary>

[`presentation/content/deck.yaml`](https://github.com/ronyronen/speckit-claude-presentation/blob/main/presentation/content/deck.yaml) is the single source for both decks: every slide's EN and HE text, tips, speaker notes and time budget. Edit the YAML, never the `.pptx` files.

```bash
pip install -r presentation/build/requirements.txt
python3 -m presentation.build.build_decks --lang both
```

This also rewrites the two transcripts. Validate timing and EN/HE sync with:

```bash
python3 -m presentation.build.validate presentation/content/deck.yaml
```

Run the tests with `python3 -m pytest presentation/build/tests -q`. Both decks use Arial (Courier New for code), so no fonts need installing. Full details are in the [README](https://github.com/ronyronen/speckit-claude-presentation/blob/main/README.md#rebuilding-the-decks).

</details>

<div align="center">

<img src="images/qr-wiki.png" alt="QR code linking to this wiki" width="200">

**github.com/ronyronen/speckit-claude-presentation/wiki**

</div>

---

➡️ **Next:** [[What is Spec-Driven Development]]

# Second Pass

**AI writes the first draft. The teacher does the second pass.**

Second Pass is a Claude skill from [Leanwistik](https://leanwistik.substack.com) that checks any AI-made language-teaching resource before it reaches students. Give it a worksheet, reading text, dialogue, quiz or answer key, and it returns a score out of 100, the exact lines that need fixing, a checked answer key and a corrected version.

Built for language teachers (any language, CEFR A1 to C2). It also works for L&D and general-subject handouts.

## The seven checks

| # | Check | Points |
|---|---|---|
| 1 | Accuracy (language, explanations, answer key) | 20 |
| 2 | Level fit (CEFR vocabulary, structures, length) | 15 |
| 3 | Natural language (sounds like real speakers) | 15 |
| 4 | Thinking (beyond recall and repeat) | 15 |
| 5 | Communicative purpose (learners use the language for a reason) | 15 |
| 6 | Inclusion and representation | 10 |
| 7 | Teacher voice (fits this class, no AI traces) | 10 |

## The verdict

- **Teach it**: 85 to 100 and a clean answer key
- **Fix it first**: 60 to 84, or any fixable accuracy error
- **Bin it**: under 60, or the material does not match the lesson aim

A single wrong answer in the key caps the verdict at Fix it first.

## What you get back

1. Score and verdict
2. The one fix that matters most
3. A scorecard with a reason for every check
4. Flagged lines, each quoted with the problem and the fix
5. An item-by-item answer key check
6. Two or three questions only you can answer, to make it yours
7. A corrected version with every change marked

## Install

**Claude app (claude.ai or desktop):** download this repository as a ZIP, then upload it in Settings > Capabilities > Skills (the folder must contain `SKILL.md`).

**Claude Code:** copy the folder into your skills directory:

```bash
git clone https://github.com/Leanwistik/lwk-second-pass.git ~/.claude/skills/lwk-second-pass
```

## Use

Paste or upload your material and say:

```
/second-pass
Spanish, A2, teenagers. Aim: talk about weekend plans with "ir a + infinitive".
```

If you leave out the level, learners or aim, the skill asks once or makes a sensible guess and tells you.

## About

Made by Leanwistik, practical AI for language teachers and L&D. Weekly workflows in the [Leanwistik Brief](https://leanwistik.substack.com).

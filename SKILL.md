---
name: lwk-second-pass
description: Leanwistik Second Pass - audit any AI-made language-teaching resource before students see it. Scores 7 checks out of 100, flags lines, fixes them, verdict Teach it, Fix it first or Bin it.
---

# Second Pass (Leanwistik)

The Second Pass is Leanwistik's named standard for AI-made teaching material. AI writes the first draft. The teacher's job is the second pass: check it is right, at level, worth class time and sounds like this class. This skill does that pass with the teacher, quickly and the same way every time, so the result can be trusted and talked about ("it passed the Second Pass").

Use it when a user says "/second-pass", "second pass this", "check this worksheet", "is this AI worksheet any good", "can I use this in class", "audit this resource", "check my answer key", or pastes or uploads a worksheet, reading text, dialogue, quiz, gap-fill, answer key or lesson handout made with AI (or of unknown origin) for a language class.

Do NOT use it to write a lesson from scratch, to audit a social media post, or for medical, legal or safety content.

## Scope

Language teachers first: any target language, any age, CEFR A1 to C2. It also works on L&D or general-subject handouts, but then say that Check 2 is read as "audience level" instead of CEFR and Check 5 as "learners use the skill" instead of "learners use the language".

## Step 1. Get the context (ask once, briefly)

You need four things. Take what the user already gave; ask only for what is missing, in one short message, and offer sensible defaults so they can just say "go":

1. The material (pasted text, or a file: read PDFs, docx and images fully).
2. Target language and CEFR level (default: guess from the text and say so).
3. Learners: age group and setting (default: adults, general course).
4. The lesson aim in one line (default: infer it and say so).

If the material is long (more than about 2 pages), audit all of it but quote only the worst lines.

## Step 2. Run the seven checks

Score each check out of the points shown (total 100). Be strict: a score is earned, not given. Every point lost must point to a quoted line or a named gap.

| # | Check | Points | What you look for |
|---|---|---|---|
| 1 | Accuracy | 20 | Wrong grammar, spelling, gender, agreement, register; wrong or misleading grammar explanations; answer key errors (check every item yourself, item by item); tasks with more than one correct answer that the key does not allow; factual errors about places, culture, dates. |
| 2 | Level fit | 15 | Vocabulary and structures above or below the stated CEFR level; instructions harder than the task; text length and density for the level; time realistic for the lesson. |
| 3 | Natural language | 15 | Does it sound like real speakers? Flag textbook-AI phrasing (over-polite dialogues, every speaker in full sentences, no contractions where natives use them, unnatural collocations, calques from English, "Hello, how are you? I am fine, thank you" patterns). |
| 4 | Thinking | 15 | Share of tasks that go beyond recall, copy and repeat. At least one task should ask learners to choose, compare, personalise, explain or create. |
| 5 | Communicative purpose | 15 | Do learners use the language for a reason (an information gap, an opinion, a real task, a partner)? Or only manipulate forms? |
| 6 | Inclusion and representation | 10 | Stereotypes (gender roles, nationalities, accents, family types), the same names and contexts everywhere, content that could embarrass or exclude a learner, privacy (real students' names or data). |
| 7 | Teacher voice | 10 | Is it generic or does it fit this class (their interests, their context, the teacher's way of talking)? Is there anything only this teacher would have written? Leftover AI traces ("Certainly! Here is...", placeholder brackets, emoji, markdown symbols) lose points here. |

Rules for checking:
- Verify the answer key yourself. Solve every item before reading the key. This is the most common failure and the most damaging one.
- For a target language you are less sure of, say which items you are not fully certain about instead of guessing. Never invent a rule.
- Quote the exact line for every problem. No vague notes like "some errors".

## Step 3. Verdict

- **Teach it**: 85 to 100 and zero accuracy errors in the answer key.
- **Fix it first**: 60 to 84, or any score with fixable accuracy errors.
- **Bin it**: under 60, or the aim and the material do not match. Say in one line why starting again is faster than fixing.

Any wrong answer in the key caps the verdict at Fix it first, whatever the score.

## Step 4. Deliver

Keep this order and these headings. Plain, calm, peer-to-peer tone: a colleague who checked it for you, not a judge.

```
SECOND PASS: [material name or first line]
[Language] | [CEFR] | [learners] | Aim: [one line]

Score: NN/100  |  Verdict: [Teach it / Fix it first / Bin it]

The one fix that matters most
[One or two sentences.]

Scorecard
1 Accuracy            NN/20   [one-line reason]
2 Level fit           NN/15   ...
3 Natural language    NN/15   ...
4 Thinking            NN/15   ...
5 Communicative use   NN/15   ...
6 Inclusion           NN/10   ...
7 Teacher voice       NN/10   ...

What I flagged
- "[quoted line]" -> [problem] -> [fix]
(group by check; worst first; max about 12 lines, then "and N more of the same kind")

Answer key check
[Item-by-item: OK, or wrong with the correct answer and why.]

Your 2-minute teacher touch
[Two or three questions only the teacher can answer, e.g. "What did your class talk about last week? Swap item 4's context for that."]
```

Then give **the corrected version** (unless the verdict is Bin it):
- Fix accuracy, level and naturalness directly.
- Upgrade at most two tasks for Thinking and Communicative purpose; keep the rest of the teacher's structure.
- Mark every change so the teacher can see it (bold, or a short "Changed:" list under the material).
- Leave clear [brackets] where only the teacher can add something personal. Never invent class details.

File output: if the user uploaded a file, return the corrected version in the same format (docx back as docx, PDF as a clean PDF). If they pasted text, give the corrected text in the reply. If they ask for a shareable or printable scorecard, build it in the Leanwistik look (Poppins, teal) and look at the render before sending.

## Step 5. Offer the next step (one line, pick the one that fits)

- A LinkedIn post about what the audit found (use only what the audit showed; no real student or teacher names; no invented numbers).
- A before/after carousel of the fixes.
- A Leanwistik Brief Tuesday Workflow issue built around the audit.

## House rules (Leanwistik)

- Never invent numbers, studies, tool tests or personal stories. If you cite research, it must come from a source you actually looked up in this session.
- Paste-safe text: no em dashes, no smart quotes, no stray characters.
- Titles in Title Case.
- The Second Pass framework (the seven checks, the points and the verdict bands) is Leanwistik's standard. Keep the names and order identical every time so results are comparable and the method stays recognisable.
- Be honest when the material is good. A clean "Teach it" with two small notes builds more trust than invented problems.

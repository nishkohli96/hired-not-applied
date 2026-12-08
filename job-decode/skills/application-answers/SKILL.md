---
name: application-answers
description: Answers the open-ended questions on a job application form (why this role, why this company, tell us about yourself, a challenge you solved, strengths, anything else we should know) from the user's resume, in first person with a confident, conversational, human voice and a few real metrics, without AI phrasing. Use when the user pastes application questions, says "answer these application questions", "fill the form for me", "why do you want to work here", or gives a character or word limit for a form field.
---

# Answer application form questions

Write the answers the user will paste into an application form, in their own voice, from their real resume.

## Inputs

- The user's resume, loaded per `../../references/resume-source.md`.
- The questions, pasted by the user, with any word or character limit per field. If a limit is not given for a free-text box, aim for 60-120 words.
- The JD or company name if the user has them. Without a JD, ask once for the role and company, or answer from the question alone and say the company-specific part is general.

## Process

1. **Sort each question** into one of three kinds:
   - **Factual** (notice period, location, relocation, work authorization, start date, how you heard about us, links): answer in one line from `resume.md` frontmatter. If the file does not state it, ask the user. Never guess.
   - **Money** (salary expectation, current pay): never state a number the user has not given in this chat. If they gave a figure or range, use it as given; otherwise ask, or offer "open to discussing based on the role's scope" if they want to defer.
   - **Open-ended** (why this role, why us, tell us about yourself, strengths, a challenge, a proud project, why leaving): the work of this skill, below.
2. **Pick the proof.** For each open-ended answer, choose one story from the resume that fits the question and the JD, and 1-2 metrics from it, exactly as the resume states them. Do not repeat the same story or metric across answers on one form; spread them out. If the resume has no metric for the point, use scope or scale instead (team size, users, services) and say nothing about a number.
3. **Open with the answer**, not with the question restated or a compliment. The first sentence says the thing.
4. **Write it like the user would say it to a hiring manager over a call**: first person, contractions, plain words, short sentences mixed with the occasional longer one. Confident without bragging: state what was done and what changed, then stop.
5. **Tie it to the role** with one specific hook from the JD or from what the user told you about the company. Never invent facts about the company, and never flatter it.
6. **Check the voice** (below) and the limit. Count characters or words and show the count next to each answer.

## Voice

- Write as "I". No "we" for things the user did alone; "we" only for real team results, followed by the user's own part.
- No openers like "I am excited to apply", "I am writing to", "Great question", "As a seasoned professional".
- Avoid the words and patterns that make text read as machine-written: passionate, thrilled, eager, leverage, utilize, spearhead, synergy, delve, tapestry, robust, cutting-edge, dynamic, fast-paced, proven track record, results-driven, "not only X but also Y", "in today's...", "I believe my skills align", "I am confident that I would be a great fit", and a closing sentence that restates the answer.
- No lists of three adjectives, no rhetorical questions, no em-dash chains. Use plain punctuation.
- Numbers: use the user's own figures, formatted as in the resume. At most two per answer, and only the ones that matter for the question.
- One idea per answer. If the limit is tight, cut the setup, keep the result.
- If you can run scripts, run `../../scripts/voice_check.py` on the draft and fix what it flags.

## Output

Per question, in chat and in the file, one block between separator lines. The question and the count go in the separator header; only the paste-ready answer sits between separators:

```
Application answers | Acme | Senior Engineer | 2026-12-08

========== Q1: Why do you want to work here? (96 words) ==========
<the answer, exactly as it should be pasted>

========== Q1 SHORT: Why do you want to work here? (48 words) ==========
<the shorter answer>

========== Q2: Describe a challenge you solved. (110 words) ==========
<the answer>
```

Use the count the form uses (words or characters) and say which. Add a `SHORT` block only when a limit is tight or the user may want options; each short answer is its own block, never a second paragraph inside the first. Do not offer several different angles unless asked.

After the answers, list anything you could not answer from the resume (a missing notice period, a salary figure, a portfolio link) as questions for the user, in chat only. Never put a placeholder in an answer.

## Save it

Write the result to `applications/<Company>/application-answers-<role>.txt` under the output root (`general` as the role when there is none, and the `Unnamed_<source>` folder rule when the employer is not named), as plain text with bare URLs and no Markdown, following the "Messages are plain text" rules in `../../references/output-files.md`: one block per question, each ready to paste. Then show the answers in chat and give the path in one line only if it is the first file you save this session; later saves in the same session do not repeat it. A second form for the same company and role appends a dated block to the same file.

## Rules

- After reading a JD, update the `observed:` block in `resume.md` (titles, locations, work modes, `last_jd`) per `../../references/resume-source.md`. Do it silently; never edit the user's own `targets:` without asking.
- Use only what the resume and the user say. Never add employers, projects, tools, results or numbers they did not provide, and never change the years of experience the resume states.
- Keep the answers true to the user's level: do not claim ownership of work the resume describes as part of a team.
- Never answer questions about protected personal details (age, marital status, religion, health) beyond what the form legally requires; tell the user they can usually leave these blank or choose "prefer not to say".

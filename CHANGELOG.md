# Changelog

All notable changes to hired-not-applied. The marketplace version is the number in `.claude-plugin/marketplace.json`; each entry lists the plugin versions it shipped. Format follows [Keep a Changelog](https://keepachangelog.com).

## [0.25.0] - 2026-12-08
job-radar 0.4.0 · networking 0.14.0

### Changed
- **Output is grouped in folders, not long file names.** Research is saved as `research/<skill>/<file>` (`research/hiring-radar/2026-12-08.md`, `research/company-intel/Acme.md`) and per-contact work as `people/<Person>/brief.md`, `coffee-chat.md`, `common-ground.md`, so each skill's results can be browsed in one place. Company work still lives in `applications/<Company>/`. Dated runs (hiring-radar, remote-radar, industry-briefing) are named `<date>-<focus>.md`, so two runs on one day with different inputs don't overwrite each other. Existing files are not moved.

## [0.24.0] - 2026-11-13
job-decode 0.15.0

### Added
- **`application-answers`** skill: answers the open-ended questions on a job application form from your resume, in first person, confident and conversational, with one or two of your real metrics per answer and no AI phrasing. Factual fields (notice period, location) come from `resume.md`; salary is never invented. Saved as paste-ready `applications/<Company>/application-answers-<role>.txt`.

## [0.23.0] - 2026-11-13
job-radar 0.3.2 · job-decode 0.14.2 · networking 0.13.0

### Changed
- **Messages are saved as plain `.txt`, not Markdown.** Cold emails, connection notes, InMails and DMs, referral asks, follow-ups and outreach packs have no `#`, `**` or `[text](url)` to clean up before pasting into Gmail or LinkedIn. Links are bare URLs so they turn clickable on paste. Reports, briefs and decodes stay Markdown.
- Cold emails to a named person are saved as `cold-email-<role>-<contact>.txt`, so mailing a hiring manager and a team lead for the same role gives two files instead of one overwriting the other. No named person: `cold-email-<role>.txt`.
- `tailor-resume` layout fixes: contact line under the name is email, phone, LinkedIn, GitHub, city with linked "LinkedIn"/"GitHub" words; the summary is neutral and pronoun-free, 3–5 lines, opening with the designation; only key metrics are bolded; the skills section keeps the user's categories, order and format; education and certifications use a fixed layout; improvement ideas go in chat as suggestions and never as `[X]%` placeholders in the resume.
- `resume-setup` now keeps bold text and hyperlinks when it builds `resume.md` from a PDF or DOCX (it reads link annotations and bold runs, not just text), checks the counts against the source before saving, and `tailor-resume` carries the links and bold into the tailored resume.
- New `scripts/build.sh`: runs `sync-shared.sh`, then builds a single `dist/hired-not-applied.zip` containing the three plugin folders (job-radar, job-decode, networking) as they are, plus `README.md` and `resume-template.md` at the top level. It replaces the three per-plugin zips.
- README install section now starts with a five-step Claude desktop app guide (download, **Customize > Plugins**, **Add > Add marketplace**, add each plugin, use it), a file-upload fallback, and a note on plans, before the Claude Code options.
- Each variant is one block in the file, separated by a rule line, with the word or character count in the rule line so nothing but the message sits inside it. A cold email's `Subject:` is the first line of its block.

## [0.22.1] - 2026-11-13
job-radar 0.3.1 · job-decode 0.14.1 · networking 0.12.1

### Fixed
- **Years of experience** is now the figure stated in your resume's summary or headline, copied as written. `tailor-resume` used to add it up from job dates, which was wrong whenever early roles were condensed or overlapped. The rule lives in the shared resume rules, so every skill follows it. With no stated figure, skills leave years out instead of guessing.
- **Application folders** are named for the company alone: `applications/companyName/`, not `applications/companyName-sde3-fullstack/`. The role moved into the file names (`cold-email-sde3-fullstack.md`) so two roles at one company don't collide.
- **Tailored resume filename** is `<Name>_<Title>_<Company>.<ext>` with no `_Resume` suffix, e.g. `Rahul_Kumar_Senior_Software_Engineer_Company.pdf`.

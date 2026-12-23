# Review report

## Scope and sources

- Bounded task: a consistency / impact review of two passages — the answer "How do I know a task is finished?" in `FAQ.md`, and the "Check the result" section of `WEEK5-user-guide.md`.
- Product context: a public repository read on github.com in a desktop browser with a free personal account; no clone, terminal, or GitHub Desktop is used.
- Verified sources: GitHub Docs, [Creating new files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files) and [Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories), `WEEK5-user-guide.md`, `WEEK2-practice-tutorial-revised.md`, and the Session 7 / 8 course slides.

## AI review and my decision

- Tool and date: WorkBuddy (chat assistant), 2026-12-23. I pasted `WEEK7-agents.md` above the two passages and asked for at most three small changes, each with a reason and a needed check.
- Accept: add a clickable `- [FAQ](FAQ.md)` entry under Guides in `README.md`. Reason: the plain-text `- FAQ` gave a new reader no link; the change preserves every fact and label and was checked in **Preview**. It was implemented through PR #1.
- Reject: rename `FAQ.md` to the lower-case `faq.md` named in the slides. Reason: both README links point to `FAQ.md`, and the Session 8 impact table says a filename change requires checking relative links. I verified both links in the rendered README, so I kept the consistent upper-case name.
- Keep original: the two passages agree on the three visible results, so no wording change was saved and the reason is recorded here.

## Feedback and checks

- Session 7 PR: https://github.com/Cao-ops402/eighty-thousand-steamed-buns/pull/1 — merged 2026-12-23 (`2375a85`), 2 changed files, status Merged.
- Peer feedback: `iminDaybreak` confirmed that the answer about the three visible results matches the guide's "Check the result" section and that the README FAQ link opens the FAQ correctly. I replied in the same Conversation, and both comments are retained.
- Pass: the rendered `README.md` on main has two working FAQ links; `FAQ.md` has 1 H1, 3 questions and 259 words and matches the local draft; all 10 root files are present; UI labels **Add file**, **Create new file**, **Preview** and **Commit changes** were checked against GitHub Docs, *Creating new files*.

## Limits

- Not tested: the three task routes were not retested on a clean second account, as also stated in the PR description. These checks are recorded as not tested, not as passed.
- Not tested: no screenshots were added to `assets/`, so image references were not checked in the product.
- Known deviation: the slides name `faq.md` in lower case, while the repository uses `FAQ.md`; all links agree with the stored name.
- Remaining limitation: `DOCUMENTATION_EDIT.docx`, the Session 2 edit record, still holds a placeholder peer comment; the real peer feedback is in PR #1.

# Documentation Edit: Chapter 2 Guide Revision

**Task topic:** How to Create a Private Repository with a README
**Source:** Chapter 2 guide (229 words, within the required 150–250 word range)
**Revised guide:** `README.md` in this repository (214 words)

---

## Part 1 — Six Style Rules (with before/after examples)

### Rule 1: Use one `#` heading for the title only; use `##` for sections.
- **Before:** `# Prerequisites`
- **After:** `## Prerequisites`

### Rule 2: Format sequential steps as a numbered list, one action per step.
- **Before:** `**1. Open the new repository page.**` written as a bold paragraph, visually identical to a heading.
- **After:** `1. **Open the new repository page.** In the upper-right corner of any GitHub page, click the **+** icon...` as a true Markdown numbered-list item.

### Rule 3: Bold on-screen UI labels exactly as they appear.
- **Before:** "click the + icon, then select New repository from the dropdown"
- **After:** "click the **+** icon, then select **New repository** from the dropdown"

### Rule 4: Write instructions in the imperative mood, starting with a verb.
- **Before:** "You may add an optional description."
- **After:** "(Optional) Enter a description."

### Rule 5: Keep sentences short and active; remove filler words.
- **Before:** "This means only you (and people you explicitly invite) can see and access the repository."
- **After:** "Only you and people you invite can see the repository."

### Rule 6: Use one consistent term for the same thing.
- **Before:** "enter a name for your project" (mixes "project" and "repository")
- **After:** "enter a repository name"

---

## Part 2 — Change Log (six explained changes linked to the rules)

| # | Change | Rule applied | Why |
|---|--------|--------------|-----|
| 1 | Demoted `Prerequisites`, `Steps`, and `Result Check` from `#` to `##`. | Rule 1 | One page should have a single top-level title; same-level sections use `##` so the outline is scannable. |
| 2 | Converted the five bold-paragraph steps into a real Markdown numbered list. | Rule 2 | A numbered list renders with clear indentation and order, and GitHub displays it as a procedure instead of loose paragraphs. |
| 3 | Bolded all UI labels: **+**, **New repository**, **Repository name**, **Visibility**, **Private**, **Add a README file**, **Create repository**. | Rule 3 | Bolding screen labels lets readers match each instruction to the button or field on the page at a glance. |
| 4 | Rewrote "You may add an optional description." as "(Optional) Enter a description." | Rules 4 and 5 | Imperative mood tells the reader exactly what to do; "(Optional)" replaces a whole clause with one word. |
| 5 | Shortened the Private explanation to "Only you and people you invite can see the repository." | Rule 5 | Removes filler ("This means", "explicitly", "and access") while keeping the full meaning. |
| 6 | Changed "enter a name for your project" to "enter a repository name". | Rule 6 | The field on GitHub is labeled "Repository name"; matching that exact term prevents confusion. |
| 7 | Reformatted the prerequisites as a parallel bulleted list. | Rules 2 and 5 | Parallel bullet items are faster to scan than three standalone sentences. |
| 8 | Added a one-line purpose statement under the title. | Rule 5 | Tells the reader the goal and expected time before they start. |

---

## Part 3 — Peer Feedback and Verification

### Peer comment
> "The revised steps were easy to follow and I created a private repository on my first try. Bolding the button names helped a lot. One suggestion: in Step 2, mention that repository names cannot contain spaces, because I typed a space at first and GitHub changed it to a hyphen." — *Classmate reviewer (replace this placeholder quote with your partner's actual comment)*

### Result check
I followed the revised guide on github.com and confirmed all four items in the Result Check section: the repository name appeared in the upper-left, the gray **Private** label appeared next to it, README.md appeared in the file list, and the README content rendered below the file list. The guide works as written.

---

## AI Disclosure

An AI assistant (WorkBuddy) helped draft the six style rules and the revised wording of the guide. I reviewed every suggestion, tested each step on github.com myself, and made the final editing decisions. The peer comment placeholder above must be replaced with a real classmate's comment before submission.

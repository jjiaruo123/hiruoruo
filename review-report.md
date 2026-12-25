# Review report

## Scope and sources

- **Tool and date:** AI chat assistant, 2026-12-25.
- **Input passage:** `user-guide.md`, section "Download the design as a file" (the four steps from **Share** to **Download**, plus the two notes under them).
- **Scope:** one bounded review of that section only. No other file was edited by the review.
- **Product context:** Canva web app at canva.com in a desktop browser, free account, reader with no design experience.
- **Sources used:** the passage above, `quick-start.md`, `reference.md`, and the Canva Help Center article [Create designs using templates](https://www.canva.com/help/create-designs-using-templates/).

## AI review and my decision

The review returned three suggestions. Each one is listed with its reason, the check it needs, and my decision.

1. **Two controls share the label "Download".** Suggestion: in step 4, write "Select **Download** again to confirm and save the file to your computer."
   - **Reason:** Step 2 opens the Download option in the Share panel and step 4 confirms it. One label for two controls can stop a first-time reader.
   - **Needed check:** Open the Share panel in the editor and confirm that the confirm button is labelled **Download**.
   - **My decision:** 【待你确认：accept / revise / reject】 — recommended **accept**: the wording only clarifies an existing label and adds no product fact.

2. **A condition sits after the action.** Suggestion: move the note "If the design has more than one page, use **Select pages**…" so that it appears before step 4, or inside step 3.
   - **Reason:** The project style rule places conditions first, and a reader who already confirmed the download cannot use **Select pages** any more.
   - **Needed check:** Read the reordered section in the GitHub preview.
   - **My decision:** 【待你确认】 — recommended **accept**: no product fact changes, and the change follows the documented style rule.

3. **The cross-reference to Task 2 is plain text.** Suggestion: turn "replace the paid element with a free one in Task 2" into a link to the Task 2 heading, for example `[Task 2](#task-2-edit-text-and-elements)`.
   - **Reason:** The reader can jump to the section instead of scrolling.
   - **Needed check:** Click the link in the GitHub preview; the anchor must still resolve after any heading change.
   - **My decision:** 【待你确认】 — recommended **revise**: accept only after the anchor is verified in preview, because a wrong anchor creates a broken link.

## Feedback and checks

- **Session 7 PR URL:** 【待填：你的 PR 链接】
- **Peer feedback:** 【待填：同学的评论原文，以及你的回复】
- **Checks actually run (2026-12-25):**
  - The repository `jjiaruo123/hiruoruo` is public and its default branch is `main`: **passed**.
  - README links to `quick-start.md` and `user-guide.md` resolve to files that exist: **passed**.
  - Link and file inventory against the README structure block: **failed**, see the list below.
  - The FAQ link from the README: **not tested** — it can only be checked after the FAQ is merged into `main`.
  - Task test (download a design and open the file) and share link test (open the link in a private window): **not tested** — no Canva account access in this session.
  - Canva Help Center pages: **not tested** — the pages did not load in this session, so no claim here is verified against the official help text.

Link problems found, to fix before the final submission:

| File | Current link | Problem | Fix |
| --- | --- | --- | --- |
| `user-guide.md` | `assets/edit-text-toolbar.png` | The image is at the repository root | Use `edit-text-toolbar.png` |
| `user-guide.md` | `assets/elements-panel.png` | The image is at the repository root | Use `elements-panel.png` |
| `user-guide.md` | `assets/download-file-type.png` | The image is at the repository root | Use `download-file-type.png` |
| `user-guide.md` | `assets/share-menu-download.png` | The file does not exist in the repository | Upload the screenshot into `assets/`, or remove the image and its caption |
| `troubleshooting.md` | `../user-guide.md` | The file is at the root, so `../` leaves the repository | Use `user-guide.md` |
| `reference.md` | `../quick-start.md` | The file is at the root, so `../` leaves the repository | Use `quick-start.md` |
| `README.md` | `practice/github-repository-guide.md` | The file does not exist | Point to `Task-A-Repository-Guide.md`, or move that file into `practice/` |

## Limits

- Product behaviour was not tested in a real Canva account, so every product statement in this report still needs an in-product check.
- Paid Pro behaviour, the desktop and mobile apps, and browsers other than the one used for the test are outside the scope of these guides.
- The AI review covered one section of `user-guide.md` only; `quick-start.md`, `faq.md`, and `reference.md` were not reviewed by AI.
- The link problems above are recorded as found, not as passed. They must be fixed and rechecked before the final submission.

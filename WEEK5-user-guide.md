# WEEK5 - User guide

Two tasks that extend the quick start: add a documentation file, then store an image a guide can use. Both use only the browser.

## Add a documentation file in the browser

Add a second Markdown file to the repository you created in the quick start.

### Before you start

- A repository you own, created with [the quick start](WEEK4-quick-start.md).
- You are signed in to GitHub.com in a desktop browser.
- Nothing to install. This task never touches the command line.

### Steps

1. **Open the repository.** On the **Code** tab, look at the file list.
2. **Start a new file.** Click **Add file**, then **Create new file**.
3. **Name it.** In the file name field, type `practice-note.md`.
4. **Write two lines.** Type `# Practice note`, then on the next line type one sentence about what you learned.
5. **Check the formatting.** Click **Preview** and confirm the heading and the sentence appear as separate lines.
6. **Save it.** Click **Commit changes...**, type `Add a practice note` in the **Commit message** field, then click **Commit changes**.

### Check the result

- The file list contains `practice-note.md`.
- Opening it shows the heading **Practice note** and your sentence as separate lines.
- The commit message `Add a practice note` appears above the file list.

## Upload a screenshot for the guide

Store one PNG in `assets/` so a guide can show the control a reader needs.

### Before you start

- The `assets/` folder exists in your repository.
- A PNG saved on your computer, no larger than 25 MiB. Browser uploads cannot exceed this size.

### Steps

1. **Open the folder.** On the **Code** tab, click **assets**.
2. **Start an upload.** Click **Add file**, then **Upload files**.
3. **Choose the image.** Click **choose your files** and select `task-1.png`.
4. **Describe the change.** In the **Commit message** field, type `Add task-1 screenshot`.
5. **Save it.** Click **Propose changes**.

### Check the result

- `assets/task-1.png` opens from the **Code** tab and shows the image.
- The file name ends in `.png`, with the exact lower-case spelling.
- The commit message `Add task-1 screenshot` appears in the file's history.

## If a step fails

- **Upload files** is missing: you are inside a file, not the repository or a folder. Return to **Code**.
- The image is not listed: the upload was never committed. Repeat Steps 4 and 5.
- A guide shows a broken image: compare the written path with the stored one. `asset/Task-1.PNG` will not match `assets/task-1.png`.

## Next

Return to [the README](README.md) and open each guide from its **Guides** list.

## Assets: where screenshots live

Store the screenshots that the guides refer to here; a guide links one as `![Describe the control the reader needs](assets/task-1.png)`, so the path starts from the guide's folder.

Keep the lower-case name `task-1.png` and the `.png` extension. A written link such as `asset/Task-1.PNG` does not match the stored file, because the directory, the name, and the extension must all agree.

## Practice: the earlier tutorial

The earlier GitHub tutorial is kept in two files at the repository root, under the week naming used for every submitted file: [WEEK1-practice-tutorial.md](WEEK1-practice-tutorial.md) is the first draft, and [WEEK2-practice-tutorial-revised.md](WEEK2-practice-tutorial-revised.md) is the revision made to the class writing checklist.

The revised file is the frozen copy: its SHA-256 is `0472d927b406c2fa31b9ebee86da182ee56e752d62a4d830664b88975334f86c`, recorded in [WEEK3-project-proposal.md](WEEK3-project-proposal.md). Read the two files together to see how the six style rules were applied.

# Start Here: GitHub for People Who Have Never Used GitHub

You do not need to learn to code. You do not need to install anything. Everything below happens in a web browser.

---

## What GitHub actually is

Think of it as **Google Drive with a very good undo button**.

- A **repository** (or "repo") is just a folder. This one is called `ctrl-access`.
- Every time you change a file, GitHub keeps the old version forever. Nothing is ever really lost.
- You can make the folder **public** (anyone can see it) or **private** (only people you invite).
- The `README.md` file is special: GitHub displays it automatically as the front page of the folder.

That is genuinely most of it.

---

## Setting it up, step by step

### 1. Make an account
Go to [github.com](https://github.com) and sign up. Free account is fine forever for this.

Pick a username you would not mind being public. Something like `kait-diyode` or `diyode-workshop`.

### 2. Create the repository
1. Click the **+** in the top right, then **New repository**.
2. **Repository name:** `ctrl-access`
3. **Description:** `Open-source assistive technology from DIYode Community Workshop, Guelph`
4. **Public or Private:** see the note below before you pick.
5. Leave every checkbox unticked (do not add a README, we already have one).
6. Click **Create repository**.

### 3. Upload the files
On the empty repo page you will see a link that says **uploading an existing file**. Click it.

Then drag the entire unzipped `ctrl-access` folder contents into the browser window. GitHub will keep your folder structure.

At the bottom, in the box that says "Commit changes", type something like `Initial upload` and click **Commit changes**.

That is it. Refresh the page and your README will be sitting there looking official.

---

## Public or private?

**Recommendation: start private, go public later.**

Reasons to eventually go public:
- Open-source credibility matters for grant applications and sponsor conversations
- Other makerspaces can copy what you built
- Makers Making Change likes to see it

Reasons to start private:
- The budget file has real dollar figures in it
- Once something is public on GitHub, deleting it does not fully erase it from history

To switch later: **Settings**, scroll to the bottom, **Change repository visibility**.

**Before you go public,** check `docs/BUDGET.md` and `docs/PARTNERS.md` and remove anything you would not put on a poster. Partner contact emails are deliberately not in this repo for that reason. Keep those in the contact spreadsheet.

---

## The four things you will actually do

### Edit a file
Click the file, click the **pencil icon** in the top right, type, then scroll down and click **Commit changes**.

### Add a file
Click **Add file**, then **Upload files**, then drag it in.

### See what changed
Click **Commits** (near the top of the file list). Every change you have ever made, with dates.

### Undo something
Open the commit you want to undo, click the **...** menu, click **Revert**.

---

## A few words you will see

| Word | Means |
|---|---|
| Commit | Save. Each save gets a note explaining what you did. |
| Repository / repo | The folder. |
| Clone | Download a copy to your computer. |
| Fork | Someone else makes their own copy of your repo. This is a compliment. |
| Issue | A to-do item or bug report. Useful for tracking build night tasks. |
| Markdown / `.md` | Plain text with simple formatting. `# ` makes a heading, `**bold**` makes bold. That is nearly all of it. |

---

## Two things worth turning on later

**GitHub Pages** turns the `web/` folder into a real website with a real URL, free. Settings, Pages, pick the branch, save. Useful for handing sponsors a link instead of a PDF.

**Issues** gives you a free task tracker attached to the project. Good for "Laura at GPL needs a follow-up" style reminders that would otherwise live in your head.

---

## When something goes wrong

Nothing you do here can permanently break anything. Every version of every file is kept. If a page looks wrong, the fix is almost always to edit the file and commit again.

If you get properly stuck, the thing to search is "github [the thing you are trying to do]" and the first result is usually GitHub's own documentation, which is unusually good.

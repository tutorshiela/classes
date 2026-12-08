# Setting Up a Kanban Board in GitHub

**COMP602 · Full-Stack Web Development · Assessment One, Week 1**

A Kanban board shows your team's work as cards that move across columns, from "not started" to "done". GitHub's version is called **Projects**. This guide takes about **20 minutes** and ends with a board your tutor can see.

> **Use the current "Projects" (the table/board kind).** If you see "Projects (classic)", it is the old version. Don't use it.

---

## What you will have at the end

- [ ] A GitHub Project with a **Board** view
- [ ] Columns: **Backlog · This week · Doing · Review · Done**
- [ ] One card for each Assessment One deliverable
- [ ] Your teammates and your tutor with access
- [ ] The board linked to your team repository

---

## Before you start

- Your team repository exists (see the Week 1 workshop).
- Everyone has a GitHub account and has accepted the invitation to the repository.
- Decide **one person to create the board**. Everyone else will be added to it in Step 5.

---

## Step 1: Create the project

1. Open your **repository** on GitHub.
2. Click the **Projects** tab, then **New project**. (You can also start from your profile or organisation page: **Projects → New project**.)
3. Choose the **Board** template. This is the Kanban layout.
4. Name it clearly, for example `COMP602 – [Client Name] Board`.
5. Click **Create project**.

> If the repository has no **Projects** tab, ask your tutor. Projects can be switched on in the repository's **Settings**.

---

## Step 2: Set up your columns

New boards start with *Todo*, *In Progress* and *Done*. Change them to match this course.

1. In your project, click the **⋯ (menu)** at the top right, then **Settings**.
2. Open the **Status** field. The columns on a board are the options of this field.
3. Rename and add options so you have these five:

| Column | What it means |
| --- | --- |
| **Backlog** | Everything we need to do, not yet scheduled |
| **This week** | We have agreed to do this in the current week |
| **Doing** | Someone is working on it right now |
| **Review** | Finished, waiting for a teammate to check it |
| **Done** | Checked and meets our "definition of done" |

4. Drag the columns into this order if needed.

---

## Step 3: Add your cards

A card is one piece of work. Keep each card small enough to finish in a few days.

**Quick way**

1. At the bottom of the **Backlog** column, click **+ Add item**.
2. Type a title and press **Enter**. This makes a *draft* card.
3. Repeat for each card.

**Issue way (recommended for bigger tasks)**

1. In the **+ Add item** box, type `#` and pick **Create new issue**, or paste the URL of an existing issue.
2. Issues can have a description, a checklist, a person assigned, and a link to the code that fixes them.

> You can turn any draft card into an issue later: open the card and choose **Convert to issue**.

### Starter cards for Assessment One

Add these to **Backlog**, then move this week's cards to **This week**.

**Team (shared)**
- Confirm client (Option A or B)
- Write interview questions
- Run client interview and write up notes
- Write requirements (user stories + acceptance criteria)
- Draw sitemap
- Complete ownership matrix
- Build shared style guide
- Write README

**Individual (create one set per team member, and put your name in the title)**
- `[Name]` User journey
- `[Name]` Wireframes (3+, phone and desktop)
- `[Name]` High-fidelity screens (3+)
- `[Name]` Clickable prototype (named flow)
- `[Name]` Design rationale (300–400 words)
- `[Name]` AI / asset log
- `[Name]` Prepare 5-minute walkthrough

---

## Step 4: Add useful details to each card

Click a card to open it, then fill in what applies.

- **Assignees:** who is doing it. Every card should have **exactly one** owner.
- **Labels:** for example `team`, `individual`, `design`, `docs`.
- **Checklist:** break the card into small steps using `- [ ]` in the description.

**Optional: add a custom field**

1. Project **⋯ → Settings → New field**.
2. Add a **Single select** field called `Priority` with options *Must, Should, Could*. It matches the requirement priorities you will write in Week 2.

---

## Step 5: Give your team and tutor access

1. In the project, click **⋯ → Settings → Manage access**.
2. Invite each teammate and set their role to **Write** (or higher) so they can move cards.
3. Add your **tutor** as well.
4. Make sure the repository itself also has your tutor as a **collaborator**.

> Your tutor can only mark your work if they can see the board. Check this now, not on the due date.

---

## Step 6: Link the board to your repository

If you created the board from inside your repository, it is already linked. If not:

1. Open the **repository → Projects** tab.
2. Click **Link a project** and choose your board.

Linking means issues from your repository can be added to the board in one click.

---

## Step 7: Turn on automation (saves you time)

1. Project **⋯ → Workflows**.
2. Switch on these built-in rules and set the status they apply:

| When this happens | Set Status to |
| --- | --- |
| Item added to the project | **Backlog** |
| Item closed | **Done** |
| Pull request merged | **Done** |

---

## How to use the board every week

1. **Start of week (5 minutes):** as a team, move cards from **Backlog** to **This week**.
2. **When you start a task:** move it to **Doing** and make sure your name is on it.
3. **When you finish:** move it to **Review**. A teammate checks it.
4. **When it's checked:** move it to **Done**.
5. **End of week:** look at what is left in *This week*. Move it back to Backlog or carry it over, and talk about why.

### Our team's "definition of done" (agree on this in Week 1)

A card is **Done** when:
- [ ] The work matches what the card says
- [ ] A teammate has reviewed it
- [ ] Any file or link is saved where the team can find it
- [ ] It is mentioned in the repo or the board if the tutor needs evidence

### Good habits

- **Don't leave everything in Doing.** If more than 2–3 of your cards are in *Doing*, finish some first.
- **Move cards the same day** things change. A stale board is worth no marks.
- **Use card comments** for questions and decisions so there is a record.
- **Commit messages and pull requests** can mention a card, for example `Closes #12`. This closes the issue and moves it to **Done** automatically when the PR is merged.

---

## Troubleshooting

| Problem | Try this |
| --- | --- |
| I can't create a project | Check you have write access to the repository, or create it from your own profile and link it |
| A teammate can't move cards | Project **Settings → Manage access**: they need **Write** or higher |
| My columns don't match the guide | Edit the **Status** field in project settings (Step 2) |
| Cards from my repo aren't showing | Add them with **+ Add item → #** or link the repository (Step 6) |
| I can't find a menu item | GitHub updates its screens now and then. Look for **⋯**, **Settings** or **Workflows** in the project, or ask your tutor |

---

## Final check before Week 1 finishes

- [ ] Board has all five columns
- [ ] All Assessment One cards are on the board
- [ ] Every card has one owner
- [ ] Teammates **and tutor** can see the board
- [ ] Board is linked to the repository
- [ ] You have pasted the board URL into your repository's `README.md`

---

*Official documentation: search "GitHub Docs: About Projects" for the latest screenshots and steps.*

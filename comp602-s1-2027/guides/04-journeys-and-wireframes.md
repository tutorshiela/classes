# User Journeys and Wireframes

## Part 1: The user journey

A journey follows **one user** as they try to reach **one goal**.

1. **Pick the user.** Use a real person type from your interviews, not "everyone".
2. **Write their goal** in one sentence.
3. **List the steps** from the first thing they do to the goal being met.
4. For each step, write: what the user does, what the system does, and any **decision** the user has to make.
5. **Ask "what could go wrong here?"** at every step. Add the error and what the user sees.

Use the table in [templates/user-journey.md](../templates/user-journey.md).

## Part 2: Wireframes

A wireframe is a simple sketch of a screen: layout and function first, colour and style later.

### How to do it

1. **Start on paper.** Five minutes of sketching saves an hour in a design tool.
2. **Use real words,** not "Lorem ipsum". Real labels show whether the screen makes sense.
3. **Design for the phone first,** then the desktop. Show both.
4. **Keep it grey and simple.** Boxes for images, lines for text.
5. **Show where things go:** navigation, headings, forms, buttons, messages.

### Start from a template (and make it yours)

You don't have to begin with a blank page. You can use a **pre-defined template or wireframe kit**, then **revise it to fit your own project idea**. Professional designers do this all the time. What matters is that the final screens clearly belong to **your client** and **your journey**.

**Where to find templates**

- **Figma Community:** search for "wireframe kit", "low fidelity wireframe" or "mobile UI kit", then duplicate one into your own file.
- **Penpot:** it has free libraries and templates you can copy.
- **This repository:** [templates/](../templates/) has starting points for journeys, annotations and your rationale.
- **An AI draft:** you can ask an AI tool for a first layout. Treat it exactly like a template.

Check that the template's licence lets you reuse it. Most free ones do, but they usually ask you to credit the author.

**How to revise a template: use this checklist**

1. **Keep only what you need.** Delete screens, sections and components that your slice doesn't use.
2. **Replace every placeholder.** Swap in real words from your client interviews. No "Lorem ipsum", no other business's names.
3. **Match your journey.** Each screen should be a step in your user journey. If a screen isn't, remove it or change it.
4. **Apply your team style guide.** Use your colours, fonts and spacing, not the template's.
5. **Check phone and desktop.** Make sure the layout still works at both sizes.
6. **Check accessibility.** Look at labels, contrast, focus and alt text again. Templates are often not accessible.
7. **Rename your layers and pages** so a teammate can find things.
8. **Record it in your log.** Note the template name, author, link and what you changed ([templates/ai-log.md](../templates/ai-log.md)).

**Signs the template hasn't been revised enough**

- Placeholder text or someone else's brand is still showing
- Features your client never asked for
- Screens that don't connect to your journey
- It looks nothing like your team's style guide
- Your rationale can't explain why the layout suits **your** users

In your design rationale, say what you started from and why you changed it. That is good evidence of your own thinking.

### Sizes to show

| Layout | Approximate width |
| --- | --- |
| Phone | 360–400 px |
| Desktop | 1200–1440 px |

### Annotating

Next to each screen, write short notes:

- What is this screen **for**?
- What does each **control** do?
- What changes between phone and desktop?
- One **accessibility** note (labels, focus order, alt text)

Use [templates/wireframe-annotation.md](../templates/wireframe-annotation.md).

### Common mistakes

- Only drawing the "happy path" and forgetting errors and empty screens
- Showing only one screen size
- Annotations that describe what you can already see ("this is a button") instead of what it does
- Screens that don't connect to your journey

## See also

- [samples/assessment-1/sample-user-journey.md](../samples/assessment-1/sample-user-journey.md)
- [samples/assessment-1/sample-wireframe-annotation.md](../samples/assessment-1/sample-wireframe-annotation.md)

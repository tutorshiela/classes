# Writing a README and Requirements

All examples use a **fictional** client, a small bakery that takes custom cake orders.

## Part 1: The README

A README is the front door of your repository. Someone new should understand your project in one minute.

### What to include

| Section | What to write |
| --- | --- |
| **Title and one-liner** | What is it and who is it for? |
| **Client** | Who the client is, in a sentence |
| **Team and slices** | Each member and the vertical slice they own |
| **Links** | Kanban board, prototype, any shared documents |
| **Folder map** | What lives where |
| **How to run it** | Added later, when there is code to run |

### Example opening

```
# Bakery Orders
A web app that lets customers order custom cakes online, and lets the owner
see and manage orders in one place.

**Client:** a small independent bakery (fictional example)
**Board:** <link>   **Prototype:** <link>
```

## Part 2: Requirements

A requirement says what the app must do, in a way you can **check**.

### User story

> As a **[type of user]**, I want to **[do something]**, so that **[benefit]**.

### Acceptance criteria

Write at least one for each story, in this shape:

> **Given** [starting situation], **when** [action], **then** [result you can see or measure].

### Priority (MoSCoW)

| Label | Meaning |
| --- | --- |
| **Must** | The app doesn't work without it |
| **Should** | Important, but there's a workaround |
| **Could** | Nice to have if time allows |

### Non-functional requirements

These describe **how well** the app works. They must be measurable.

| Vague (won't score well) | Testable |
| --- | --- |
| "The site should be fast" | "Main pages load in under 3 seconds on a mid-range phone" |
| "It should be accessible" | "All text meets WCAG AA contrast (4.5:1)" |
| "It should work on mobile" | "The order form works at 360 px wide with no sideways scrolling" |

### Checking your requirements

For each one, ask:
- Could a stranger test it and agree whether it passes?
- Did it come from something the client actually said?
- Has one person been named as its owner?

## Part 3: Sitemap (information architecture)

A sitemap lists every page and how they connect. An indented list is fine:

```
Home
├── Order a cake
│   ├── Choose size and flavour
│   ├── Your details
│   └── Review and confirm
├── Menu
├── My orders (signed in)
└── Contact
```

Every requirement should map to at least one page.

## See also

- [samples/assessment-1/sample-requirements.md](../samples/assessment-1/sample-requirements.md)
- [templates/requirement-card.md](../templates/requirement-card.md)

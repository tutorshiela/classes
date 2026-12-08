# Sample Requirements (fictional bakery)

**Slice: Online Ordering** · Owner: *Student A*

| ID | User story | Acceptance criteria | Priority |
| --- | --- | --- | --- |
| R1 | As a **customer**, I want to choose a cake size and flavour, so that I get what I need for my event. | **Given** I am on the order form, **when** I pick a size and a flavour, **then** the price updates and I can go to the next step. | Must |
| R2 | As a **customer**, I want to add an allergy note, so that the cake is safe to eat. | **Given** I am on the details step, **when** I type an allergy note, **then** it appears on my order summary. | Must |
| R3 | As a **customer**, I want to choose a pickup date, so that the cake is ready when I need it. | **Given** I am choosing a date, **when** I pick one less than 48 hours away, **then** I see a message explaining the minimum and I cannot continue. | Must |
| R4 | As a **customer**, I want to see an order number after I confirm, so that I can quote it if I call. | **Given** I confirm my order, **when** the order is saved, **then** I see a confirmation screen with an order number. | Should |
| R5 | As a **returning customer**, I want to repeat a previous order, so that I save time. | **Given** I have a past order, **when** I choose "Order again", **then** the form is filled in with my earlier choices. | Could |

## Non-functional requirements

| ID | Requirement |
| --- | --- |
| N1 | All text meets WCAG AA contrast (4.5:1 for normal text). |
| N2 | The order form works at 360 px wide with no sideways scrolling. |
| N3 | Every form field has a visible label and a clear error message. |

## Where the requirements came from

*(In real work, each row links to your interview notes.)*

- R2 and R3: the owner said customers often forget to mention allergies, and that a wrong pickup date was the most common problem on phone orders.

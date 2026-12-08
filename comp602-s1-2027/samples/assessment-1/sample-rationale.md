# Sample Design Rationale (fictional bakery)

**Client fit.** The bakery owner told us that phone orders for celebration cakes are the busiest and most error-prone part of her week, and that customers often forget to mention allergies. My slice, Online Ordering, moves that conversation into a short form, so the details are captured once and the owner sees them in one place. I kept the journey to four steps because she said most customers order from their phone during a break.

**Usability.** On a phone, the form shows a small number of questions at a time, with a progress label such as "Step 2 of 4" so people know how much is left. Choices use large, labelled buttons instead of dropdowns, because the owner said her older customers find dropdowns fiddly. The review screen shows the pickup date beside the total, since a wrong date was the problem she mentioned most.

**Accessibility.** Every field has a visible label above it, not only placeholder text. Error messages say what is wrong and how to fix it, for example "Choose a date at least 48 hours from now", and they use an icon as well as colour. The focus outline uses the team's dark blue, which meets the 3:1 minimum for interface components against our white background. All body text meets the 4.5:1 AA requirement listed in our shared style guide.

**Responsiveness.** On a phone, the form is a single column and the total sits in a bar fixed to the bottom of the screen. On a desktop, the form moves to the left two-thirds and the order summary becomes a side panel, so customers can see their choices while they type. Both layouts use the same components and spacing from the shared style guide, which keeps my slice consistent with my teammates' work.

**Reflection.** With more time I would test the date picker with two or three real customers, because I am not yet sure a calendar is easier than typing the date.

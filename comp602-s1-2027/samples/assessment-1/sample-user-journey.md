# Sample User Journey (fictional bakery)

**User:** Mia, a busy parent ordering a birthday cake on her phone during a work break

**Goal:** Order a cake for Saturday week

**Slice:** Online Ordering

| Step | User goal | Action | System response | Decision or problem | Error state |
| --- | --- | --- | --- | --- | --- |
| 1 | Start an order | Taps "Order a cake" on the home page | Opens step 1 of 4: size and flavour | Which size feeds her guests? | None |
| 2 | Choose a cake | Selects a size and flavour | Price updates; "Next" becomes active | Does the price fit her budget? | She taps "Next" without choosing: message says "Choose a size to continue" |
| 3 | Give details | Enters name, phone, allergy note | Shows the details on a summary panel | Does she mention her nephew's nut allergy? | Phone number is too short: message says "Enter a New Zealand phone number, for example 021 123 4567" |
| 4 | Pick a date | Chooses a pickup date | Shows the date next to the total | Is the date at least 48 hours away? | Date is too soon: message says "Choose a date at least 48 hours from now" |
| 5 | Review and confirm | Checks everything and taps "Confirm order" | Saves the order | Is everything correct? | Network fails: message says "We couldn't save your order. Your details are still here. Try again" |
| 6 | Finish | Reads the confirmation | Shows the order number and pickup details | Does she need to write down the number? | None |

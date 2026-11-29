# Elements

Each element type has one form. Pick the row, then write to it.

## At a glance

| Element | Register | Form | Length | End punctuation | Example |
|---|---|---|---|---|---|
| Field label | Name | Noun phrase | 1 to 3 words | None | Chassis number |
| Column header | Name | Noun, unit in parentheses | 1 to 2 words | None | Amount (INR) |
| Status, badge | Name | Adjective, participle or short noun | 1 to 2 words | None | Needs review |
| Button | Name | Verb, plus object when not obvious | 1 to 3 words | None | Export report |
| Link | Name | Destination or action | 1 to 4 words | None | View claim |
| Menu item | Name | Verb or verb plus object | 1 to 3 words | None, or `...` for "more input follows" | Duplicate |
| Tab, nav item | Name | Noun, plural for collections | 1 to 2 words | None | Claims |
| Page title | Name | The collection, or the record's own name | 1 to 4 words | None | Claims, or CLM-2041 |
| Section heading | Name | Noun phrase | 1 to 4 words | None | Vehicle details |
| Filter chip, segment | Name | Adjective or noun, parallel with siblings | 1 to 2 words | None | Overdue |
| Toggle, checkbox | Name | The on state | 2 to 8 words | None | Email me when assigned |
| Placeholder | Example | A realistic value in the accepted format | Short | None | DD/MM/YYYY |
| Helper text | Sentence | The requirement or the meaning | One sentence | Period | Use the number printed on the RC. |
| Tooltip | Sentence | What the name cannot say | One or two sentences | Period | Changed after the report was generated. |
| Inline message, banner | Sentence | What happened, then what to do | One or two sentences | Period | |
| Toast | Sentence fragment | Object plus past participle, optional action | 2 to 6 words | None | Claim archived. Undo |
| Empty state | Heading plus sentence plus button | See `messages.md` | | | |
| Error | Sentence | What failed, then the next step | One or two sentences | Period | |
| Confirmation | Question title, sentence body, verb buttons | See `messages.md` | | | |

## Field labels

- Name the value: "Policy number", "Insurer", "Accident date".
- Never an instruction ("Enter policy number") or a question ("Which insurer?").
- Required and optional are marked one way across the product. Mark whichever is rarer.
  "(optional)" after the label is clearer than an asterisk that needs a legend.
- Format hints go in helper text or the placeholder, not in the label: "Date of birth"
  with helper "DD/MM/YYYY", not "Date of birth (DD/MM/YYYY)". Units are the exception
  and can sit in the label: "Weight (kg)".

## Column headers

- A header can be shorter than the field label for the same value, as long as it uses a
  real word from that label. For the label "Estimated loss", the header "Loss" works when
  the table shows no other loss; "Est. loss" does not.
- The header names the value in each cell, so it is singular: "Status", "Owner", "Amount".
- Units and currency live here, once, so cells stay pure numbers.
- An action column needs no header, but it needs an accessible name ("Actions").

## Statuses

Keep one set per object, defined in one place. Typical sets:

| Object | Set |
|---|---|
| Document, report | Draft, In review, Approved, Rejected, Archived |
| Task, ticket | Open, In progress, Blocked, Done, Cancelled |
| Payment, invoice | Draft, Sent, Paid, Partially paid, Overdue, Void |
| Job, sync, import | Queued, Running, Succeeded, Failed, Cancelled |
| Field completeness | Complete, Missing, Needs review, Changed |
| Member, account | Invited, Active, Suspended, Removed |

Rules for writing a new set:

- Each state is reachable and distinguishable. Two states that are drawn the same way are
  one state.
- The words are parallel: all participles ("Approved, Rejected") or all adjectives
  ("Active, Inactive"), not a mix.
- No status is a sentence or a fragment of one. "changed since" becomes "Changed", with
  the detail in a tooltip.
- A status that needs action can say so in the word: "Needs review", "Action required".
  One such word per set, not one per state.
- Time-relative states ("Overdue", "Due soon") have their threshold written down where
  the set is defined.

## Buttons

- Verb first. "Save", "Export", "Assign", "Approve claim".
- Add the object when the screen has more than one thing it could act on.
- One primary action per view. Its label is the most specific verb on the screen.
- Destructive buttons name the object: "Delete claim", not "Delete".
- Paired buttons in a dialog: the action, then "Cancel". Never "Yes" and "No".
- Keep the label stable while the action runs: "Save" becomes "Saving..." and then the
  toast says "Changes saved". Do not swap to unrelated words.

## Links

- The text is the destination: "Billing settings", "View report", "Claim CLM-2041".
- Two links on one page never share text unless they go to the same place.
- "Learn more" always takes its subject: "Learn more about fees".

## Menu items

- Verbs, in the same form as buttons.
- A trailing `...` marks an item that opens a dialog asking for more input before
  anything happens. Use the convention everywhere or nowhere.
- Destructive items sit last, separated, and name the action as the button will.

## Tabs and navigation

- Nouns. Plural for a collection ("Claims", "Members"), singular for a single thing
  ("Overview", "Billing").
- No verbs ("Manage members" is a page action, not a tab).
- The page title matches the nav item that leads to it.

## Headings

- Page title: the collection ("Claims") or, on a record, the record's own identifier or
  name. Not "Claim details page".
- Section headings: noun phrases that group what follows. "Vehicle", "Policy", "Fees".
- No "Welcome", no "Here's your...", no colon-subtitle constructions in a work surface.

## Toggles and checkboxes

- Describe the on state, so off is its absence: "Send reminders by email".
- A toggle takes effect at once; a checkbox waits for Save. Copy should not promise
  otherwise.
- A group of checkboxes takes a heading that names the group, and each item is a short
  name.

## Placeholders

- A realistic example in the accepted format: `name@example.com`, `MH 12 AB 1234`,
  `DD/MM/YYYY`.
- Never the label repeated, never an instruction, never the only label. It disappears the
  moment someone types.

## Helper text and tooltips

- Helper text states the requirement before input: "At least 8 characters". It does not
  repeat the label.
- A tooltip adds what the name cannot: the definition, the threshold, the source of a
  number. If the tooltip only repeats the label, delete it.
- Neither holds anything needed to complete the task. Hidden content is skipped content.

## Toasts

- Object plus past participle: "Claim archived", "Invite sent to sam@example.com".
- One action at most, usually Undo.
- Errors that need reading or acting on do not go in a toast; they go beside the thing
  that failed.

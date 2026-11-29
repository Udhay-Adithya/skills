# Mechanics

## Case

- **One policy per element type,** applied to every instance. "Save changes" beside
  "Discard Changes" reads as careless even to someone who cannot say why.
- **Sentence case by default** for every name: labels, headers, buttons, tabs, headings,
  statuses. Capitalise the first word and proper nouns only.
- **Never all lowercase** for a name or a status. It reads as a note, not a state.
- **Case is written into the string,** not applied with `text-transform` or
  `.toUpperCase()`. Transforms break in several languages and cannot be reversed.
- **Identifiers keep their own case:** product names, brand names, acronyms, record IDs.

## Punctuation

- **Names take no end punctuation.** No period on a label, a button or a status.
- **Sentences take a period,** including single-sentence helper text and errors. Toast
  fragments ("Changes saved") take none.
- **No exclamation marks.** Not in success, not in errors, not in onboarding.
- **No question marks in names.** A confirmation title is the only question in a product.
- **A colon after a label** only where the platform convention requires it. Pick one and
  apply it everywhere.
- **Ampersands** only inside proper names. "Terms and conditions", not "Terms & conditions".
- **Typographic rendering** (quote style, ellipsis character, non-breaking spaces) is
  `attention-to-detail`'s.

## Abbreviations

Keep an abbreviation when either is true:

- The people using the product say it as the abbreviation: ID, PAN, GST, VIN, SKU, URL,
  API, PDF, KYC.
- It is a unit or a currency code: kg, km, INR, USD, GB.

Write it out otherwise. Truncations that only save width read as database columns:

| Avoid | Write |
|---|---|
| Est. loss | Estimated loss |
| Chassis No. | Chassis number |
| Qty | Quantity |
| Amt | Amount |
| Desc | Description |
| Addr | Address |
| Dept | Department |
| Mgr | Manager |

When a column truly cannot fit the full word, shorten the word to a shorter real word
("Loss" for "Estimated loss" when no other loss is shown), not to a truncation.

## Numbers, dates and units

- Format through the platform's locale APIs (`Intl.NumberFormat`, `Intl.DateTimeFormat`,
  `intl` in Flutter), never by string building.
- One date format per context, across the product. Tables use a compact absolute date
  ("12 Mar 2026"); activity feeds use relative time for the last week.
- Currency in the header for tables, with the symbol or code in single values elsewhere.
- Large numbers grouped by the locale's rules. Do not round a measured figure for
  effect: "81%" stays "81%", not "over 80%".
- A number with a method states it: "81% of 64 fields, checked by hand".

## Plurals and placeholders

- **Build strings whole.** `"You have " + n + " claims"` cannot be translated, because
  word order changes per language. Write one message with a placeholder.
- **Use the locale's plural rules,** not `n === 1 ? "" : "s"`. Several languages have more
  than two plural forms.

```json
{
  "claimsSelected": "{count, plural, =0 {No claims selected} one {# claim selected} other {# claims selected}}"
}
```

- **Placeholders carry their meaning in the key and a translator note,** not just `{0}`.
- **Never concatenate a sentence around a variable** with separate translated fragments.

## Strings that translate

- Leave room: German and Finnish run 30 to 40% longer than English, and short labels can
  double. Layout room is `design-engineering`'s; the copy's job is to avoid idioms and
  wordplay that cannot be translated.
- No gendered pronouns for unknown people: "the assignee", or the person's name.
- Match the input: "select" works for touch and pointer; "click" and "tap" only where the
  device is known.

## Vocabulary list format

Keep the project's list in its design or content guide, so the next screen uses it:

| Object or action | Use | Not |
|---|---|---|
| The unit of work | Claim | Case, ticket, file |
| Removing from view | Archive | Close, hide, move to storage |
| Permanent removal | Delete | Remove, erase, destroy |
| The person doing the work | Surveyor | User, agent, resource |

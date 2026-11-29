# Audit

## Finding copy in code

Search the locale files and the components. These patterns surface most problems; each
hit still needs reading in context.

| Looking for | Search | Fix |
|---|---|---|
| Questions as labels | `label=["'][^"']*\?["']` | Name the value |
| Instructions as labels | `label=["'](Enter\|Select\|Choose\|Type) ` | Name the value; the input already asks |
| Pronouns in names | `label=["'](Your\|My) ` and the same in headers and tabs | Drop the possessive |
| Truncated abbreviations | `["'][^"']*\b(Est\|No\|Qty\|Amt\|Desc\|Addr\|Dept)\.` | Write the word |
| Lowercase statuses | the status map or enum: values starting `[a-z]` | Sentence case, from the closed set |
| Fragments as statuses | status values containing `,` or ending in `since`, `by`, `for` | One state, detail in a tooltip |
| Exclamation marks | `!["'\`]` in string literals and locale values | Remove |
| Filler apologies | `[Oo]ops\|[Ww]hoops\|[Uu]h oh\|[Ss]omething went wrong` | What failed and what to do |
| Redundant success | `[Ss]uccessfully` | Object plus past participle |
| Routine please | `[Pp]lease ` | Cut it, except where asking a real favour |
| Bare dialog buttons | `>(OK\|Ok\|Yes\|No\|Submit)<` and the same as string values | Verb plus object |
| Vague confirmations | `[Aa]re you sure` | Name the action and the object |
| Vague links | `[Cc]lick here\|>here<\|>Learn more<` | Name the destination |
| Hype in the product | `seamless\|effortless\|powerful\|supercharge\|unlock\|empower\|magic\|elevate\|streamline` | Cut, or replace with what it does |
| Minimisers | `\b(simply\|just\|easily)\b` in sentences | Cut |
| Raw server text | `error.message`, `err.detail`, `response.data.message` rendered directly | Map to written copy in one place |
| Machine values | formatters that can return `null`, `undefined`, `NaN`, `Invalid Date`; enums rendered with `{status}` | Format, or show the empty marker |
| Concatenated sentences | `" \+ \|\+ "` around translated strings; template literals holding a sentence fragment | One message with placeholders |
| Hand-rolled plurals | `=== 1 ?` near a string | Locale plural rules |
| Case by transform | `uppercase`, `capitalize`, `text-transform`, `.toUpperCase()` on copy | Write the case into the string |

## Do not flag

Some strings look wrong against the rules and are right:

- **Domain abbreviations** the users say aloud: PAN, GST, VIN, KYC, SLA, RC.
- **Established product terms,** even odd ones, once the product and its users share
  them. Renaming one is a product decision, not a copy fix; raise it instead.
- **Legal, regulatory and contractual wording.** It is precise for a reason. Flag only
  real errors.
- **Quoted or user-authored content:** names, notes, comments, uploaded file names.
- **Brand and product names** in their own case, including lowercase brands.
- **Ownership names where ownership is the point:** "Assigned to me", "My drafts" beside
  "All drafts".
- **Data fields shown verbatim** because the user must match them to a paper document:
  the label on the document is the label on the screen.
- **A deliberate warmer tone** in onboarding and first-run empty states, as long as it
  stays specific and has no hype.

## Preflight

Before handing copy over, check every item. Report any that could not be checked.

**Registers**

- Every label, header, status, button, tab and heading is a name: no sentence, no question,
  no pronoun, no end punctuation.
- Every message is a sentence that says what happened and what to do.

**Vocabulary**

- Every noun and verb matches the project's vocabulary list. No new synonym for an existing
  thing.
- The button verb matches the result message and the status it produces.

**Statuses**

- Every status comes from its defined set, in sentence case, one or two words, and is
  never shown by colour alone.

**Truth**

- Nothing describes behaviour the code does not have. Checked against the handler, not the
  ticket.
- No invented number, duration or guarantee. Missing facts are marked gaps, not guesses.
- Every fact, name, number, date and scope word ("only", "all", "never", "automatically")
  from the original survived the edit, unless it was wrong.

**States**

- Every error has a next step and sits beside what failed.
- Empty, filtered-empty and failed-to-load have different copy.
- No machine value can reach the screen.

**Mechanics**

- One case policy per element type across the whole screen.
- No exclamation marks, no "Oops", no "successfully", no hype words.
- Strings are whole, with placeholders and locale plurals.

**Edits**

- Every change names the rule it fixes. Changes that only reflect taste are put back.

---
name: ui-copy
description: >-
  Write and review the words inside a product interface: field labels, column headers,
  status badges, buttons, menus, tabs, headings, helper text, tooltips, toasts, empty
  states, errors and confirmation dialogs. Built for professional work tools such as
  dashboards, admin panels, workspaces and B2B apps, where text is scanned all day rather
  than read once. Keeps names terse and sentences plain, keeps marketing voice out of the
  product, and never describes behaviour the product does not have. Use when writing or
  renaming any user-facing string, reviewing copy in a diff, settling terminology, or when
  an interface reads as chatty, salesy, inconsistent or generated. Triggers on copy,
  microcopy, UX writing, content design, wording, label, column header, status, badge,
  button text, CTA, error message, empty state, toast, tooltip, placeholder, helper text,
  confirmation dialog, terminology, rename, tone, voice.
---

# UI copy

The words in an interface are part of its structure. A label is a name, a status is a
state, a button is a verb, and a message is a sentence that says what happened and what to
do next. Most bad interface copy comes from mixing those up: a sentence where a name
belongs, a mood where a state belongs.

This skill is for products people work in. A work tool is scanned hundreds of times a day
by someone who already knows the domain. Personality there comes from consistency and
precision, not from voice. The landing page can be warm and clever; the claims table
cannot.

## 1. Read the project first

Never write copy for a screen without knowing what the rest of the product already says.

1. **Find where strings live.** The translation call (`t(`, `i18n.`, `$t(`,
   `<FormattedMessage`, `AppLocalizations.of`, `S.of`), the locale files it reads
   (`locales/**/*.json`, `*.arb`, `*.po`, `*.strings`), and any copy coming from the API
   or a CMS.
2. **Build the vocabulary.** List the noun used for each object and the verb used for each
   action. "Claim" or "case", "Delete" or "Remove", "Archive" or "Close". New copy uses the
   words on that list.
3. **Note the case policy** per element type, and any content or voice guide in the repo
   (`DESIGN.md`, `CONTENT.md`, a style section in `CONTRIBUTING.md`).
4. **Learn the domain words.** The words the people using the product say out loud beat
   the words in the schema. Where the two differ, the column keeps its name and the label
   changes.
5. **Check what the product actually does** before writing about it. Read the handler, not
   the ticket.

Where a project guide contradicts this skill, follow the guide and say so, unless the
guide asks for marketing voice inside the work surface. That one is worth raising, because
it is the most common reason a product reads as unprofessional.

## 2. Two registers: names and sentences

Every string is one or the other. Decide which before writing a word.

| Register | Elements | Form |
|---|---|---|
| **Names** | Field labels, column headers, statuses and badges, buttons, links, menu items, tabs, navigation, page and section headings, filter chips, toggle labels | A noun phrase or a verb phrase. One to three words. Sentence case. No pronouns, no articles, no end punctuation, never a question |
| **Sentences** | Helper text, tooltips, inline messages, banners, toasts, empty states, errors, confirmation bodies | Plain, complete sentences. "You" is allowed. Short. What happened first, then what to do |

The failure this skill exists to catch is a sentence written into a name slot:

| Reads as conversation | Reads as a product |
|---|---|
| How it reached you | Source |
| Your fee | Fee |
| Date of the accident | Accident date |
| needed, still empty | Missing |
| changed since | Changed |
| worth checking | Needs review |
| What's the vehicle number? | Vehicle number |
| Let's get started! | Create claim |

The right column is not colder. It is faster to scan, it fits in a dense table, it lines
up across rows, and it translates.

## 3. Names

**A label is the name of the value, not a question about it.** "Vehicle number", not "What
is the vehicle number?" and not "Enter vehicle number". The input already says enter.

**No pronouns or possessives in a name.** "Fee", not "Your fee". "Settings", not "My
settings". Everything on the screen is already the viewer's. The exception is where
ownership is the point, as in "Assigned to me" against "All claims".

**Write the word out.** "Estimated loss", not "Est. Loss". "Chassis number", not "Chassis
No.". Abbreviations stay only when the users say them as abbreviations (ID, PAN, GST, VIN,
SKU, URL) or when they are units. `references/mechanics.md` has the full policy.

**Units go in the header, not the cell.** "Amount (INR)", "Weight (kg)". The cells hold
numbers only, right-aligned, in tabular figures.

**One thing, one name, everywhere.** If the menu says Archive, the toast says archived and
the filter says Archived. A synonym on another screen reads as a different feature.

**Sentence case for every name** unless the project has a different policy for that
element type. Proper nouns and product names keep their own case.

## 4. Statuses

A status is a state, picked from a closed set, and drawn the same way on every row.

- **One or two words.** An adjective, a participle or a short noun: "Draft", "Open", "In
  review", "Needs review", "Approved", "Overdue", "Missing", "Failed".
- **Defined once.** The set lives in one map or enum, every surface reads from it, and
  nothing invents a status inline.
- **Parallel within a set.** All participles, or all adjectives. "Pending, Approved,
  Rejected", not "Pending, Approve, Has been rejected".
- **Complete on its own.** "Changed" or "Out of date", never "changed since". A status is
  read alone in a column; it cannot lean on a sentence elsewhere.
- **No commas, no punctuation, no lowercase start.** "Needed, still empty" is two states
  and a mood.
- **Never colour alone.** Each status carries its word, and the colour or icon is a second
  cue.
- **Explain it once, nearby.** Where a status needs more than its name, the detail goes in
  a tooltip or the detail view: "Changed since the report was generated on 12 Mar".

Typical sets are in `references/elements.md`.

## 5. Actions

**A button starts with a verb and names its object** when the object is not obvious:
"Save", "Export report", "Delete claim", "Invite member". Never "OK", "Yes", "Submit",
"Go" or "Let's go".

**The button matches the result.** "Archive claim" produces "Claim archived". "Send
invite" produces "Invite sent". The same verb, so the person knows it worked.

**A dialog's buttons answer its title.** Title "Delete 3 claims?", buttons "Delete
claims" and "Cancel". The dialog can be answered without reading the body.

**A link names its destination** and makes sense out of context: "View claim", "Billing
settings", never "Click here" or a bare "Learn more".

**A toggle is named for its on state.** "Email me when a claim is assigned", so off is
obvious. Never "Disable", "Don't" or "Hide" as the first word.

## 6. Sentences

**Say what happened, then what to do, and name the thing.** "Couldn't save the claim.
Check your connection and try again." Not "Something went wrong".

**Plain words a tired reader gets on the first pass.** No idioms, no jokes, no puns. They
do not survive translation, and the fortieth time they are not funny.

**"You" for the reader, never "the user".** Avoid "we" in errors: it reads as deflection
and says nothing about what to do.

**No exclamation marks, no "Oops", no "successfully", no "please" in routine
instructions.** "Changes saved" is the whole message.

**Errors sit beside what failed,** in the vocabulary of the person reading. A raw server
string, a stack trace, an exception name or an HTTP status never reaches the page.

**Empty states point forward.** What this place holds, and the one action that fills it.
"Nothing yet" and "nothing matches your filters" are different problems with different
fixes, and get different copy.

Patterns and templates for every message type are in `references/messages.md`.

## 7. Values

What sits where a number or a value goes is copy too.

- **Loading is a skeleton,** not a dash, an ellipsis or "Loading..." on the baseline. A
  character there reads as a value.
- **Empty is one marker,** defined once for the project and muted. Where the absence means
  something, say it: "Not set", "None", "Not assigned".
- **Zero is "0",** not empty and not "None".
- **Never render a machine value.** `null`, `undefined`, `NaN`, `Invalid Date`, `[object
  Object]`, `0001-01-01`, a raw enum (`IN_REVIEW`) or a raw ID where a name belongs.
- **Truncated text stays reachable** through a tooltip, a title or the detail view.

## 8. Never invent

Copy describes only what the product does, and only what the copy writer can verify.

- **No behaviour the code does not have.** "We'll email you when it's ready" is a promise;
  check that the email is sent.
- **No invented numbers, durations or guarantees.** "Takes a few seconds", "99% accurate",
  "Instant" need a source. Without one, cut them.
- **When a fact is missing, leave a marked gap** such as `[refund window needed]` and ask,
  rather than writing something plausible.
- **Scope words are claims.** "All", "only", "never", "always", "every", "automatically"
  each assert behaviour. Keep them when they are true, and do not drop them while
  shortening a string.

## 9. Keep marketing out of the work surface

The product is not the landing page. These belong to promotion and read as filler, or as
generated text, once someone is inside the tool:

- Hype words: seamless, effortless, powerful, robust, intuitive, magic, supercharge,
  unlock, empower, elevate, streamline, game-changing, next-level.
- Minimisers: simply, just, easily, quickly. If it is simple, the reader can tell.
- Greetings and cheer: "Welcome back!", "Great job!", "You're all set!", "Hooray",
  decorative emoji.
- Mascot voice: first-person product ("I've saved your changes"), questions to the reader
  in labels, playful status names.

Onboarding and a first empty state may be warmer than a table. Even there, warmth means
being helpful and specific, not being excited.

## 10. Editing existing copy

When reviewing or editing, every change needs a rule it fixes: a sentence in a name slot,
a second name for one thing, a missing next step, an invented claim, a case mismatch, a
machine value on screen, a marketing word in the product. "I would have phrased it
differently" is not a finding. On a second pass, put back any change that cannot name its
rule.

Some things look wrong and are not. `references/audit.md` lists them: domain acronyms,
established product terms, legal and regulated wording, quoted user content, brand names.

## 11. Before delivering

Run the preflight in `references/audit.md`: every name is a name, every status is in the
set, every error has a next step, every fact survived, nothing describes behaviour that
does not exist, and the case policy holds across the screen.

## Review output

State the scope, where the strings were found, the vocabulary list, the case policy found,
and anything not inspected (server or CMS strings that could not be seen are `Not
verified`).

| Severity | Location | Before | After | Rule |
|---|---|---|---|---|

- `Location` is `path/to/file:line`, or the screen and component.
- One row per root cause, listing every location it appears in.
- `Rule` names the section of this skill the string breaks and the effect on the reader.

**Severity.** `HIGH` misleads or strands someone: an error with no way forward, a
destructive action with neither undo nor confirmation, copy that promises behaviour the
product does not have, a machine value on screen. `MEDIUM` breaks the registers or the
vocabulary: a sentence as a label, a status outside the set, two names for one thing,
marketing voice in the product, mixed case within an element type. `LOW` is isolated
polish.

End with `Block` while any `HIGH` stands, otherwise `Approve` with the rest left as work
to do. With nothing to report, say "No copy findings" and list what was checked.

## References

| File | Holds |
|---|---|
| `references/elements.md` | Every element type: form, length, case, punctuation and examples, plus typical status sets |
| `references/messages.md` | Errors, validation, permissions, unavailable states, confirmations and undo, progress and result messages, empty states |
| `references/mechanics.md` | Case policy, punctuation, abbreviations, numbers and dates, plurals and placeholders, strings that translate |
| `references/audit.md` | Search patterns for finding bad copy in code, what not to flag, and the preflight |

How copy renders (truncation, `text-transform`, typographic punctuation, tabular figures)
belongs to `attention-to-detail`. Where copy sits and what states a screen has belongs to
`design-engineering`.

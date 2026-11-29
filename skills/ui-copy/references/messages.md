# Messages

Every message answers two questions in order: what happened, and what can be done now.

## Errors

| Part | Holds | Example |
|---|---|---|
| What failed | The action and the object, in the reader's words | Couldn't save the claim. |
| Why, if known and useful | The cause the reader can act on | The policy number is already on another claim. |
| What to do | One concrete next step, as a control where possible | Open CLM-2041 or use a different number. |

Rewrites:

| Before | After |
|---|---|
| Something went wrong. | Couldn't load claims. Try again. |
| Oops! An error occurred. | Couldn't send the invite. Check the email address and try again. |
| Error 500 | Couldn't save. Try again, and if it keeps happening, contact support with code 500. |
| Invalid input | Enter a date as DD/MM/YYYY. |
| Password too short | Use at least 8 characters. |
| You do not have permission to perform this action. | Only admins can delete claims. Ask an admin to do it. |
| Unable to process request | Couldn't generate the report because 3 fields are missing. Fill them in and generate again. |

Rules:

- **Beside what failed.** A field error under its field, a panel error inside its panel.
  One failing request on a dashboard leaves the other panels working.
- **No blame.** "Enter a valid email address", not "You entered an invalid email address".
- **Positive phrasing.** "Use at least 8 characters", not "Don't use fewer than 8".
- **Known rules are shown before input,** as helper text, not discovered as errors.
- **Retry is a control,** not an instruction to reload the page.
- **Codes go last,** as something to quote to support, never as the message.
- **Server errors are mapped,** in one place, to written copy. A raw backend string never
  reaches the page. Unknown errors fall back to the action that failed: "Couldn't save
  the claim. Try again."
- **The same error firing over and over** is a design problem. Fix the interaction so it
  cannot happen.

## Validation

- Validate on blur or on submit, not on every keystroke while the person is still typing.
- Name the field and the fix: "Enter a 17-character VIN". Not "This field is invalid".
- On submit with several errors, show a summary at the top that links to each field, and
  keep each message beside its field.

## Permissions and unavailable states

- Say why, and who or what unlocks it: "Only admins can change billing. Ask an admin."
- For plan limits: "Exports are on the Pro plan." with an action to upgrade, if the
  person can.
- A disabled control with no explanation is a dead end. Put the reason beside it or in a
  tooltip that keyboard users can reach.

## Progress and results

| State | Pattern | Example |
|---|---|---|
| In progress | Verb in -ing plus object | Saving changes... |
| Done | Object plus past participle | Changes saved |
| Failed | What did not happen, then the next step | Changes not saved. Try again. |
| Partial | Counts for both outcomes, and a way to handle the rest | 9 of 12 files uploaded. Retry 3 failed |
| Queued | What will happen and how the person will know | Report queued. It will appear in Reports when ready. |

- Keep in-progress and done strings parallel: "Saving changes..." resolves to "Changes
  saved".
- Never "successfully". The past participle already says it worked.
- The last row is a promise. Write it only if the product does what it says.

## Destructive actions: undo or confirm

**Prefer undo** when the action is reversible and frequent: archive, move, remove from a
list, delete into a trash. Act at once and offer Undo in the toast: "Claim archived.
Undo".

**Confirm first** when the action cannot be reversed, affects other people, or destroys
many things at once.

| Part | Rule | Example |
|---|---|---|
| Title | A question naming the action and the object | Delete 3 claims? |
| Body | What is lost, with counts, and whether it can be recovered | Their documents, photos and reports will be deleted. This can't be undone. |
| Buttons | The action, then Cancel | Delete claims, Cancel |
| High stakes | Type the object's name to enable the button | Type CLM-2041 to confirm |

- Never "Are you sure?" as a title.
- The destructive button is never the default focus.

## Empty states

Three different situations, three different messages:

| Situation | Heading | Body | Action |
|---|---|---|---|
| Nothing yet | No claims yet | Claims you create or are assigned appear here. | Create claim |
| Nothing matches | No claims match these filters | | Clear filters |
| Nothing left | All claims reviewed | New claims appear here when they arrive. | None, or View reviewed |

- The heading is a noun phrase, not a cheer.
- One sentence on what this place is for, only if it is not obvious.
- One action, as a real control.
- Never park something needed later in an empty state; it disappears once content exists.
- A failed load is an error, not an empty state. "No claims" over a failed request is a
  lie.

## Notifications and activity

- Lead with the actor and the action: "Priya assigned CLM-2041 to you".
- Use the object's real name or identifier, never "an item".
- Time is relative for recent events ("5 min ago") with the absolute time on hover, and
  absolute beyond a week.

## Onboarding and first run

- Warmer is allowed, excited is not. Helpful and specific beats friendly.
- One concept per step, with the action that teaches it.
- Skippable, and never the only place information lives.

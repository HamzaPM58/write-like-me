# Voice profile format

The profile has three sections: **shared**, **formal** and **casual**. In a file, they're three headings in one document. In Claude's memory, they're three separate topics with the same names, so each one can be loaded and updated by itself.

Each section has the same parts:

- **Rules:** patterns confirmed at least twice (or stated directly by the user). Write each one as a short instruction you could follow while writing, with the evidence count in brackets.
- **Examples:** up to 3 short before → after pairs from their real edits or samples. Keep them to a sentence or two.
- **Watching:** patterns seen once. These aren't applied yet.

Write rules about *how they write*, specific enough to act on:

| Too vague | Useful |
| --- | --- |
| Writes casually | Opens texts with no greeting, straight into the point |
| Is direct | Asks for the thing in the first sentence; context comes after |
| Doesn't like fluff | Cuts "I hope this finds you well", "just wanted to", "please don't hesitate to" |
| Uses short sentences | Keeps most sentences under ~15 words; one idea per sentence |

## Template

```markdown
# Voice profile

Last updated: YYYY-MM-DD

## Shared (applies everywhere)

### Rules
- ...

### Watching
- ...

## Formal (work emails, LinkedIn, cover letters, anything to people they don't know well)

### Rules
- ...

### Examples
- Before: "..." → After: "..."

### Watching
- ...

## Casual (friends, family, close coworkers, texts, DMs)

### Rules
- ...

### Examples
- Before: "..." → After: "..."

### Watching
- ...
```

## Example of a profile after a few weeks

```markdown
# Voice profile

Last updated: 2026-12-12

## Shared (applies everywhere)

### Rules
- Never uses em dashes; uses a period or a comma instead. [user said so]
- Short paragraphs: 1–3 sentences. [5×]
- Writes "ok", never "okay". [3×]

### Watching
- Might prefer "thanks" over "thank you" outside very formal notes. [1×]

## Formal

### Rules
- Opens with the point or the ask; no warm-up line. Cuts "I hope this email finds you well". [4×]
- Swaps stiff connectors for plain ones: "Additionally" → "Also", "However" → "But" at sentence start. [3×]
- Signs off "Best," and their first name; never "Kind regards" or "Sincerely". [3×]
- Polite but not apologetic: removes "sorry to bother you" and "just". [2×]

### Examples
- Before: "I wanted to reach out regarding the proposal we discussed." → After: "Following up on the proposal from Tuesday."
- Before: "Please don't hesitate to let me know if you have any questions." → After: "Happy to answer any questions."

### Watching
- May like a one-line bolded summary at the top of longer emails. [1×]

## Casual

### Rules
- Uses "you know what I mean" or "you know?" to close a thought, about once per message at most. [3×]
- Lowercase start is fine; drops greetings. [3×]
- Says "sorry" as a softener, not an apology ("sorry, quick question"). [2×]

### Examples
- Before: "Would you like to get dinner on Friday?" → After: "dinner friday? that new place by the office maybe"

### Watching
- Uses "lol" at the end of a sentence instead of an emoji. [1×]
```

Notice the profile never copies "you know what I mean" into the formal section, and it holds back the "lol" rule until it shows up a second time.

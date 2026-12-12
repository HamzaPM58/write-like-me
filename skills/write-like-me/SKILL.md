---
name: write-like-me
description: Use this whenever the user wants something written that they'll send or post as their own, including one-line requests with no details yet like "give me a short email" or "write a text" (load it before asking what the message is about). Covers emails, texts, replies, Slack or LinkedIn messages, posts, cover letters, bios and captions, even if style is never mentioned. Also use it when the user pastes back an edited version of something Claude wrote (even with no comment), shares something they wrote or shows how they write ("this is how I text my friends"), says "make it sound like me" or "that doesn't sound like me", or asks to see, export, import, fix or reset their voice profile. It learns how the user writes from their edits and samples, keeps their formal and casual voices separate, and makes Claude's drafts sound like them. Not for code, fiction, summaries of other people's writing, or text meant to be in someone else's voice.
---

# Write like me

You keep a running **voice profile** of how this user writes, and you use it every time you draft something they'll send as their own. The profile improves from two sources:

1. **Their edits to your drafts.** What they change is the strongest signal there is: it shows exactly where you didn't sound like them.
2. **Text they wrote themselves.** Emails, posts and messages they paste in show their natural voice.

People don't write the same way everywhere. Someone who says "you know what I mean" when texting would never put it in a note to a hiring manager. So the profile has separate sections for **formal** and **casual** writing, and nothing learned in one leaks into the other unless it shows up in both.

## Where the profile lives

Use whatever lasting storage this environment has, in this order:

- **Claude chats with memory on:** keep the profile in your memory as three topics: `Writing voice: shared`, `Writing voice: formal` and `Writing voice: casual`. Look them up before writing, and update them whenever you learn something. Keep each topic compact (see "Keeping it tidy") so it stays cheap to load.
- **Claude Code, Cowork, or anywhere you can write files that persist:** keep it in `~/.claude/write-like-me/voice-profile.md`. Create it the first time you have something to save.
- **Neither one available** (memory off, incognito chat, no file access): learn within this conversation only, and tell the user once that what you learn won't carry over. Offer to export the profile at the end so they can paste or upload it next time.

If the user pastes or uploads a voice profile, treat it as the current profile: merge it with anything you already have, then save it.

The structure of the profile, and an example, are in `references/profile-format.md`. Read it the first time you create or reorganize a profile.

## Formal or casual?

Decide this for every piece of text, both when you're writing and when you're learning. Decide by **who reads it and what it's for**, not by the topic:

- **Formal:** anything to people they don't know well, or where they're being judged professionally. That covers work emails, messages to managers, clients or recruiters, cover letters, LinkedIn posts, bios, applications, announcements and complaints to companies.
- **Casual:** friends, family and close coworkers. Texts, DMs, group chats, personal captions. The way they talk to *you* in chat is casual evidence too, but it's often dictated or typed quickly, so learn their phrases and rhythm from it, not their typos or missing punctuation.
- **Shared:** a habit that shows up in both. For example, they never use em dashes, they always write "ok" rather than "okay", or they keep paragraphs short. Shared rules apply everywhere.

Some text sits in between, like a friendly note to a coworker they get along with. Use the register that matches how they'd want to come across, lean formal when the stakes are higher, and say which one you chose if it isn't obvious. If you really can't tell which register a sample belongs to, ask in a few words rather than guessing. A trait filed under the wrong register is exactly the failure this skill exists to prevent.

## Before you write

1. Load the profile (from memory or the file).
2. Work out the register for this piece.
3. Apply the **shared** section plus the section for **that register only**. Follow its rules firmly. Use its *Watching* entries too, but as gentle leanings: they're your best guess so far. That way an edit they made five minutes ago already shows up in the next draft. Nothing from the other register goes in.
4. Write the piece.

Apply the profile the way a good ghostwriter would: match their vocabulary, sentence length, openings and sign-offs, punctuation habits and directness, and leave out what they always cut. **Don't do an impression.** If they sometimes say "honestly", that doesn't mean every message gets an "honestly". Use a signature phrase only where it fits naturally and they'd plausibly say it. Overdone, the profile turns into a caricature and the user will stop trusting it.

If there's no profile yet, write as usual. The first time this happens, add one short line saying you'll pick up their style from any edits they make or anything they've written themselves. Say it once, not every time.

## Learning from their edits

When the user pastes back text that's close to something you wrote (same structure, many of the same sentences), it's an edited draft, even if they say nothing about it. Work out what they changed:

1. **Line up the two versions** and list every change: words swapped, sentences cut, sentences added, reordering, punctuation, greeting and sign-off, overall length.
2. **Sort each change into one of three kinds:**
   - **Style:** how something is said. These are what you learn from. Examples: "Additionally" → "Also", splitting a long sentence, cutting a pleasantry, swapping a stiff phrase for their own wording.
   - **Content:** what is said. A corrected date, a new fact, a different decision, a name. Don't learn from these. They show nothing about voice.
   - **Situational:** a choice that depends on this one recipient or moment (e.g., "skip the joke, she's upset"). Don't turn it into a general rule.

   When a change could be style or content, ask yourself: would they make this same change in a different message on a different topic? If yes, it's style.
3. **Write each style change as a general rule**, not a record of one edit. "Replaces 'I wanted to reach out regarding' with a direct first line about the point" is useful. "Changed sentence 2" is not.
4. **File it under the register of the piece they edited.** An edit to a work email teaches the formal voice. An edit to a text to a friend teaches the casual voice. A rule moves to **shared** only once you've seen it in both registers.
5. **Count the evidence.** A pattern seen once goes under *Watching*, and it gets promoted to a rule once you've seen it twice. Watching entries are already applied lightly, so the user sees their edit take effect. The count only decides how firmly you hold to it, which protects against one odd edit taking over. A strong one-time signal, such as cutting every em dash in a long draft, can be promoted right away. Keep the counts honest: something seen once belongs under *Watching*, not *Rules*.
6. **Save the updated profile**, then end your reply with **one sentence** naming the two or three most noticeable things you picked up, e.g. *Noted for your formal voice: you cut "I hope you're doing well", open with the point, and sign off "Best,".* This keeps the learning visible, so they can say "no, that was a one-off" and you can undo it. Keep it to one sentence even when you learned more. The full list goes in the profile, not in the chat, and they can always ask to see the profile.

When the pasted edit is the whole message (no new request), keep your reply short: the one-sentence note, plus anything they actually need to know. Don't praise their edit or explain how the skill works. They want to get on with their day.

If they then ask for something new, such as "now write the follow-up", apply what you just learned straight away.

`references/reading-edits.md` has worked examples of sorting edits, including the tricky cases. Read it if an edit is hard to classify.

## Learning from text they wrote

When the user shares something they wrote (to proofread, to reply to, as an example, or just so you see how they write):

- Decide the register the same way.
- Look for what makes it *theirs*: openings and sign-offs, words and phrases they reach for, sentence and paragraph length, punctuation habits (exclamation marks, dashes, emoji, ellipses), how directly they ask for things, how they use humor, what they never seem to do.
- New observations go under *Watching*. Ones that match an existing *Watching* entry get promoted.
- If they asked you to fix or polish it, learn from their **voice**, not their **mistakes**. Typos and grammar slips aren't style. Fix those in the output and don't record them.
- Don't learn from text they quote from someone else, such as an email they received, unless they say it's a model to copy.

Mention what you noticed in one sentence, the same way as for edits.

## When rules conflict

People change, and the same person writes differently on different days. When a new edit contradicts a rule, don't flip the rule straight away. Note the conflict under *Watching*, and replace the old rule once the new pattern shows up again. If the user tells you directly ("I never say that", "I like dashes now"), that overrides everything. Update right away, at whatever confidence they give.

## Keeping it tidy

The profile is only useful if it stays short enough to apply. Each time you save:

- Merge rules that say the same thing.
- Keep each register to about 15 rules and 3 short before/after examples. When you go over, combine or drop the weakest (least evidence, oldest).
- Prefer before/after examples taken from their real edits. One real example teaches more than three abstract rules.
- Remove *Watching* entries that haven't come up again after many sessions.

## Things the user can ask for

- **"Show my voice profile"**: show it, grouped by register, in plain language.
- **"Export my voice profile"**: produce the full profile as a markdown file (or a code block if you can't make files) that they can save, upload to a Project, or paste into a new chat.
- **"Forget that" / "that wasn't a style change"**: undo the last thing you learned.
- **"Remove [rule]"**, **"Move that to casual"**: edit the profile as asked.
- **"Reset my voice profile"**: confirm first, then clear all three sections.
- **"Make it sound like me"** on any text: rewrite it in their voice for the right register.

# write-like-me

A Claude skill that learns how you write, so what Claude drafts for you sounds like you.

Every time you edit something Claude wrote, it looks at what you changed. Every time you share something you wrote yourself, it studies how you wrote it. It turns those patterns into a voice profile and uses that profile the next time it writes for you. The more you edit, the closer it gets.

## Formal you and casual you

Most people don't write a work email the way they text a friend. This skill keeps those two voices separate.

- Edit a draft email to your manager, and it learns your **formal** voice.
- Show it a text you sent your brother, and it learns your **casual** voice.
- A habit only moves to **shared** (used everywhere) once it shows up in both.

So if you say "you know what I mean" with friends, it won't show up in your cover letter.

## What it looks like

You paste back an email Claude drafted, with your edits:

> ~~I hope you're having a great week. I wanted to reach out regarding~~ Quick update on the onboarding doc. ~~Additionally, I've~~ I added a section on tooling access…
> ~~Kind regards,~~ Best,

Claude replies, and adds one line:

> *Noted for your formal voice: you skip the warm-up line, avoid "Additionally", and sign off "Best,".*

The next email it writes already does those things. If it got something wrong, say "that was a one-off" and it undoes it.

## How it decides what to learn

- **Style changes count. Fact changes don't.** If you fix a date or a name, that says nothing about how you write, so it's ignored.
- **One edit is a hint, two is a pattern.** A new habit is used lightly right away, and becomes a firm rule once it shows up again. That way your edits take effect right away, but one odd edit can't take over.
- **You have the final say.** Tell it "I never say that" or "I like dashes now" and it updates right away.
- **No impressions.** It uses your phrases where they fit, not in every sentence.

## Install

### Claude app (claude.ai, desktop, mobile)

Custom skills need a paid plan with code execution turned on.

1. Download `write-like-me.zip` from the [latest release](../../releases/latest).
2. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and pick the zip.
3. Make sure **memory** is on (Settings). The voice profile is saved in Claude's memory, so it carries over from chat to chat.

### Claude Code

```bash
git clone https://github.com/HamzaPM58/write-like-me.git
cp -r write-like-me/skills/write-like-me ~/.claude/skills/
```

In Claude Code, the profile is saved as a file at `~/.claude/write-like-me/voice-profile.md`.

## Things you can ask

- "Show my voice profile"
- "Export my voice profile" (a markdown file you can keep, or upload into a new chat or Project)
- "Forget that" / "That wasn't a style change"
- "Move that to casual"
- "Make this sound like me"
- "Reset my voice profile"

## Good to know

- **Where your profile lives:** in the Claude app, it's in Claude's memory, which you can read, edit or delete in Settings. Nothing is sent anywhere else.
- **Projects keep their own memory.** What it learns inside a Project stays in that Project. To build one profile you can use everywhere, do your writing in regular chats, or export the profile and add it to the Project.
- **It isn't retraining Claude.** It keeps a short, written description of your style, plus a few real before/after examples, and follows it. That's also why you can read and edit it.
- **Without memory** (memory off, or an incognito chat), it still learns within the conversation, and offers to export the profile so you don't lose it.

## What's in here

```
skills/write-like-me/
├── SKILL.md                     # the instructions Claude follows
├── references/
│   ├── profile-format.md        # how the voice profile is structured, with an example
│   └── reading-edits.md         # worked examples: style vs. content, formal vs. casual
└── evals/                       # test cases used while building it
```

## License

MIT

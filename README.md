# Free Claude Skills from Ryan's App List

Ready-to-use skills for Claude, made without writing any code. These are the three skills from the Ryan's App List video about Claude Skills on YouTube.

## What's inside

| Skill | What it does | Download |
|---|---|---|
| ai-news-brief | Finds the top AI news stories of the last 48 hours, checks the dates, and makes a page that reads you a 2-minute summary (needs web search on) | [zip](zips/ai-news-brief.zip) |
| brief-builder | Before a big job, asks you the right questions one by one, then writes a full brief and starts the work | [zip](zips/brief-builder.zip) |
| sound-like-me | Learns your writing style from 3 to 5 of your own texts, then writes (or fixes AI-sounding text) the way you write | [zip](zips/sound-like-me.zip) |

## How to add a skill to Claude

1. Click the skill's **zip** link above, then click **Download** (the button with the arrow).
2. In Claude, open **Settings → Capabilities** and turn on **Code execution and file creation**.
3. In the sidebar, open **Explore → Plugins**, click **Add → Upload plugin**, and drop in the zip file. Click **Upload**.
4. Start a **new chat**. Type `/` and pick the skill, or just ask for the job and Claude will use it.

Don't unzip the file. Claude wants the zip as it is.

## Make it yours

Each skill is a folder with a `SKILL.md` file inside. It's plain text. Open it, change the rules to fit your work,
zip the folder again and upload it. You can also ask Claude: "Update my brief-builder skill so that..."

## Before you install any skill

Read its `SKILL.md` first, here or from anyone else. A skill can include scripts that Claude runs, and Claude's own upload page says it too: only upload what you trust.
These three skills are instructions only, with no scripts.

## More free skills

Anthropic's official examples: https://github.com/anthropics/skills

## License

MIT. Use them, change them, share them.

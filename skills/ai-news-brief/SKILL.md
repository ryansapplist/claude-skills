---
name: ai-news-brief
description: Use when the user types /ai-news-brief or asks for their AI news brief: top AI stories from the last 48 hours, a 2-minute listening script, and a dark listening page.
---

# AI news brief

Produces three things in one run: (1) the most important AI news stories from the last 48 hours, (2) a script that takes about 2 minutes to listen to, and (3) a listening page that reads the script aloud. Keep chat replies short and plain.

Web search must be turned on. If it isn't, say so and stop.

## 1. Set the window

Check today's date and the current time. The window is exactly 48 hours back from now, in the user's timezone. If you don't know their timezone, ask once. Example: run on Sunday at 2:30 pm means the cutoff is Friday at 2:30 pm.

## 2. Find stories

Check the official company blogs first:
- Anthropic: https://www.anthropic.com/news
- OpenAI: https://openai.com/news/
- Google: https://blog.google/technology/ai/ (also the Google DeepMind blog)
- Meta: https://ai.meta.com/blog/
- xAI: https://x.ai/news

Then search trusted tech news (for example "AI news <today's date>" and "AI news <yesterday's date>"). Daily digest pages help you find candidates, but always link the original reporting (the company blog, Axios, Reuters, The Verge, TechCrunch, Bloomberg, CNBC and similar), not the digest.

For each candidate, run a quick search to confirm the date it was first announced or reported.

## 3. Filter (strict rules)

- Skip anything first announced or reported before the 48-hour cutoff, even if it's big news or still getting coverage now. Follow-up articles about an older announcement do NOT count.
- If the date is known but the time isn't, and the story falls on the cutoff day, keep it but say plainly that you couldn't confirm the exact time.
- If you can't confirm a date at all, write "date not confirmed" instead of guessing.
- If two sites report the same story, keep only one (prefer the official source, then the original reporter).
- Aim for 5 stories. If fewer qualify, give fewer and say so. Never pad with older stories.
- Rank by importance to a non-technical person: big model launches, government action, major deals, safety news.

## 4. Deliver the list

Write one short paragraph per story, not bullets: a bold headline with the date in parentheses, one link, one or two sentences on what happened, and one sentence on why it matters to someone who doesn't code. Open with one or two sentences on anything left out and why (for example, a quiet weekend or stories outside the window).

## 5. Write the listening script

- About 260 to 300 words, which is roughly 2 minutes.
- Start exactly with: "Here's your AI news for <Weekday>, <Month> <day as spoken ordinal>." (e.g. "Sunday, December thirteenth").
- Short sentences. No links read aloud. Numbers said the way people say them ("six hundred twenty-five million dollars", "three times").
- Use transitions like "First up", "Second", "Third", "And finally". Give each story one plain "why it matters" line.
- End with: "That's your AI news for today."
- Show the script in the reply between --- rules.

## 6. Build the listening page

Make an HTML artifact titled "AI news to listen to" from the template below. Fill in the three placeholders and change nothing else. Make a new page each run unless the user asks to update the last one.

Placeholders:
- DATE_LINE: e.g. "Sunday, December 13, 2026 · about 2 minutes"
- SCRIPT: the full script text, one paragraph per line, inside a JS template literal (escape any backticks)
- NEWS: JS array rows of [headline, source name, url, short date like "Dec 11"]

The page uses the browser's built-in voice, so the sound depends on the browser. Chrome, Edge and Safari all work.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AI news to listen to</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0e1113;--panel:#171b1e;--line:#262c30;--ink:#eef1f2;--dim:#9aa3a8;--acc:#ffd23f}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Hanken Grotesk",system-ui,sans-serif;overflow-x:clip}
main{max-width:720px;margin:0 auto;padding:40px 20px 64px}
a{color:var(--ink)}
button{font:inherit;cursor:pointer}
button:focus-visible,a:focus-visible{outline:3px solid var(--acc);outline-offset:3px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
header p{margin:0;color:var(--dim);font-size:15px}
h1{margin:6px 0 0;font-size:clamp(32px,7vw,48px);line-height:1.05;font-weight:700}
.player{margin:32px 0 40px;padding:32px 20px;background:var(--panel);border:1px solid var(--line);border-radius:24px;display:grid;justify-items:center;gap:22px;text-align:center}
#play{width:148px;height:148px;border-radius:50%;border:0;background:var(--acc);color:#111;display:grid;place-items:center;transition:transform .15s}
#play:hover{transform:scale(1.04)}
#play svg{width:56px;height:56px}
#play[aria-pressed=true] .i-play,#play[aria-pressed=false] .i-pause{display:none}
#status{font-size:14px;color:var(--dim);margin:-8px 0 0}
.bar{width:100%;max-width:420px;height:6px;background:var(--line);border-radius:3px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--acc);transition:width .3s}
#now{min-height:3.2em;max-width:520px;margin:0;font-size:18px;line-height:1.45}
.speed{display:flex;gap:6px;padding:4px;border-radius:999px;background:var(--bg);border:1px solid var(--line)}
.speed button{min-width:64px;height:44px;border:0;border-radius:999px;background:none;color:var(--dim);font-weight:600}
.speed button[aria-pressed=true]{background:var(--ink);color:var(--bg)}
#restart{background:none;border:0;color:var(--dim);font-size:14px;text-decoration:underline;min-height:44px}
#warn{display:none;color:var(--acc);font-size:14px;margin:0}
h2{font-size:22px;margin:0 0 12px}
ol{list-style:none;margin:0;padding:0;border-top:1px solid var(--line)}
li{padding:16px 0;border-bottom:1px solid var(--line);display:grid;gap:4px}
li a{font-size:18px;font-weight:600;text-decoration:none}
li a:hover{text-decoration:underline;text-decoration-color:var(--acc)}
li span{font-size:14px;color:var(--dim)}
</style>
</head>
<body>
<main>
<header>
  <p>DATE_LINE</p>
  <h1>Your AI news</h1>
</header>
<section class="player" aria-label="Player">
  <button id="play" aria-pressed="false" aria-label="Play">
    <svg class="i-play" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5.5v13l11-6.5z"/></svg>
    <svg class="i-pause" viewBox="0 0 24 24" fill="currentColor"><path d="M6.5 5h4v14h-4zM13.5 5h4v14h-4z"/></svg>
  </button>
  <p id="status">Ready</p>
  <div class="bar"><i id="prog"></i></div>
  <p id="now">Press play to hear today's briefing.</p>
  <div class="speed" role="group" aria-label="Speed">
    <button data-r="1" aria-pressed="true">1x</button>
    <button data-r="1.25" aria-pressed="false">1.25x</button>
    <button data-r="1.5" aria-pressed="false">1.5x</button>
  </div>
  <button id="restart">Start over</button>
  <p id="warn">This browser can't read text out loud. Try Chrome, Edge or Safari.</p>
</section>
<section aria-label="Headlines">
  <h2>Today's headlines</h2>
  <ol id="list"></ol>
</section>
</main>
<script>
{
const script = `SCRIPT`;
const news = NEWS; // [[headline, source, url, "Dec 11"], ...]
const esc = s => String(s).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
document.getElementById("list").innerHTML = news.map(([t,s,u,d]) =>
  `<li><a href="${esc(u)}" target="_blank" rel="noopener">${esc(t)}</a><span>${esc(d)} · ${esc(s)}</span></li>`).join("");
const parts = script.replace(/\n/g," ").match(/[^.!?]+[.!?]+["”]?/g).map(s => s.trim());
const playBtn = document.getElementById("play"), status = document.getElementById("status");
const now = document.getElementById("now"), prog = document.getElementById("prog");
const synth = window.speechSynthesis;
let idx = 0, rate = 1, playing = false, token = 0, voice = null;
if (!synth || typeof SpeechSynthesisUtterance === "undefined") { document.getElementById("warn").style.display = "block"; playBtn.disabled = true; }
function pickVoice() {
  const v = synth ? synth.getVoices() : [];
  voice = v.find(x => x.lang === "en-US" && /natural|samantha|google us/i.test(x.name))
       || v.find(x => x.lang === "en-US" && x.localService)
       || v.find(x => x.lang && x.lang.startsWith("en")) || null;
}
if (synth) { pickVoice(); synth.onvoiceschanged = pickVoice; }
function show() {
  playBtn.setAttribute("aria-pressed", playing);
  playBtn.setAttribute("aria-label", playing ? "Pause" : "Play");
  prog.style.width = (idx / parts.length * 100) + "%";
  status.textContent = playing ? "Playing" : (idx >= parts.length ? "Finished" : idx ? "Paused" : "Ready");
}
function speak() {
  if (idx >= parts.length) { playing = false; idx = parts.length; now.textContent = "That's all for today."; show(); return; }
  const my = ++token;
  const u = new SpeechSynthesisUtterance(parts[idx]);
  u.rate = rate; if (voice) u.voice = voice; u.lang = "en-US";
  u.onend = () => { if (my !== token || !playing) return; idx++; show(); speak(); };
  u.onerror = () => { if (my !== token) return; playing = false; show(); };
  now.textContent = parts[idx]; synth.speak(u); show();
}
function stop() { token++; synth.cancel(); }
playBtn.addEventListener("click", () => {
  if (playing) { playing = false; stop(); show(); return; }
  if (idx >= parts.length) idx = 0;
  playing = true; stop(); speak();
});
document.querySelectorAll(".speed button").forEach(b => b.addEventListener("click", () => {
  rate = +b.dataset.r;
  document.querySelectorAll(".speed button").forEach(x => x.setAttribute("aria-pressed", x === b));
  if (playing) { stop(); speak(); }
}));
document.getElementById("restart").addEventListener("click", () => {
  stop(); idx = 0;
  if (playing) speak(); else { now.textContent = "Press play to hear today's briefing."; show(); }
});
addEventListener("pagehide", () => synth && synth.cancel());
show();
}
</script>
</body>
</html>
```

## 7. Finish

Reply briefly, without bullets: the stories list, the script, then one or two sentences about the page (how many headlines and why, if fewer than 5).

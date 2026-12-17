## Dallin Hale

Software engineer. I build full-stack web apps and AI pipelines, mostly in TypeScript and Python, and I like work where the result can be measured.

[LinkedIn](https://www.linkedin.com/in/dallin-hale-3b5766354/)

### How I work

- **Plan first.** Work is broken into small pieces, each with a clear goal and a way to tell that it is done.
- **One command decides.** Every project has a single check that runs the linter, the type checker and the tests. If it fails, the work is not finished.
- **Measure, don't assume.** Where a result can be scored, it is. The transcription pipeline below reports its error rates on a test set with known answers, including the cases where it does badly.
- **A model call is the last resort.** If the answer can be computed, ordinary code computes it. If it can't, a local model gets the first try. A paid model is for what is left, and its output is checked by code where that is possible.
- **Anything public is treated as hostile.** Speech and transcripts stay on the machine that made them. The live sites are static, send strict security headers and have nothing to write to. Every write route in the booking app has a test that tries it without permission.
- **AI agents are a tool, and their work is reviewed.** I use Claude Code heavily. What it writes goes through the same plan, the same review and the same check as anything else.

### Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/FlozzyDev/audio-transcription-pipeline"><img src="https://raw.githubusercontent.com/FlozzyDev/audio-transcription-pipeline/main/docs/images/recording.jpg" alt="A recording's page: its scores, a 3D view of four speakers and the waveform"></a>

**[Audio Transcription Pipeline](https://github.com/FlozzyDev/audio-transcription-pipeline)**

Speech to text for up to four people, with a speaker on every word and a memory for voices. Runs on your own GPU; nothing leaves the machine.

`Python` `Node` `React` `three.js` `Docker`

[Project site](https://audio-transcription-pipeline.flozzydev.workers.dev)

</td>
<td width="50%" valign="top">

<a href="https://github.com/FlozzyDev/office-management"><img src="https://raw.githubusercontent.com/FlozzyDev/office-management/main/docs/screenshots/floor-map.png" alt="A floor map showing today's desk and room bookings"></a>

**[Office Management](https://github.com/FlozzyDev/office-management)**

Desk, room and parking booking on your own floor plan, with a map builder. The whole app runs on one Cloudflare account.

`TypeScript` `React` `Cloudflare Workers` `D1` `Durable Objects`

[Project site](https://office-management.flozzydev.workers.dev)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/FlozzyDev/rexburg-police-activity"><img src="https://raw.githubusercontent.com/FlozzyDev/rexburg-police-activity/main/docs/images/hero.png" alt="Every police report since January 2024 drawn as a calendar of coloured marks"></a>

**[Rexburg Police Activity](https://github.com/FlozzyDev/rexburg-police-activity)**

An unofficial site that reads a police department's daily PDF reports into a database every week and lets you explore them.

`TypeScript` `React` `Cloudflare Workers` `D1`

[Live site](https://rexburg-police-activity.flozzydev.workers.dev)

</td>
<td width="50%" valign="top">

<a href="https://github.com/FlozzyDev/floor-map-maker"><img src="https://raw.githubusercontent.com/FlozzyDev/floor-map-maker/main/docs/images/fp_6.png" alt="A floor plan picture beside the interactive map made from it"></a>

**[Floor Map Maker](https://github.com/FlozzyDev/floor-map-maker)**

Turns a picture of a floor plan into an interactive office map. Claude Code does the tracing; the repo gives it the rules, the art library and the tools to check its own work.

`Python` `Claude Code` `SVG`

</td>
</tr>
</table>

Also: **[IconForge](https://github.com/FlozzyDev/IconForge)**, which turns a picture into a clean SVG with few points ([project site](https://iconforge.flozzydev.workers.dev)), and **[floorplan-tracer](https://github.com/FlozzyDev/floorplan-tracer)**, the computer-vision approach that Floor Map Maker replaced.

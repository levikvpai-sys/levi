---
name: code-animation-studio
description: Turns one idea into a finished animated film made entirely in code, with narration, music, real 3D and sound effects, without a video model or an editing app. Directs three open-source toolkits as one pipeline - Lemo-Opuscar (99 film styles rendered frame by frame), Blender Skills (94 Blender skills driven over Blender MCP) and earshot (922 sound designs, plus listening and measuring). Use for any request to make an animated video, explainer, whiteboard / cartoon / watercolor film, a 3D shot or 3D insert, sound design or foley for a video, or to install and set up these tools. Hebrew triggers - "סרט אנימציה", "אנימציה בקוד", "סרטון הסבר", "לוח לבן", "תלת מימד", "בלנדר", "סאונד אפקטים", "פולי", "סטודיו אנימציה", "תתקין את הסקילים". English - "animated film", "explainer", "code animation", "3D insert", "sound effects", "foley", "Lemo-Opuscar", "Blender Skills", "earshot".
---

# Code Animation Studio

One idea in, one finished film out: picture, voice, music, 3D and sound effects, all written as code and rendered locally.

Core principle: **each tool does one job, and the film is finished only when it has been rendered, listened to and measured.** Lemo-Opuscar makes the picture, narration and score. Blender Skills supplies real 3D where a flat render is not enough. earshot makes the sound effects. Because the agent cannot hear, the mix is judged by measurement, transcription and an audio-and-video model, against the film sound rulebook.

| Layer | Tool | Repo | What it gives |
|---|---|---|---|
| Film | Lemo-Opuscar | `lemomo-ai/lemo-opuscar` | 99 styles, story, storyboard, TTS narration, score, mix, render |
| 3D | Blender Skills | `arjun988/blender-skills` | 94 skills that operate a live Blender session over MCP |
| Sound | earshot | `Leonxlnx/earshot` | 922 sound designs, `build` for missing ones, listening and loudness checks |

All three are free and open source. Use the repos named above: each has many forks with older or altered contents.

## Workflow

### 0. Check the machine

Run the checks in [references/setup.md](references/setup.md) before promising a film. Install only the layers the film needs. Blender needs a desktop session with the Blender app open, so in a cloud or headless session say so and plan the film without the 3D layer, or with 3D renders the user supplies.

### 1. Brief

Get these in one round of questions, and skip any the user already answered:

- Idea, audience and the single thing a viewer should remember
- Length (30 to 60 seconds is the natural range) and format: 1920x1080 is the default, 1080x1920 for Reels
- Language of narration, and whether the user brings their own voice, music or footage
- Whether they want a storyboard stop before the full render

A film takes roughly 30 to 60 minutes of agent time and a fair amount of tokens. Say that once, up front.

### 2. Pick the style

Offer three styles that fit the idea, each with one line on why, and let the user choose. The style families and how to match them are in [references/lemo-opuscar.md](references/lemo-opuscar.md). Never invent a style name: read `styles/README.md` in the installed library for the exact list.

### 3. Decide what needs 3D and sound

Write a shot list before building. Mark each shot:

- **code** - drawn by Lemo-Opuscar (the default for almost everything)
- **3D** - a real object, product, environment or camera move that has to be rendered in Blender
- **sfx** - moments a viewer should notice: impacts, reveals, transitions, UI ticks, ambience beds

Keep 3D for shots that earn it. One or two Blender inserts in a 45 second film is plenty. Give sounds only to moments a person should notice, not every event.

### 4. Make the film

Start Lemo-Opuscar with `/lemo-opuscar:lemo-opuscar` or a plain sentence such as "Make a 45-second film in the Watercolor Brush style about ...". It reads its own `DIRECTOR.md`, `TECHNIQUE.md` and the style's `STYLE.md`; follow those rather than this file for how frames, narration and music are produced. Ask for the storyboard stop if the user wanted one, and wait for approval before the full render.

### 5. Add 3D

For each **3D** shot, follow [references/blender.md](references/blender.md): start from `blender-director`, build the asset, light it, set the camera, render to an image sequence or video at the film's resolution and frame rate, then hand the render to the film as footage. Match the film's palette and line weight with the matching Blender style skill so the insert does not look pasted in.

### 6. Sound design

Plan the track against [references/film-sound-rulebook.md](references/film-sound-rulebook.md) before making any sound: which layers the film needs, what leads at each moment, where the drop before the main hit is. Then follow [references/earshot.md](references/earshot.md): get the timestamps of the cue points, make each sound with one `earshot make` call (one set or spec call for sounds that belong together), reject any render whose first output line is not `clean`, place the files with ffmpeg so each sound's peak lands on its cue, and mix under the narration.

### 7. Listen, measure, then deliver

The agent cannot hear, so review runs in three passes, in this order:

1. **Measure.** Integrated loudness and true peak with ffmpeg (`-af ebur128=peak=true`) or `earshot measure`. Numbers come only from here.
2. **Transcribe.** Run the final audio through a transcription tool and compare with the script. A word the transcriber misses is a word a viewer will miss.
3. **Listen.** Send the final video to an audio-and-video model (Gemini, through whichever connected tool offers video analysis) with the brief in section 10 of the rulebook. This is the primary ear for the full mix: balance, sync, backgrounds, palette, the ending.

Use earshot's listening tools (`describe`, `match`, `realness`) on single effects and stems, where they are reliable. Fix what the passes find and repeat until the rulebook's review checklist passes. Analysis through a paid connector costs credits, so run pass 3 on finished cuts, not every draft.

Then give the user the file path, the duration, the style used, the measured loudness and peak, and what a person should still check by ear.

## Rules

- **No stand-ins.** If earshot prints `earshot makes no X`, build the sound with `earshot build` or tell the user it is missing. Do not pass a different sound off as the one requested.
- **Save before Blender work.** `execute_blender_code` runs arbitrary Python in the user's Blender. Ask them to save the `.blend` first.
- **Use MCP, do not narrate UI.** With Blender connected, perform the operation. Do not list menu clicks for the user to do by hand.
- **One Blender client at a time.** The MCP port is shared; a second client breaks the connection.
- **Sound is a sketch until a person listens.** A built sound and a newly added catalogue sound have not been judged by anyone. Say so.
- **Credits and licences.** Lemo-Opuscar code is MIT, its docs CC BY-NC 4.0, its demo films CC BY 4.0, so credit "Lemo-Opuscar by Lemomo (LemoLab)" when a demo film is shown. earshot renders belong to whoever rendered them and need no credit. Blender Skills is MIT. Third-party assets keep their own licences.
- **Three Lemo-Opuscar styles need an image generator** (Manga Panels, Text Flash Cuts, Comic History Cartoon). Check for one before offering them.

## Delivery checklist

- Video plays start to finish at the agreed resolution, frame rate and length
- Narration is intelligible over music and effects at every point
- Every sound effect's peak sits on its cue, within one frame
- Loudness and true peak meet the delivery target in the rulebook (social: about -14 LUFS, -1 dBTP)
- The rulebook's review checklist passes, with the listening model's notes addressed
- 3D inserts match the film's palette, frame rate and resolution
- The user was told which parts were not judged by ear
- Credits line included where a licence asks for one

## References

- [references/setup.md](references/setup.md) - prerequisites, install commands and checks for all three tools
- [references/lemo-opuscar.md](references/lemo-opuscar.md) - style families, starting a film, making your own style
- [references/blender.md](references/blender.md) - connecting Blender, skill map, pipelines for film inserts
- [references/earshot.md](references/earshot.md) - making, building, placing and measuring sound
- [references/film-sound-rulebook.md](references/film-sound-rulebook.md) - the rules of film and commercial sound, delivery targets, review checklist, brief for the listening model

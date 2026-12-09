# Lemo-Opuscar: the film layer

A library of 99 film styles. Each style is a style prompt (`STYLE.md`) plus a demo film. The agent writes canvas and WebGL pages and renders them frame by frame, adds text-to-speech narration and a score built from free sample libraries, and mixes the result. No video model and no stock footage.

Source of truth once installed: `~/lemo-opuscar/DIRECTOR.md`, `TECHNIQUE.md`, `MY-STYLES.md` and `styles/<style>/STYLE.md`. Read them rather than guessing; this file only helps choose and start.

## Starting a film

- Command: `/lemo-opuscar:lemo-opuscar`
- Or a sentence: "Make a 45-second film in the Watercolor Brush style about how bees navigate. Warm female narrator."

It asks once about anything undecided: the topic, whether the user has their own voice, music or material, and whether they want a storyboard first. With a storyboard it stops one time to show key shots in the real style, then builds.

Output is 1920x1080 at 24 fps by default (some styles use 30 fps). Ask for 1080x1920 for Reels. Demo films run from 30 seconds to about two and a half minutes. Films are written to the folder where the session started.

## Style families

Fifteen families. Names below are the ones confirmed from the gallery; the full list is in `styles/README.md`.

| Family | Styles | Good for |
|---|---|---|
| Edit & Documentary (8) | Caption News, 1920s Newsreel, Live Countdown Split-screen, City Symphony, Visual Investigation, Constructivist Montage, Sports Telestrator, Broadcast News Package | news, launches, investigations, recaps |
| Painting & Illustration (5) | Crayon Picture Book, Watercolor Brush, Impasto Oil Painting, Urban Sketch - Pen & Wash, Colored-Pencil Science Illustration | warm stories, children, nature, science |
| Sketch & Board (7) | One-line Drawing, Whiteboard Explainer, Chalkboard, Sketchnote, Stick-figure Explainer, Tablet Sketch Explainer, Marker on Paper | explainers, teaching, process walkthroughs |
| Traditional Crafts (7) | Chinese Ink Wash, Shadow Puppetry, Ukiyo-e, Red Paper-cut, Paper-cut Lightbox, Stained Glass, Gilded Illumination | myth, history, heritage brands |
| Print & Printmaking (8) | Risograph Print, Halftone Dossier, Woodcut Print, Copperplate Engraving, Silkscreen Travel Poster, Scratchboard Long Take, Pop Art, Vintage Engraving Collage | posters, culture, editorial |
| Graphic & Type (8) | Swiss Motion Graphics, 60s Spy Title Sequence, Art Deco, and five more | titles, brand films, kinetic type |
| Line Diagrams (8) | see library | technical and how-it-works films |
| Cartoons (6) | see library | humour, characters |
| Games (4) | see library | game and retro looks |
| Film & Tape (5) | see library | nostalgia, found footage |
| Screens & Interfaces (6) | see library | software, product, UI stories |
| Light & Lines (5) | see library | abstract, music-led |
| 3D & Miniature (8) | see library | dimensional looks without Blender |
| Instruments & Evidence (8) | see library | data-led, forensic |
| Data & Maps (6) | see library | statistics, geography |

Three styles need an image generator and cannot start without one: Manga Panels, Text Flash Cuts, Comic History Cartoon.

## Choosing

Match the style to the content before the taste: explanation goes to Sketch & Board or Line Diagrams, emotion to Painting, authority to Edit & Documentary, brand polish to Graphic & Type, numbers to Data & Maps. Offer three and name the trade-off of each in one line.

Try the "3D & Miniature" family before reaching for Blender. Use a Blender insert only when the shot needs a true model, a real camera move through geometry, or physically based light.

## Narration and music

Narration is text-to-speech. Kokoro is the default voice engine in the project's own notes, and the optional voice and music packages are installed from `requirements-voice.txt` and `requirements-music.txt`. If the user supplies their own voice track or music, pass it in at the first question and the film is timed to it.

For Hebrew narration, test one line first: check that the chosen engine speaks Hebrew acceptably, and if not, ask the user for a recorded track or an external TTS file.

## Making your own style

Say "I want to change the Ukiyo-e style into my own version" or "Start from a blank page: ...". The flow is five steps:

1. Plan, one question at a time
2. A summary of what changes and what it costs; nothing is written until the user agrees
3. One style frame, shown beside the original when based on a library style
4. A 15 to 30 second demo film
5. Keep, iterate, or stop

Saved styles live in `~/lemo-my-styles/<name>/` and survive updates and uninstalls. A studio house style belongs here, so every later film can start from it.

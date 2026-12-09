# earshot: the sound layer

earshot renders sound effects in code on the CPU, from a catalogue of 922 designs in 384 families, and measures or describes audio so the agent can check work it cannot hear. It does not place files on a timeline: ffmpeg does that.

It makes no speech, singing or melodies. Music is three short loops. Narration and score come from the film layer.

## Make a sound

```bash
earshot make "a soft whoosh for a card sliding in" -o sfx/whoosh.wav
earshot make "a campfire" -o sfx/fire.ogg --dur 24
earshot make "three variations of a footstep on gravel" -o sfx/step.ogg   # step_1..3.ogg
```

Read the first line of output every time:

- `clean` - usable
- anything else - reseed with `--seed`, or ask for more takes with `--n 8`
- `earshot makes no X` - the catalogue has nothing; a file is still written, and it is the wrong sound. Go to Build.

Useful flags: `--sound ID` to pick a specific design, `--dur`, `--pitch`, `--lufs`, `--mono`, `--no-loop`, `--format webm,mp3`, and the axis flags `--bright` through `--motion` (each from -1 to 1).

Make one call per sound. For sounds that belong together, use one set or spec call, never a loop of `make`:

```bash
earshot make --set film -o sfx/                 # sets: ui, game, arcade, film
earshot make --spec sfx/spec.json -o sfx/       # JSON list of sounds
```

## Find a design

```bash
earshot sounds --search "paper rustle"          # top 20
earshot sounds --family step
earshot make "footstep on wood" --sound step/heels -o sfx/step.wav
```

Never list the whole catalogue.

## Build a missing sound

```bash
earshot build "a stampede of horses" -o sfx/stampede.wav \
  --part "hundreds of hoofbeats, for 6 s, getting louder" \
  --part "a low rumble under everything, soft" \
  --part "a horse neighing, twice, far"
```

`--rounds 20` tunes again, `--without ID_OR_FAMILY` excludes a part, `--recipe x.recipe.json` re-renders an edited recipe. `build` does not handle vehicles, voices, pure tones, or rain on a new surface. A build is a sketch: tell the user to listen to it once.

## Find the cue points

Take cue times from the film's own timeline first, since the agent wrote it and knows the frame of every cut, reveal and impact. To confirm against the rendered video (listening extra required):

```bash
earshot timeline film_mix.wav --video film.mp4 --detail high --json
```

Write the cues down as a table: time in seconds, what happens on screen, which sound.

## Place the sounds

A sound's loudest moment is rarely at its start. Get `peak_s` from `--json` and start each file at `cue_time - peak_s`, so the peak lands on the frame.

```bash
ffmpeg -i film.mp4 -i sfx/whoosh.wav -i sfx/impact.wav -filter_complex "\
[1:a]adelay=4120|4120,volume=-6dB[a1];\
[2:a]adelay=9480|9480,volume=-3dB[a2];\
[0:a][a1][a2]amix=inputs=3:normalize=0[mix]" \
-map 0:v -map "[mix]" -c:v copy -c:a aac -b:a 256k film_sfx.mp4
```

`adelay` is in milliseconds, one value per channel. Keep `normalize=0`, or `amix` lowers everything as inputs are added.

## Levels

| Element | Target |
|---|---|
| Final master | peak at or below -1 dBTP |
| Single effect | no louder than -14 LUFS momentary |
| Ambience bed | about -22 LUFS |
| Music | about -16 LUFS |
| Film hits | about 18 dB over the music's median level |

Narration wins every conflict. Duck music and beds under speech before raising the voice.

## Check before delivery

```bash
earshot measure film_sfx_audio.wav                    # loudness and peaks, no models needed
earshot critique film_sfx_audio.wav --video film_sfx.mp4
earshot describe sfx/impact.wav
earshot match sfx/impact.wav "a heavy wooden thud" --alts "a metal clang" "a soft tap"
earshot realness sfx/impact.wav
```

Quote the numbers when reporting. A z score of 3 or more is a strong match. The listening models are unreliable on busy mixes, genre, mood, taste and speech content, so use them on single effects and stems, and treat a full-mix critique as a hint.

`earshot llm FILE --yes-upload` sends audio to an external model and needs `GEMINI_API_KEY`. Ask the user before using it.

## Formats

- wav and flac are written directly; ogg, webm, m4a and mp3 need ffmpeg
- 48 kHz stereo by default
- For the web write `webm,mp3`: Ogg Vorbis does not play in Safari before 18.4
- Loops belong in ogg, webm, wav or flac. An mp3 or m4a loop has a gap at its seam in many players.

## Licence

Rendered output belongs to whoever rendered it and can be used commercially without credit. Learned sounds are new takes of public-domain recordings. A fit of the user's own recording keeps that recording's licence.

## Realistic soundtracks

The repo's second skill, `real-sound`, covers soundtracks from real licensed recordings: sourcing with licence checks, music edit, JSON sound design, mixer, measured checks, mastering, credits and mux. Use it when the film needs a recorded, not synthesised, soundtrack.

## Generated sound effects and music

When a sound must come from a generator instead of earshot. Facts are from search excerpts of the vendors' pages, December 2026; check plan terms before a paid job.

- **One layer per prompt.** Describe the action, the setting and the atmosphere, not a category name. Generate longer than needed and trim.
- **ElevenLabs Sound Effects:** prompts up to 450 characters, 0.1 to 30 s, `prompt_influence` from 0 to 1 (default 0.3; raise it for a literal result), a loop option for seamless beds. The free plan is personal use only.
- **ElevenLabs Music:** composition plans set a style and a length for each section (3 s to 2 min), which is how to land exact hit points. Film and TV use needs an Enterprise plan.
- **Suno:** style field in the order genre, mood, instruments, production, BPM; structure tags such as `[Intro]`, `[Build Up]`, `[Outro]` in the lyrics field. Commercial rights cover only downloads made on a paid plan.
- **Udio:** downloads were disabled after its label settlement. Do not plan on it.
- For music, state "instrumental, no vocals", the BPM and the key.
- Keep a licence log for each file: tool, plan, download date.

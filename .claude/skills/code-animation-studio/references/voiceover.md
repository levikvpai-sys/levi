# Voice-over: generation, processing and the final mix

How to get a broadcast-grade voice from a text-to-speech model into an ffmpeg mix, including Hebrew.

Verification: every ffmpeg option was checked against ffmpeg 6.1.1 and the mix command was run end to end on synthetic stems, not on real speech. Facts about voice models come from search excerpts of the vendors' pages, which could not be opened directly. The Hebrew ranking is one listener's test.

## Generating the read

- **Line by line.** Generate each line on its own, three takes each plus one alternative reading, then assemble with `adelay`. Every pause is then yours to place.
- **Ask for WAV or PCM,** not MP3. On ElevenLabs, 44.1 kHz PCM needs a Pro plan or higher.
- **Direct with tags, not SSML.** The current ElevenLabs models (v3, v4) take free-text tags in square brackets where the delivery should change. `<break>` does not work on them, and a pause tag's length is not guaranteed, so exact silence belongs in the edit.
- **Settings.** Start around stability 0.5 and similarity 0.75. Lower stability (0.35 to 0.5) gives more variation between takes.
- **Pacing.** About 2.5 words a second in English: 30 to 45 words for 15 s, 65 to 85 for 30 s, 140 to 150 for 60 s. Budget roughly 15 to 20 percent fewer words in Hebrew, and time the real take.

## Hebrew

- **Model.** In a November 2026 comparison by one listener, Gemini 3.1 Flash TTS with checked nikud came first and ElevenLabs v4 was close and native-sounding; ElevenLabs v3 sounded accented and Multilingual v2 was unintelligible. Test one line before a whole script.
- **Voice.** Prefer a voice trained on Hebrew. Stock voices are trained on English.
- **Ambiguous words.** The same letters can be read as different words, and wrong stress is the common failure. Add nikud to the ambiguous words only. Automatic nikud makes mistakes and needs a human read.
- **Numbers.** Write them as words, in the right gender.
- **English words.** One English word can pull a whole line into English. Spell it phonetically in Hebrew letters in the voice input only.
- **Check.** Transcribe every take with a Hebrew-capable recogniser and compare with the script, including the detected language.

## Processing clean TTS

A recorded voice gets the full studio chain. Clean TTS needs less, and over-processing makes it worse.

| Step | Setting | On clean TTS |
|---|---|---|
| Noise reduction, gate | - | skip: there is no noise floor, and denoisers add artefacts |
| High-pass | 80 Hz, 12 dB per octave | keep |
| Subtractive EQ | about 2 dB wide cut at 300 to 400 Hz | only if boxy |
| De-esser | - | only if the sibilance check flags it |
| Compressor | 2:1 to 3:1, 10 ms attack, about 100 ms release | light: 2 to 3 dB of reduction |
| Presence EQ | 1 to 2 dB around 3 kHz | only if dull |
| Limiter | - | on the voice bus and on the master |
| Reverb | none on commercial voice-over | add room in the mix for in-scene dialogue only |

Keep room tone or the music bed running between lines. Digital silence in the gaps sounds unnatural.

## ffmpeg traps

- `deesser` takes only `i`, `m`, `f` (each 0 to 1) and `s`. `f` is not in hertz.
- `acompressor` threshold and makeup are linear values unless written with a `dB` suffix.
- `alimiter` normalises by default: set `level=false`. It limits sample peaks, not true peaks, so verify with `ebur128=peak=true`.
- `amix` needs `normalize=0`, or it turns the inputs down.
- `adelay` is in milliseconds; use `all=1` for stereo.
- `loudnorm` silently switches to dynamic mode when a straight gain change would break the peak or range target, and then misses the target. Put a limiter before it and check `normalization_type` reads `linear` in the pass-two JSON.

## The mix: voice, ducked music, effects, master

Inputs: 0 video, 1 voice, 2 music, 3 effects. Change the `adelay` and `afade` times to the edit.

```bash
FG='[1:a]aresample=48000,highpass=f=80:poles=2,equalizer=f=300:t=q:w=1.2:g=-2,
deesser=i=0.4:m=0.5:f=0.5:s=o,
acompressor=threshold=-18dB:ratio=3:attack=10:release=120:knee=4:makeup=3dB:detection=rms,
equalizer=f=3500:t=q:w=1:g=2,alimiter=limit=-3dB:attack=5:release=50:level=false,
aformat=channel_layouts=stereo,asplit=2[vo][key];
[2:a]aresample=48000,aformat=channel_layouts=stereo,volume=-10dB,
afade=t=in:st=0:d=0.3,afade=t=out:st=28.5:d=1.5[bed];
[bed][key]sidechaincompress=threshold=-27dB:ratio=3:attack=20:release=500:knee=4:detection=rms:link=average[duck];
[3:a]aresample=48000,aformat=channel_layouts=stereo,volume=-8dB,adelay=delays=2500:all=1[sfx];
[vo][duck][sfx]amix=inputs=3:duration=longest:normalize=0,atrim=end=30,
alimiter=limit=-2dB:attack=5:release=80:level=false[premix]'

# Pass 1: measure
ffmpeg -hide_banner -nostats -i video.mp4 -i vo.wav -i music.wav -i sfx.wav \
 -filter_complex "$FG;[premix]loudnorm=I=-14:TP=-1:LRA=11:print_format=json[o]" -map "[o]" -f null - 2> pass1.log

# Pass 2: put input_i, input_tp, input_lra, input_thresh and target_offset from pass1.log into the measured_ values
ffmpeg -i video.mp4 -i vo.wav -i music.wav -i sfx.wav -filter_complex \
 "$FG;[premix]loudnorm=I=-14:TP=-1:LRA=11:measured_I=-12.92:measured_TP=-3.33:measured_LRA=0.40:measured_thresh=-22.92:offset=0.08:linear=true:print_format=json,aresample=48000[master]" \
 -map 0:v -map "[master]" -c:v copy -c:a aac -b:a 256k -shortest -movflags +faststart out.mp4

# Verify the encoded file
ffmpeg -nostats -i out.mp4 -af ebur128=peak=true:framelog=quiet -f null -
```

The example ends the music with a fade because it is generic. For a commercial, cut the music so it ends on a composed ending (rulebook, section 7) and remove the fade-out.

For television, rerun pass two with `I=-23:TP=-1` (Europe) or `I=-24:TP=-2` (United States).

## Voice against music

No formal standard exists; these are working figures from mixers and vendors.

- Bed about 18 to 20 LU under the voice while it speaks. Measure both on the same meter.
- Get there with the bed set 8 to 10 LU under the voice in the gaps, ducked a further 8 to 10 dB under speech.
- Ducking: ratio about 2:1 to 3:1, attack 15 to 20 ms, release 500 to 700 ms so the gain does not pump between phrases.
- Measured on a test key at about -13 dB RMS: threshold -27 dB at 3:1 ducks about 10 dB, -24 dB at 2:1 about 7 dB, -30 dB at 6:1 about 17 dB. Depth follows the voice level, so measure again on the real voice.
- Dip the music 2 to 4 dB around 2.5 to 5 kHz under the voice before reaching for more ducking.

## Checks on the voice track

```bash
# Clipping, DC offset, crest
ffmpeg -nostats -i vo.wav -af "astats=measure_perchannel=none:measure_overall=Peak_level+RMS_level+RMS_peak+Crest_factor+Flat_factor+Peak_count+DC_offset+Noise_floor" -f null -
# Gaps
ffmpeg -nostats -i vo.wav -af "silencedetect=noise=-45dB:d=0.6" -f null -
# Sibilance: compare this 5 to 10 kHz band with the 1 to 4 kHz band (plosives: use lowpass=f=120)
ffmpeg -nostats -i vo.wav -af "highpass=f=5000,lowpass=f=10000,astats=measure_perchannel=none:measure_overall=RMS_level+RMS_peak" -f null -
# Clicks at edits: spikes in sample-to-sample jump at edit times
ffmpeg -nostats -i vo.wav -af "astats=metadata=1:reset=1:length=0.05,ametadata=mode=print:key=lavfi.astats.Overall.Max_difference:file=-" -f null - 2>/dev/null
```

Starting flag for sibilance: the 5 to 10 kHz band within about 6 dB of the speech band. That threshold is a heuristic, not a standard.

Put a 5 to 10 ms fade on both ends of every clip to stop edit clicks. Transcribe the final mix as well as the dry voice: a word lost only in the mix is being masked by the bed.

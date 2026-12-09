# Film and commercial sound: the rulebook

The working rules of sound for picture, written so they can be applied and checked. Use it three ways: to plan the sound before building, to brief the listening model in review, and to grade the final mix.

Delivery numbers change by broadcaster and platform. The figures here are the widely published ones; when a client or network supplies a spec sheet, the spec sheet wins.

## 1. The hierarchy

1. **Dialogue is king.** If a word is lost, the mix is wrong, whatever else is right. Narration and dialogue get the centre, the 1 to 4 kHz range and the last word in every conflict.
2. **Story before realism.** A sound is in the film because it tells the viewer something or makes them feel something, not because the object on screen would make a noise.
3. **Effects before music when they carry action, music before effects when it carries emotion.** Decide per moment which one leads; they should not both peak together.
4. **Silence is a sound.** A drop to near silence before a hit does more than making the hit louder.

## 2. The layers

Every soundtrack is built from the same stems. Keep them separate until the final mix, and deliver them separately when asked (DME: dialogue, music, effects).

| Stem | Contains | Job |
|---|---|---|
| Dialogue (DX) | sync dialogue, ADR, voice-over | meaning |
| Music (MX) | score, songs, stings, sonic logo | emotion, pace, brand |
| Hard effects (FX) | doors, impacts, vehicles, whooshes, UI | action on the cut |
| Foley | footsteps, cloth moves, hand props | presence, the sense that bodies are real |
| Backgrounds (BG) | room tone, ambience, walla | place, time, continuity |
| Sound design | synthesised or processed sound with no real source | the unreal, the subjective, transitions |

Rules that follow:

- **There is always a background.** Digital silence under picture reads as a fault. Every scene has room tone or ambience, even at -40 dB.
- **Backgrounds bridge cuts.** Hold one continuous ambience across picture cuts inside a scene; change it at a scene change.
- **Build big sounds from layers.** A film impact is usually three parts: a transient (the crack), a body (the weight) and a tail (the space). A sub layer adds size on systems that can play it.
- **Foley sells contact.** Feet, cloth and hands are what make an animated or 3D character feel present. Sync them to contact frames.

## 3. Sync

- **Hard effects land on the frame.** An impact belongs on the contact frame. Place by the sound's peak, not its file start.
- **Late is forgiven, early is not.** Sound arriving slightly after picture looks natural, because light outruns sound in the real world. Sound that arrives before its picture looks wrong almost immediately. When unsure, be one frame late, never early.
- **Lip sync tolerance is small.** ITU-R BT.1359 puts the detectability threshold at about 45 ms for early audio and about 125 ms for late audio. At 24 fps one frame is about 42 ms, so one frame early is already at the limit.
- **Cut picture on the beat, or one or two frames before it.** A cut that lands just ahead of the musical accent feels tighter than one that lands after it.
- **Pre-lap and post-lap.** Let the next scene's sound start before the cut (J-cut) to pull the viewer forward, or let this scene's sound run over the cut (L-cut) to soften it.

## 4. Point of view and space

- **Diegetic or non-diegetic.** Decide for every sound whether it exists in the story world (heard by the characters) or only for the audience (score, narration). Crossing from one to the other is a strong device; do it on purpose.
- **Synchresis.** A sound and an image that happen together fuse into one event in the viewer's mind, even when the sound comes from something else entirely (Michel Chion). This is why invented sounds work, and why sync matters more than accuracy.
- **Added value.** Sound changes what the picture seems to show: the same shot reads as calm or threatening by its sound alone.
- **Perspective matches the camera.** A wide shot sounds distant and roomy, a close-up sounds near and dry. Change level, high-frequency content and reverb with shot size.
- **Worldizing.** A sound that belongs in the scene should carry the scene's acoustics. Music from a radio on screen is band-limited and has the room on it (Walter Murch).
- **The rule of two and a half.** A viewer can follow two distinct sound elements at once; at three or more of the same kind they blur into a texture (Murch). Do not ask the audience to track more than two clear things at a time.

## 5. Mixing

- **Make room, do not push louder.** When speech is masked, cut the masker in the 1 to 4 kHz range or duck it, before raising the voice.
- **Duck under speech.** Music and beds drop 6 to 12 dB under dialogue and recover in the gaps. Use smooth ramps of a few hundred milliseconds, not steps.
- **One low end at a time.** Sub from music and sub from an impact fight each other. Pick which owns the low end at each moment.
- **Contrast makes loud.** A hit feels big because what came before was quiet. A mix that is loud throughout has no big moments.
- **Dynamic range fits the room.** Cinema allows wide range. Television needs less. A phone in a noisy place needs very little: quiet passages vanish.
- **Check in mono.** Many phones and smart speakers sum to mono. Anything that disappears in mono was held together by phase.
- **Check on small speakers.** Phone speakers reproduce almost nothing below about 150 to 200 Hz. If the meaning of a sound lives only in the bass, add a mid-range layer.
- **Fades everywhere.** Every clip gets a short fade in and out; a hard edit clicks.

## 6. Delivery targets

| Destination | Programme loudness | True peak | Notes |
|---|---|---|---|
| Social and web (YouTube, Instagram, TikTok, Spotify) | about -14 LUFS integrated | -1 dBTP | Platforms turn louder material down; quieter material may be left quiet |
| European broadcast (EBU R 128) | -23 LUFS | -1 dBTP | Applies to programmes and commercials alike |
| US broadcast (ATSC A/85, CALM Act) | -24 LKFS | -2 dBTP | Commercials must match programme loudness |
| Netflix and similar streaming originals | -27 LKFS, dialogue-gated, plus or minus 2 | -2 dBTP | Measured on dialogue, so the full mix sits louder than the number suggests |
| Cinema advertising | 82 Leq(m) maximum | - | SAWA standard, measured differently from LUFS |
| Cinema trailers | 85 Leq(m) maximum | - | TASA standard |
| Theatrical feature | no loudness number; mixed in a room calibrated to 85 dB SPL reference | - | Needs a calibrated dub stage |

Technical format for picture work: 48 kHz, 24-bit WAV. Deliver stems (dialogue, music, effects) and a music-and-effects mix (M&E) when the film may be re-voiced in another language.

Within the mix, as working levels on a -14 LUFS social master: speech around -16 to -14 LUFS short-term, music under speech around -26 to -22, music alone around -16, ambience beds around -30 to -24 relative to that master, hits peaking a few dB over speech.

## 7. Commercials

- **The first second decides.** A distinct sound in the first second holds attention as much as the first image does. Do not open on a fade-in.
- **Voice-over is the product.** It is compressed harder and sits further forward than film dialogue. Every word must survive a phone speaker in a kitchen.
- **Sonic logo.** A brand mnemonic is short (under about three seconds), in a clear register, and is given clean space: nothing else plays over it.
- **Design for sound off and sound on.** Much social viewing is muted, so the picture and captions must carry the message alone. For viewers with sound on, the audio should add something the picture does not.
- **Hit the end.** The final beat, the logo and the last word of voice-over resolve together. A track that fades out under the logo sounds unfinished; cut the music to end on a musical ending.
- **Length is exact.** A 15 or 30 second spot is that length to the frame, with audio ending inside the picture.
- **Do not win by loudness.** Broadcast and platforms normalise loudness, so an over-compressed spot only sounds smaller after it is turned down. Win with contrast and clarity.

## 8. Animation and motion graphics

- **Every move has a sound, but not every sound is heard.** Give noticeable motion (entrances, transforms, impacts) a clear effect, and let secondary motion share a soft texture, or the track turns into clutter.
- **Size and pitch agree.** Large objects sound low and slow, small ones high and quick. Rising pitch reads as upward, growing or approaching motion.
- **Anticipation.** A short rise or intake before an impact mirrors visual anticipation and makes the hit land.
- **Whooshes follow speed.** The loudest point of a whoosh is where the object passes the camera or moves fastest, not where it starts.
- **One sound family per film.** Choose a palette (soft, paper, glass, analogue, digital) and stay in it, so the film sounds designed and not assembled.
- **UI sounds are short and quiet.** Under about 300 ms and well below the voice.

## 9. Review checklist

Grade each line pass or fail, with a timestamp for every fail.

1. Every word of dialogue and narration is intelligible on a phone speaker
2. No digital silence under picture; every scene has a background
3. Hard effects sit on their frames; nothing is early
4. No more than two clear sound elements compete at any moment
5. Music ducks under speech and recovers smoothly
6. Perspective matches shot size
7. The loudest moment is the moment the story needs to be loudest
8. There is at least one real drop in level before a major hit or reveal
9. The mix holds up in mono
10. Integrated loudness and true peak meet the delivery target
11. No clicks, clipped peaks or abrupt cut-offs; the ending resolves
12. One consistent sound palette throughout
13. For a commercial: opening second, voice-over clarity, sonic logo in clean space, exact length

## 10. Brief for the listening model

Send this with the final video to the audio-and-video model. Replace the bracketed parts.

```
You are a re-recording mixer and supervising sound editor reviewing a [15 s commercial / 45 s animated explainer] for [platform]. Target: [-14 LUFS integrated, -1 dBTP].

Watch and listen to the whole film, then report:
1. Intelligibility: any word of narration that is masked or hard to catch, with timestamp and what masks it.
2. Sync: every sound effect that is early, late or missing against its visual event, with timestamp and direction.
3. Balance: moments where music, effects and voice compete, and which should yield.
4. Backgrounds: any stretch with dead silence under picture.
5. Dynamics: whether the loudest moment is the right one, and whether there is contrast before it.
6. Palette: any sound that does not belong to the same family as the rest.
7. Opening second and ending: does the first second earn attention, does the ending resolve.
8. The three changes that would improve the track most, in order.

Give timestamps to a tenth of a second. Say "not sure" where you cannot tell. Do not comment on the picture except where it bears on the sound.
```

Treat its answers as a mixer's notes, not measurements. Confirm loudness, peaks and sync offsets with ffmpeg or `earshot measure` before acting on any number it gives.

## Sources of these rules

Walter Murch, *In the Blink of an Eye* and his essays on dense clarity and worldizing; Michel Chion, *Audio-Vision*; David Sonnenschein, *Sound Design*; Tomlinson Holman, *Sound for Film and Television*; EBU R 128; ATSC A/85; ITU-R BS.1770 and BT.1359; the Netflix sound mix specifications; TASA and SAWA loudness standards.

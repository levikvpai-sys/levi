# Film and commercial sound: the rulebook

The working rules of sound for picture, written so they can be applied and checked. Use it three ways: to plan the sound before building, to brief the listening model in review, and to grade the final mix.

Delivery numbers change by broadcaster and platform. When a client or network supplies a spec sheet, the spec sheet wins.

How far each rule was checked (December 2026): the standards bodies' own pages could not be opened, so "confirmed" below means the figure was quoted from the primary document in a search result. The craft rules are attributed where a source was found; the rest are professional consensus. Section 6 marks each delivery figure.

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
- **Build big sounds from layers, each with one job.** A film impact is a build-up, a hit and a tail from different sources: a transient (the crack), a body (the weight) and a tail (the space), with a sub layer for size. Give the sub a quick fade-in and a trimmed tail, and do not over-stack: three layers that each do one thing beat eight.
- **Every sub needs a mid-range partner.** Add harmonics at 200 to 600 Hz to any sub element. Small speakers play little below 100 to 150 Hz, and the ear rebuilds a missing fundamental from its harmonics.
- **Match the tails.** A dry whoosh into a hit with a long echo sounds stitched together. Layers that belong to one event share one space.
- **Vary repeats.** Never play the same sample twice in a row; change level and pitch on each footstep or tick.
- **Foley sells contact.** Feet, cloth and hands are what make an animated or 3D character feel present. Sync them to contact frames.

## 3. Sync

- **Hard effects land on the frame.** An impact belongs on the contact frame. Place by the sound's peak, not its file start.
- **Late is forgiven, early is not.** Sound arriving slightly after picture looks natural, because light outruns sound in the real world. Sound that arrives before its picture looks wrong almost immediately. When unsure, be one frame late, never early.
- **Lip sync tolerance is small.** ITU-R BT.1359 puts detectability at about 45 ms when audio leads and 125 ms when it lags, and acceptability at 90 ms and 185 ms. At 24 fps one frame is about 42 ms, so one frame early is already at the limit.
- **Whooshes lead, hits land.** Start a whoosh before the visual change and put its peak on the cut. Use 1.5 to 3 s for a cut and 4 to 6 s to build anticipation. Pair a pitched riser with a noise riser, and drop into the hit or into silence.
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
- **Duck under speech.** Music and beds drop 6 to 12 dB under dialogue and recover in the gaps, with a release of several hundred milliseconds so the gain does not pump between phrases. Settings and measured depths are in [voiceover.md](voiceover.md).
- **Carve before you duck.** Dip the music 2 to 4 dB around 2.5 to 5 kHz under the voice, and compress the bed gently (1.5:1 to 2:1). Keep voice EQ moves under about 5 dB; bigger boosts bring sibilance.
- **Voice is mono and centred.** Keep everything below about 120 Hz mono as well. Width belongs to ambience, tails and the sides of the music.
- **One low end at a time.** Sub from music and sub from an impact fight each other. Pick which owns the low end at each moment.
- **Contrast makes loud.** A hit feels big because what came before was quiet. A mix that is loud throughout has no big moments.
- **Dynamic range fits the room.** Cinema allows wide range. Television needs less. A phone in a noisy place needs very little: quiet passages vanish.
- **Check in mono.** Many phones and smart speakers sum to mono. Anything that disappears in mono was held together by phase.
- **Check on small speakers.** Phone speakers reproduce almost nothing below about 150 to 200 Hz. If the meaning of a sound lives only in the bass, add a mid-range layer.
- **Fades everywhere.** Every clip gets a short fade in and out; a hard edit clicks.

## 6. Delivery targets

| Destination | Loudness | True peak | How it is measured | Status |
|---|---|---|---|---|
| European broadcast (EBU R 128) | -23.0 LUFS, plus or minus 0.5 | -1 dBTP | whole mix, gated | confirmed |
| European commercials and other short-form (R 128 s1) | -23.0 LUFS, and max short-term loudness -18 LUFS | -1 dBTP | whole mix | confirmed; the short-term limit is what most often fails a spot |
| US broadcast (ATSC A/85, CALM Act) | -24 LKFS, plus or minus 2 | -2 dBTP | commercials on the whole mix, long-form on the dialogue anchor | confirmed from secondary quotes; a 2026 edition exists and was not read |
| Netflix | -27 LKFS, plus or minus 2, dialogue-gated | -2 dBTP | on dialogue, so the full mix sits louder than the number suggests; the stereo fold-down must meet the same figure | confirmed. Do not assume other streamers match: Amazon asks for A/85 |
| YouTube | about -14 LUFS | -1 dBTP | turns louder material down, never turns quiet material up | measured by the community, never published by YouTube |
| Spotify | -14 LUFS | -1 dBTP (-2 if the master is louder than -14) | turns material both down and up | official |
| Apple Music | -16 LUFS | -1 dBTP | with Sound Check on | secondary |
| Instagram, Facebook, TikTok | no published figure | -1 dBTP | sources contradict each other on whether these normalise at all | unverified: -14 LUFS is a convention here, not a platform fact |
| Cinema advertising (SAWA) | 82 Leq(m) maximum | - | a different measure from LUFS | confirmed from an older guideline |
| Cinema trailers (TASA) | 85 Leq(m) maximum | - | voluntary | secondary |
| Theatrical feature | no loudness number; mixed in a calibrated room | - | needs a dub stage | not checked |
| Israeli broadcast | not found | - | ask the broadcaster for its spec sheet | do not assume R 128 |

**For social in 2026:** master to -14 LUFS integrated with a -1 dBTP ceiling. That is right for YouTube and safe everywhere. Whether Reels and TikTok turn a louder master down is unproven, so do not promise the client they do; the only way to know is to upload test files at known loudness and measure the playback.

Technical format for picture work: 48 kHz, 24-bit WAV (industry norm). Deliver stems (dialogue, music, effects) and a music-and-effects mix (M&E) when the film may be re-voiced in another language. Where a broadcaster takes 5.1, every delivered form (5.1, stereo fold-down, mono sum) must meet the target.

Working levels inside a -14 LUFS social master, as craft guides and not standards: speech around -16 to -14 LUFS short-term, music under speech 18 to 20 LU below the voice, music alone around -16 LUFS, ambience 15 to 20 dB under the voice, hits peaking a few dB over speech.

## 7. Commercials

- **The first second decides.** A distinct sound in the first second holds attention as much as the first image does. Do not open on a fade-in.
- **Voice-over is the product.** It is compressed harder and sits further forward than film dialogue. Every word must survive a phone speaker in a kitchen.
- **Sonic logo.** A brand mnemonic runs 2 to 6 seconds, lands on the logo frame and is given clean space: nothing else plays over it. Melodic logos and logos that include the brand name test better (Veritonic scores of 77 against 60, and 69 against 55). Use the same key and timbre in every spot; an owned sound outperforms borrowed music for brand attention (Ipsos).
- **Design for sound off and sound on.** Much social viewing is muted, so the picture and captions must carry the message alone. For viewers with sound on, the audio should add something the picture does not.
- **Hit the end.** The final beat, the logo and the last word of voice-over resolve together. Never fade the music out: cut it to a composed ending and let the last chord ring as a button. On a 30 second spot reach silence by about 29.5 s.
- **Shape by length.** Six seconds is one gesture and the logo. Fifteen is an intro, one lift and a button. Thirty has an intro, a development and an ending.
- **Edit music on the grid.** Pick a tempo whose bars land on the picture's hit points, cut on downbeats with crossfades of 10 to 30 ms, and work from stems so the drums can drop under the voice.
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

Grade each line pass or fail, with a timestamp for every fail. Lines marked M are decided by measurement alone, using the commands in [sound-qc.md](sound-qc.md). Lines marked L need the listening model or a person. Thresholds are working values, not standards.

1. **M** Integrated loudness within 1 LU of the delivery target, true peak at or under the ceiling, measured on the encoded file
2. **M** For a European commercial: max short-term loudness no higher than -18 LUFS
3. **M** No clipping, no DC offset, no unscripted silence of 0.5 s or more under picture
4. **M** Mono fold-down loses no more than 3 LU; phase correlation never sits below 0
5. **M** Every hit lands from 0 to 1 frame after its picture frame, never before; whoosh peaks within a frame of the cut
6. **M** With a 200 Hz high-pass on, every impact and the logo are still clearly there
7. **M** Voice at least 6 LU over the bed wherever it speaks
8. **M** At least one drop of 6 dB or more, or a gap of 150 to 500 ms, before the main hit
9. **M** Transcription of the final mix matches the script word for word
10. **M** Music ends on a composed ending with no fade; silence by duration minus 0.5 s; picture and audio the exact length
11. **L** Every word is easy to follow, not merely present
12. **L** No more than two clear sound elements compete at any moment
13. **L** Perspective matches shot size, and the loudest moment is the one the story needs
14. **L** One consistent sound palette; no sample repeated back to back
15. **L** For a commercial: the first second earns attention, the sonic logo plays in clean space
16. Licence log kept for every generated or sourced sound: tool, plan, date

## 10. Brief for the listening model

The listening model hears a low-rate mono version of the track and cannot measure. Use it for meaning and never for numbers. Run it in two calls, three times over, on clips under about two minutes; keep only findings that two runs agree on, then confirm each with a measurement. The full method is in [sound-qc.md](sound-qc.md).

Call one, with no script attached:

```
Listen to this [15 s commercial / 45 s animated explainer] and write a neutral log of everything you hear, in order. One line per event: MM:SS.s start, MM:SS.s end, layer (voice / music / effect / ambience), what it is. Transcribe all speech exactly. Do not judge anything yet. Say "not sure" where you cannot tell.
```

Call two, with the script, the cue sheet and the measured loudness attached:

```
You are a re-recording mixer reviewing this [15 s commercial / 45 s animated explainer] for [platform]. Attached: the script, the cue sheet of intended sound events with times, and meter readings. Do not estimate any level, loudness or frequency: the meters are attached.

Report only problems, each as: start, end, layer, what you heard, why it is a problem, severity (high / medium / low), confidence (high / medium / low).
1. Words that are hard to catch, and what masks them.
2. Cue-sheet events that are missing, wrong or clearly out of place.
3. Moments where voice, music and effects compete, and which should yield.
4. Stretches of dead silence under picture.
5. Whether the loudest-feeling moment is the right one, and whether anything prepares it.
6. Any sound that does not belong to the same family as the rest.
7. The first second and the ending: does the opening earn attention, does the ending resolve or cut off.
8. Is there a [name an event that is NOT in the film] at around [time]?
Then list the three changes that would help most, in order.
```

Item 8 is a decoy. A run that reports the invented event is discounted.

Treat the answers as a mixer's notes. Sync finer than a second, loudness, peaks and stereo are decided by the meters.

## Sources of these rules

Walter Murch, *In the Blink of an Eye* and his essays on dense clarity and worldizing; Michel Chion, *Audio-Vision*; David Sonnenschein, *Sound Design*; Tomlinson Holman, *Sound for Film and Television*; EBU R 128 and its supplement s1; ATSC A/85; ITU-R BS.1770 and BT.1359; the Netflix sound mix specifications; TASA and SAWA loudness standards; Randy Thom, "Designing a Movie for Sound"; Sound On Sound on library music and ducking; Ableton, Native Instruments and Krotos on trailer impacts; Veritonic and Ipsos research on sonic branding.

# Sound QC: ears for an agent that cannot hear

The governing rule: **measurements can fail a film on their own; a listening model cannot.** The listening model (Gemini) is the primary ear for meaning: what is audible, whether the voice is masked, whether the music fits, whether an effect is missing. It only nominates moments. A number comes from a meter, never from a model.

Every ffmpeg command here was run on ffmpeg 6.1.1 and its option names checked with `ffmpeg -h filter=<name>`. The Python tools in the last table were not run.

## What the listening model can and cannot judge

Gemini reduces audio to one low-rate mono channel and samples video at about one frame per second (per Google's documentation as quoted in search results; the pages themselves were not opened). Users report timestamp drift of several seconds on clips longer than about ten minutes.

| Ask it | Never ask it |
|---|---|
| What is heard, in what order | Loudness, LUFS, dB, true peak, clipping |
| Is a word hard to catch, and what masks it | Stereo width, phase, mono compatibility |
| Does the music fit the picture and the mood | High-frequency detail, noise floor |
| Is an effect obviously missing or wrong | Sync tighter than about a second |
| Does the ending resolve or cut off | Any figure in Hz |

## The protocol, in order

Thresholds are working recommendations built on the delivery targets in the rulebook. A client spec overrides them.

| Pass | Tool | Authority | Fail when |
|---|---|---|---|
| 1 Container | ffprobe | final | no audio stream; sample rate under 44.1 kHz; mono where stereo was intended; audio and video `start_time` differ by more than 40 ms; durations differ by more than 100 ms |
| 2 Loudness | ebur128, loudnorm | final | integrated outside target by more than 1 LU (0.5 for EBU broadcast); true peak over the ceiling; for a European commercial, max short-term over -18 LUFS |
| 3 Defects | astats, silencedetect | final | flat factor above 0 or many samples at full scale; DC offset over 0.001; unscripted silence of 0.5 s or more; nothing above 15 kHz (a low-bitrate source) |
| 4 Stereo | aphasemeter, mono fold | final | mean phase below 0; sustained phase below -0.3; mono fold-down loses more than 3 LU |
| 5 Sync | scene cuts against audio onsets | final to about one frame | a hit more than 2 frames late, or early at all (see the rulebook) |
| 6 Speech | transcription, stem split | final for words, a hint for balance | a scripted word missing or changed; voice less than about 6 LU over the bed while speaking |
| 7 Pictures | spectrogram and waveform read by a vision model | advisory | gaps, hum lines, a brick-walled waveform, a hard low-pass shelf |
| 8 Listening | Gemini, three passes | advisory | a finding counts only when two passes agree within 2 s and a measurement on that window confirms it |

## Commands

```bash
# 1. Streams
ffprobe -v error -show_entries "stream=index,codec_type,codec_name,sample_rate,channels,channel_layout,bit_rate,start_time,duration,r_frame_rate" -of json in.mp4

# 2. Integrated loudness, loudness range, true peak (summary at the end of stderr)
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af ebur128=peak=true:framelog=verbose -f null -

#    Momentary and short-term over time (keys lavfi.r128.M and .S)
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af "ebur128=metadata=1,ametadata=mode=print:file=r128.txt" -f null -

#    The same as JSON
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null -

# 3. Peak, RMS, DC offset, flat factor (clipping), noise floor
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af astats=measure_perchannel=none -f null -

#    Dead air
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af silencedetect=noise=-50dB:d=0.5 -f null -

#    Is there any top end
ffmpeg -hide_banner -nostats -i in.mp4 -af "highpass=f=15000,volumedetect" -vn -f null -

# 4. Phase correlation, -1 to +1
ffmpeg -hide_banner -nostats -i in.mp4 -map 0:a:0 -af "aphasemeter=video=0:phasing=1:angle=90:duration=1,ametadata=mode=print:key=lavfi.aphasemeter.phase:file=phase.txt" -f null -
awk -F= '/phase=/{s+=$2;n++;if(min==""||$2<min)min=$2}END{print "mean",s/n,"min",min}' phase.txt

#    Mono fold-down: compare integrated loudness with the stereo figure
ffmpeg -hide_banner -nostats -i in.mp4 -af "pan=mono|c0=0.5*c0+0.5*c1,ebur128" -vn -f null -

#    Phone-speaker test: does the hit survive without its bass
ffmpeg -hide_banner -nostats -i in.mp4 -af "highpass=f=200,ebur128=peak=true" -vn -f null -

# 5. Picture cuts, then audio onsets after quiet
ffmpeg -hide_banner -nostats -i in.mp4 -vf "select='gt(scene,0.3)',metadata=print:file=cuts.txt" -an -f null -
ffmpeg -hide_banner -nostats -i in.mp4 -af "silencedetect=noise=-40dB:d=0.05" -vn -f null - 2>&1 | grep silence_end

# 7. Pictures for a vision model (one image per 30 to 60 s reads better than one for the film)
ffmpeg -y -i in.mp4 -lavfi "showspectrumpic=s=1920x1080:legend=1:scale=log:fscale=log:drange=100" spec.png
ffmpeg -y -i in.mp4 -filter_complex "showwavespic=s=1920x480:split_channels=1:scale=log" -frames:v 1 wave.png
```

Sync notes: in a test with beeps placed at known times the onsets were reported about 15 ms late, so treat anything inside one frame as on time. `silence_end` finds only sounds that follow quiet; in a dense mix, measure the effect stem alone, or use `librosa.onset.onset_detect` (not tested here).

Always measure the encoded delivery file, not the mix before encoding: AAC moves the peaks.

## The listening passes

1. **Describe before judging.** First call, with no script: ask for a neutral timestamped log of everything heard (`MM:SS`, layer, what it is).
2. **Then compare.** Second call: give the script, the cue sheet and the measured numbers, and ask only for differences.
3. **Ask for evidence.** Each finding carries start, end, layer (voice, music, effects, ambience), what was heard, severity and confidence. Drop findings with no evidence.
4. **Ask comparisons and yes or no.** "Is the voice harder to follow at 0:42 than at 0:10?" works. "How loud is the music?" does not.
5. **Three independent passes.** Keep what recurs in two.
6. **One decoy.** Ask about an event that is not in the film. If the model finds it, discount that pass.
7. **Short clips.** Under about two minutes per call. Send audio alone for sound questions and video for picture-fit questions.

The ready-made brief is in section 10 of [film-sound-rulebook.md](film-sound-rulebook.md).

## Optional tools

| Tool | Use | Size | CPU |
|---|---|---|---|
| faster-whisper | word timestamps, script against delivery | small wheel, models 75 MB to 3 GB | yes |
| Demucs, or a connected stem splitter | split voice from the rest to measure voice over bed | torch about 540 MB plus models | yes, slow |
| pyloudnorm | second opinion on loudness | tiny | yes |
| librosa | onsets, tempo, spectral shape | small plus numpy, scipy, numba | yes |
| laion-clap | "is there a whoosh at 0:12" scored against text | about 2 GB checkpoint | yes |
| DNSMOS, NISQA, UTMOS | predicted speech quality | small | yes |

The speech-quality predictors are trained on 16 kHz speech: run them on the voice stem, never on the full mix. Stem splitting bleeds, so voice-over-bed figures from it are good to about 2 dB.

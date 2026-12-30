# Listening and measurement

Compare the same text and cue window. Keep raw takes and gain-matched listening copies separate. Label A and B without telling the listener which is edited. Ask “What changed their mind?” and “Where did you first hear it?” before explaining the intended emotion.

1. Mark first audible effort, first word, decision point, last word and tail. Measure the actual time from one phrase ending to the next starting. Separate silence, breath and visible action. Check quiet consonants by ear before trimming.
2. For pacing, divide spoken syllables by elapsed seconds, then separately by articulation seconds excluding pauses and breaths. Use the same counting convention. Compare before and after the turn. Averages can hide a rush followed by a long look.
3. With a pitch tracker, compare voiced F0 contours around the stressed vowel and tail against this speaker. Check octave jumps and omit unreliable unvoiced regions. Compare phrase levels and peak headroom. Use the production loudness target. Short clips can give unstable integrated readings.
4. If FFmpeg is available, this read-only check reports integrated loudness and true peak. Use the whole scene too. It does not measure pitch or identify breaths.

```bash
ffmpeg -hide_banner -nostats -i "take.wav" -af ebur128=peak=true -f null -
```

Keep a short record for reproducible pickups.

```text
Cue / exact words / neighboring action
Speaker / authorized reference ID or hash / accent anchors
Before / trigger / changed action / direction
Take / actor session or engine revision, mode, seed and settings
Source ranges / breath kept / cut and gap / processing
Onsets / articulation and pause lengths / pitch movement / level and peak
In-context preference / word and identity checks / remaining doubt
```

## Evidence and limits

- [Comparison of prosodic properties between read and spontaneous speech material](https://doi.org/10.1016/0167-6393(91)90039-V) found differences in grouping, stress placement and pause locations. Check where the thought breaks before adding pauses.
- [Schewski and colleagues, systematic review of acoustic correlates of emotion and stress](https://doi.org/10.1371/journal.pone.0328833) reports variability across conditions. Use pitch, rate and intensity as clues alongside listening. There is no universal threshold for panic or authenticity.
- [Gary Terzza's performance demonstration](https://www.youtube.com/watch?v=KLhyYwvHT00) informed the lighter emphasis exercise in the project notes. Treat it as coaching advice.
- [FFmpeg audio filters](https://ffmpeg.org/ffmpeg-filters.html#ebur128-1) describes the level meter. [VoxCPM2 documentation](https://voxcpm.readthedocs.io/en/latest/models/voxcpm2.html) is one example of voice conditioning. Check the installed wrapper before combining style instructions and transcript continuation.

In one seven-syllable audition the annoyed reading measured 4.59 syllables per articulation second against 5.24 for the original. The listener still heard annoyance. Use those numbers as an example of how to compare takes, never as a target.

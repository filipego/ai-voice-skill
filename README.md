# AI Voice Skill

**Speech direction for Codex and Claude Code.** Give the assistant a line and the moment around it. It helps you decide what the speaker wants, where their thinking changes, and how to hear that change in a performance.

Take the line **“You left the light on.”**

| What just happened | Direction for the next take |
| --- | --- |
| Footsteps stopped outside the door. | Stop your partner from opening it. Keep the warning low and quick. Catch on “light” as you listen for the next step. |
| You came home expecting an empty house. | Let “you” lift when you realize someone waited up. Spend the rest of the breath on a quiet thank-you without changing the words. |

The same approach works for a game character, an audiobook narrator, a human actor recording pickups or a synthetic voice that sounds like it's reading a script.

## Install

The [skill](speech-direction/SKILL.md) and its two reference files are Markdown. **No npm, Python, API key or audio model is required for direction.** Audio rendering and playback depend on the tools available to your assistant.

[Download the ZIP](https://github.com/filipego/ai-voice-skill/archive/refs/heads/main.zip), extract it and copy the inner **speech-direction** folder, including **references**, into the location you want.

| Assistant | All projects | One project, relative to its root | Invoke |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/speech-direction/` | `.agents/skills/speech-direction/` | `$speech-direction` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/speech-direction/` | `.claude/skills/speech-direction/` | `/speech-direction` |

Or use a macOS or Linux terminal. This installs for both assistants and skips existing copies.

```sh
git clone https://github.com/filipego/ai-voice-skill.git
cd ai-voice-skill
for base in "$HOME/.agents/skills" "$HOME/.claude/skills"; do
  mkdir -p "$base"
  if [ ! -e "$base/speech-direction" ]; then
    cp -R speech-direction "$base/"
  fi
done
```

Start a fresh session and type the invocation above. If it doesn't appear, confirm that `SKILL.md` sits directly inside `speech-direction/`. For updates, run `git pull --ff-only` in your clone and copy the updated folder after saving any local edits.

## Try it in a chat

Start with the invocation for your assistant, then paste this prompt.

> The pilot has been talking to a dead radio for an hour. A voice just answered, but the passengers are asleep. The line is “Can you hear me? Can you hear me?” Keep the words. Give me a continuous take and a pickup plan. Write a short actor direction and a separate TTS instruction. Tell me what to listen for.

A useful first direction might be *“Test the connection quietly. When the reply fades, spend the last of your air trying to hold them there without waking anyone.”* For the pickup, record both questions again and try replacing only the second. Keep the original inhale if it carries the fear of losing contact.

For a review, attach two takes and an approved voice reference if your assistant supports audio. Ask it to compare them with the preceding and following lines at matched listening levels. Check the words, accent, timing, breaths and edits. If the assistant cannot listen, audition them yourself. A loudness reading can't tell you which take feels honest.

See [worked examples and fixes for mechanical readings](speech-direction/references/auditions.md) and the [listening checklist, measurement commands and research](speech-direction/references/checks.md).

## Audio tools we used

Our local setup ran on an Apple Silicon Mac. Pick one engine for a first audition. You can also take the direction straight to a recording session or use another speech system.

| Job | Tools and exact model builds | How we used them |
| --- | --- | --- |
| Recent dialogue and pickups | [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) · [MLX bf16](https://huggingface.co/mlx-community/VoxCPM2-bf16) | Kept the reference voice fixed and changed the acting instruction. Compared whole lines against edits. |
| Casting and expressive alternatives | [Fish Audio](https://fish.audio/) · [Drama 3 unofficial MLX 3-bit conversion](https://huggingface.co/mlx-community/fish-audio-drama-3-3bit) | Paired a clean recording with its exact transcript. Tried inline cues such as `[whispering]` in the new text. |
| Designing an original voice | [Qwen3-TTS VoiceDesign](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign) · [MLX bf16](https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-VoiceDesign-bf16) | Described the voice, auditioned unrelated lines and saved a clean reference. |
| Alternate reactions | [Chatterbox Turbo](https://huggingface.co/ResembleAI/chatterbox-turbo) · [MLX fp16](https://huggingface.co/mlx-community/chatterbox-turbo-fp16) | Tried short reactions and checked that the speaker still matched across cuts. |
| Local inference | [Python](https://www.python.org/), [MLX](https://github.com/ml-explore/mlx), [MLX Audio](https://github.com/Blaizzy/mlx-audio) | Loaded models and varied seeds locally. Our environment used MLX Audio 0.6.13 and MLX 0.33.0. |
| Editing and checking | [NumPy](https://numpy.org/), [SciPy](https://scipy.org/), [SoundFile](https://python-soundfile.readthedocs.io/), [librosa](https://librosa.org/), [FFmpeg](https://ffmpeg.org/download.html) | Joined clips, resampled to 24 kHz mono WAV for review, checked pitch and timing, and measured loudness and true peak. |

## Optional local audio example

On Apple Silicon, follow the linked MLX Audio and model setup instructions. In a Python environment with MLX Audio's TTS dependencies, NumPy and SoundFile, put a clean, authorized single-speaker recording named `reference.wav` in a new working directory. The first run can download large model files. Run this Python example there to make one VoxCPM2 audition at the model's native sample rate.

```python
import mlx.core as mx
import numpy as np
import soundfile as sf
from mlx_audio.tts.utils import load_model

model = load_model("mlx-community/VoxCPM2-bf16")
mx.random.seed(7)
parts = model.generate(
    text="Can you hear me? Can you hear me?",
    ref_audio="reference.wav",
    instruct="Quietly test the radio. The signal fades. Rush the second question in a frightened whisper.",
    inference_timesteps=16,
    cfg_value=2.0,
)
audio = np.concatenate([np.asarray(p.audio).reshape(-1) for p in parts])
with sf.SoundFile("take-07.wav", mode="x", samplerate=model.sample_rate, channels=1) as out:
    out.write(audio)
```

Change the seed and output name together for another take. For Fish Drama 3, replace the model load and generation block above with the following. Put the exact words spoken in the reference recording in `reference.txt`. Keep the imports and the audio export lines.

```python
from pathlib import Path

model = load_model("mlx-community/fish-audio-drama-3-3bit")
mx.random.seed(7)
parts = model.generate(
    text="[whispering] Can you hear me? [urgent] Can you hear me?",
    ref_audio="reference.wav",
    ref_text=Path("reference.txt").read_text(encoding="utf-8").strip(),
)
```

Listen for spoken tags, altered words and accent drift. Keep cues out of the transcript and subtitles. For level checks, use the [FFmpeg example](speech-direction/references/checks.md) with the filename you saved.

Use original voices or recordings authorized for your intended use. Review the terms for your chosen model and checkpoint before publishing audio. This repository contains instructions and examples only. It includes no voices, recordings, weights, credentials or project assets.

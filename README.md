# AI Video Translation with Lip Sync

> Translate a video into other languages while keeping the original speaker's voice and syncing their lips to the new audio. One Google Colab notebook, five open-source models chained together.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Idf7RhIW5tEVM7g0syup7XUJqV89KjdU?usp=sharing)
![Stars](https://img.shields.io/github/stars/pranauv1/AI-Video-Translation?style=flat)
![Forks](https://img.shields.io/github/forks/pranauv1/AI-Video-Translation?style=flat)

**Status:** Archived, no longer maintained. Forks are welcome.

**Built:** 2023

**Stack:** Python, Jupyter / Google Colab, OpenAI Whisper, Google Translate, Coqui XTTS v2, video-retalking, Wav2Lip

<!-- Add a before/after demo GIF here, e.g. ![Demo](demo.gif). It is the single most effective thing you can add. -->

## What it does

Upload a video, pick a target language, and get back the same video where the speaker appears to speak that language, in their own voice, with matching lip movements.

## How it works

```mermaid
flowchart LR
    A[Upload video] --> B[Extract audio and transcribe<br/>OpenAI Whisper]
    B --> C[Translate text<br/>Google Translate]
    C --> D[Voice cloning TTS<br/>Coqui XTTS v2]
    D --> E[Lip sync<br/>video-retalking / Wav2Lip]
    E --> F[Translated video]
```

| Step | Task | Tool |
|---|---|---|
| 1 | Upload the video | Colab |
| 2 | Extract audio and transcribe it | OpenAI Whisper |
| 3 | Translate the transcript | Google Translate |
| 4 | Synthesize the translation in the original speaker's voice (voice cloning) | Coqui TTS (XTTS v2) |
| 5 | Sync the lips to the new audio | OpenTalker video-retalking or Wav2Lip |

Links to each upstream repository are inside the notebook.

## What this project demonstrates

- **Multimodal AI pipelines:** speech-to-text, machine translation, voice cloning and video generation combined into one working workflow.
- **Integrating and evaluating open-source models:** I compared lip-sync options (video-retalking and Wav2Lip) and upgraded the TTS stage to XTTS v2.
- **Shipping something people use:** the notebook is open source and has been starred and forked by other developers.

## Run it

1. Click the **Open in Colab** badge above.
2. Set the runtime to **GPU** (Runtime → Change runtime type).
3. Run the cells in order and upload your video when prompted.

## Limitations

- Works best with a single, clearly visible speaker and clean audio.
- Output quality depends on the upstream models, and results vary by language.
- Runs on a Colab GPU session, so long videos may hit session limits.
- Not maintained. Model repositories and dependencies may have changed since this was built.

## Responsible use

Voice cloning and lip sync can be misused. Only use this on videos where you have the speaker's permission, and disclose that the result is AI-generated when you publish it.

## Credits

This project wires together the following open-source work. See each project for its own license:
[OpenAI Whisper](https://github.com/openai/whisper), [Coqui TTS](https://github.com/coqui-ai/TTS), [video-retalking](https://github.com/OpenTalker/video-retalking), [Wav2Lip](https://github.com/Rudrabha/Wav2Lip).

## License

Released under the [MIT License](LICENSE). Note that the models used by the notebook have their own licenses, which may restrict commercial use.

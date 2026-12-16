---
tool: "WhisperX"
title: "WhisperX"
themes: [frameworks-tooling, rag-context]
type: "Library + CLI (Python)"
url: https://github.com/m-bain/whisperX
pricing_model: "Open-source (BSD-2-Clause), free; runs on your own GPU or CPU. Speaker diarization uses a gated Hugging Face model (free account, CC BY 4.0, attribution required)"
llm_cost: "Built-in — no LLM; local speech models (Whisper via faster-whisper, wav2vec2 alignment, pyannote VAD and diarization). Cost = hardware time; a free Hugging Face read token is required for diarization"
objectives: [production]
family: "Speech-to-text & transcription"
eco_icons: "🔓"
llm_cost_icons: "🟢"
summary: "Open-source (BSD-2) Python pipeline around Whisper for long audio: VAD-cut batched transcription (faster-whisper), word-level timestamps by wav2vec2 forced alignment, optional pyannote speaker labels. Peer-reviewed method (INTERSPEECH 2023), local, no LLM. ⚠️ GPU advised (README: <8 GB for large-v2); '70x realtime' self-reported without stated hardware; diarization 'far from perfect'; numbers like '£13.60' get no timestamp; one maintainer"
---

# WhisperX

**In one sentence** — Python library and CLI that runs Whisper speech recognition on long recordings in batches cut by voice activity detection, then aligns every word to the audio and can label speakers, entirely on your own machine.

## Type & integration
- **Install**: `pip install whisperx` or `uvx whisperx` (Python 3.10–3.13, torch 2.8). GPU use needs the CUDA 12.8 toolkit; `--device cpu --compute_type int8` runs on CPU and on macOS. Optional `whisperx[fast]` (Numba) speeds up alignment, stated as 30–100x on long files.
- **Pipeline**:
  1. **VAD Cut & Merge**: voice activity detection (pyannote by default, Silero as an option) cuts the audio into speech segments, which are transcribed in one batched pass by Whisper through faster-whisper/CTranslate2, without Whisper's own timestamps.
  2. **Forced alignment**: a language-specific wav2vec2 phoneme model aligns each word to the audio. Default models exist for English, French, German, Spanish and Italian (torchaudio); other languages use Hugging Face models listed in `alignment.py` or one you supply and test.
  3. **Diarization** (optional, `--diarize`): pyannote `speaker-diarization-community-1` assigns a speaker ID to each word; `--min_speakers`/`--max_speakers` constrain it.
  4. **Interleaved context** (optional, `--interleaved_context`): carries the previous segment's text into the batched pass to improve punctuation and proper nouns (Bain & Bain, arXiv:2608.31170).
- **Outputs**: segments and words with timestamps and speaker labels (Python), subtitle and text files (CLI). CLI default model: `small`; the README examples use `large-v2`.
- **Hosted option**: third-party Replicate deployments are linked from the README for people without a GPU; they are not run by the project and are billed by Replicate.

## Pricing model
- **Open-source, BSD-2-Clause** (LICENSE + GitHub API), free. Personal repository of Max Bain (University of Oxford VGG); 26,793 stars on 2026-12-14; latest PyPI release 3.8.6 (2026-05-25), 3.8.7rc1 pre-release (2026-06-26); commits on the main branch until 2026-11-21; 239 open issues.
- **Diarization model**: `pyannote/speaker-diarization-community-1` is gated on Hugging Face (accept its conditions with a free account) and licensed CC BY 4.0 by pyannoteAI, so attribution is required.
- **Sponsorship**: the README opens with a sponsored block for Recall.ai's paid meeting-transcription API; this is advertising, not a WhisperX feature.

## LLM cost
- **🟢 No LLM**: every stage is a local speech model; nothing is sent to a model vendor. The `--hf_token` is a free Hugging Face read token to download the gated pyannote model, not a billed key.
- **Hardware cost**: the README states under 8 GB of GPU memory for `large-v2` with `beam_size=5` and "70x realtime" transcription with `large-v2`, without naming the GPU; the paper reports a twelve-fold speed-up from batching. CPU runs are possible but their speed is not documented. Memory can be reduced with a smaller batch, a smaller model or `int8`, the last two at some cost in accuracy (README).
- **Downstream**: transcripts are usually fed to an LLM (summaries, RAG, agent memory); that cost depends on the transcript length and the consuming system, not on WhisperX.

## What it's for
Transcribing long recordings (meetings, interviews, talks, videos) locally with word-level timestamps and speaker labels, for subtitles, searchable archives, RAG over spoken content or agent memory, when recordings must not leave the organisation or a per-minute API price adds up.

## Notes
- **Evidence**: the method is peer-reviewed (Bain, Huh, Han, Zisserman, "WhisperX: Time-Accurate Speech Transcription of Long-Form Audio", INTERSPEECH 2023, arXiv:2303.00747), and the README reports first place in the Ego4D transcription challenge. The "70x realtime" figure is the project's own, and the benchmarking code listed in the README's TODO is not published.
- **Stated limits (README)**: words without characters in the alignment model's dictionary, such as "2014." or "£13.60", get no timing; overlapping speech is handled poorly; diarization is "far from perfect"; a language-specific wav2vec2 model is needed for alignment. Whisper-based transcription can still mangle proper nouns and product names; check them before quoting.
- **Divergence from Whisper**: batching disables Whisper's own timestamps and sets `condition_on_prev_text` to false by default (to reduce hallucination), so output can differ from OpenAI's reference implementation.
- **Maintenance**: one maintainer; the README says the project is "already diverging from the original research scope". Heavy dependency stack (torch, pyannote-audio, transformers, CTranslate2).
- **Alternatives**: faster-whisper alone when word timestamps and speaker labels are not needed (lighter install); OpenAI's reference Whisper for exact reference behaviour; hosted speech-to-text APIs when no GPU is available and recordings may leave the organisation (prices not verified here). Meeting-platform bots that read each participant's own audio stream avoid diarization errors but are paid services. [Graphify](graphify.md) uses faster-whisper to transcribe audio and video locally before building its graph.

## Source
https://github.com/m-bain/whisperX (README, LICENSE, `pyproject.toml`, `whisperx/asr.py`, `whisperx/__main__.py`) · GitHub API `repos/m-bain/whisperX` and `releases/latest` · PyPI `whisperx` JSON · arXiv API for 2303.00747 and 2608.31170 · Hugging Face API `pyannote/speaker-diarization-community-1`. *(verified on 2026-12-14)*

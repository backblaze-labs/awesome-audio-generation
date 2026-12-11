# Awesome Audio Generation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

![Abstract illustration of AI audio generation systems](assets/readme-hero.png)

A curated list of AI audio generation APIs, SDKs, and production-ready tools — covering text-to-speech, music generation, and sound design. Focused on services developers can integrate today.

Maintained by [Backblaze](https://www.backblaze.com).

### Related Lists

- [Awesome Image Generation](https://github.com/backblaze-labs/awesome-image-generation)
- [Awesome Video Generation](https://github.com/backblaze-labs/awesome-video-generation)
- [Awesome ML Data Pipelines](https://github.com/backblaze-labs/awesome-ml-data-pipelines)
- [Awesome Multimodal Data](https://github.com/backblaze-labs/awesome-multimodal-data)
- [Awesome Agent Infrastructure](https://github.com/backblaze-labs/awesome-agent-infrastructure)
- [Awesome Physical AI](https://github.com/backblaze-labs/awesome-physical-ai)

## Contents

- [Text-to-Speech APIs](#text-to-speech-apis)
- [Music and Sound Generation APIs](#music-and-sound-generation-apis)
- [Open Source TTS Models](#open-source-tts-models)
- [Open Source Music and Audio Models](#open-source-music-and-audio-models)
- [Audio Processing](#audio-processing)
- [Voice Agent Frameworks](#voice-agent-frameworks)
- [Real-Time Audio Infrastructure](#real-time-audio-infrastructure)
- [GPU Cloud Providers](#gpu-cloud-providers)
- [Evaluation and Observability](#evaluation-and-observability)
- [Templates and Example Projects](#templates-and-example-projects)

---

## Text-to-Speech APIs

> Commercial TTS APIs with hosted inference and developer SDKs.

- **[Amazon Polly](https://aws.amazon.com/polly)** – Neural TTS with SSML support, accessible through any AWS SDK. [Docs](https://docs.aws.amazon.com/polly/latest/dg/) | SDK: Python, Node, Java, .NET, Go, Ruby, PHP
- **[Cartesia](https://cartesia.ai)** – Ultra-low latency Sonic model family with WebSocket multiplexing. [Docs](https://docs.cartesia.ai) | SDK: [Python](https://github.com/cartesia-ai/cartesia-python)
- **[Deepgram](https://deepgram.com)** – Aura TTS model with WebSocket streaming. Also offers a Voice Agent API bundling STT + TTS + LLM orchestration. [Docs](https://developers.deepgram.com/docs/text-to-speech) | SDK: Python, JavaScript, .NET, Go
- **[ElevenLabs](https://elevenlabs.io)** – Industry-leading TTS with voice cloning, multilingual support, and streaming. Flagship eleven_v3 model. [Docs](https://elevenlabs.io/docs/overview/intro) | SDK: [Python](https://github.com/elevenlabs/elevenlabs-python), JavaScript, Flutter, Swift, Kotlin
- **[Fish Audio](https://fish.audio)** – Hosted TTS and voice cloning API backed by the open-source Fish Speech model. S2 Pro supports 80+ languages, voice cloning from 15s of audio, WebSocket streaming. Python and JavaScript SDKs. [Docs](https://docs.fish.audio) | SDK: [Python](https://github.com/fishaudio/fish-audio-python), JavaScript
- **[Gemini TTS (Google)](https://ai.google.dev/gemini-api/docs/speech-generation)** – Gemini 2.5 Flash/Pro TTS and Gemini 3.1 Flash TTS via the Gemini API. 30 voices, 100+ languages, natural language style control, audio tags ([whispers], [laughs]), multi-speaker (2 voices). Separate from Google Cloud TTS. [Docs](https://ai.google.dev/gemini-api/docs/speech-generation) | SDK: Python, JavaScript
- **[Google Cloud TTS](https://cloud.google.com/text-to-speech)** – 380+ voices across 75+ languages. Chirp 3 HD voices available. [Docs](https://docs.cloud.google.com/text-to-speech/docs) | SDK: Python, Java, Node, Go, Ruby, PHP, C#
- **[Gradium](https://gradium.ai)** – Real-time voice AI API with streaming text-to-speech and speech-to-text, semantic turn detection, live speech-to-speech translation, instant voice cloning, and voice design from a text prompt; English, French, German, Spanish, Portuguese. [Docs](https://docs.gradium.ai) | SDK: [Python](https://github.com/gradium-ai/gradium-py)
- **[Hume AI (Octave)](https://www.hume.ai)** – LLM-trained TTS that understands context and emotion. Octave 2 supports 11+ languages. Also includes EVI for voice agents. [Docs](https://dev.hume.ai/docs/text-to-speech-tts/overview) | SDK: Python, TypeScript, .NET
- **[Inworld TTS](https://inworld.ai/tts-api)** – Commercial TTS API ranked. [Docs](https://docs.inworld.ai/tts/tts)
- **[LMNT](https://www.lmnt.com)** – Ultra-low latency TTS. Voice cloning with 5 seconds of audio. [Docs](https://docs.lmnt.com) | SDK: [Python](https://github.com/lmnt-com/lmnt-python), [Node](https://github.com/lmnt-com/lmnt-node)
- **[Microsoft Azure Speech](https://azure.microsoft.com/en-us/products/ai-services/ai-speech)** – HD voices GA since March 2025. SSML for fine-grained control. Also includes STT and speaker recognition. [Docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/) | SDK: C#, C++, Python, Java, JavaScript, Go, Swift
- **[MiniMax Audio](https://platform.minimax.io)** – Commercial TTS and voice cloning API. Speech-2.8-HD model supports 40+ languages and 7 emotion modes. Voice cloning from 10s reference clip via REST API. [Docs](https://platform.minimax.io/docs/guides/speech-voice-clone)
- **[Murf AI](https://murf.ai)** – 150+ voices, 35+ languages, 20 speaking styles. Murf Falcon for low-latency voice agents. [Docs](https://murf.ai/api/docs) | SDK: [Python](https://github.com/murf-ai/murf-python-sdk)
- **[OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech)** – tts-1, tts-1-hd, and gpt-4o-mini-tts models plus a Realtime API (WebSocket/WebRTC) for low-latency streaming speech. [Docs](https://platform.openai.com/docs/api-reference/audio/createSpeech) | SDK: Python, Node
- **[Play.ht](https://play.ht)** – Streaming TTS with PlayDialog (multi-voice dialogue) and Play3.0-mini (multilingual). [Docs](https://docs.play.ht/reference/api-getting-started) | SDK: [Python](https://github.com/playht/pyht), [Node](https://github.com/playht/text-to-speech-api)
- **[Qwen3 TTS](https://qwen3tts.com/)** – Ultra-low latency (97ms) multilingual AI text-to-speech demo supporting 17 voices across 10 languages and Chinese dialects.
- **[Resemble AI](https://www.resemble.ai)** – Custom voice cloning specialist. Also publishes the open-source Chatterbox TTS model. [Docs](https://docs.resemble.ai) | SDK: [Python](https://github.com/resemble-ai/resemble-python), [Node](https://github.com/resemble-ai/resemble-node)
- **[Speechify](https://speechify.ai)** – Streaming TTS API built on Speechify's own SIMBA models. SIMBA 3.5 supports 48 languages. SSML with emotion control, word-level timestamps, and voice cloning on paid plans. Free tier available. [Docs](https://docs.speechify.ai) | SDK: [Python](https://github.com/speechify-ai/sdk-python), [TypeScript](https://github.com/speechify-ai/sdk-typescript)
- **[WellSaid Labs](https://www.wellsaid.io)** – Enterprise-focused TTS. Major API upgrade June 2025 with 50% cost reduction. [Docs](https://docs.wellsaidlabs.com/docs/getting-started)
- **[xAI Grok TTS](https://x.ai/api/voice)** – Commercial TTS API launched April 2026. 5 expressive voices, 20 languages, inline speech tags (laughter, whispers), WebSocket streaming, and voice cloning via custom-voices endpoint. $4.20/1M chars. [Docs](https://docs.x.ai/developers/model-capabilities/audio/voice) | SDK: [Python](https://github.com/xai-org/xai-sdk-python)

## Music and Sound Generation APIs

> Hosted APIs for music, background audio, and sound-effect generation.

- **[Beatoven.ai](https://www.beatoven.ai)** – Royalty-free background music from text/mood descriptions. REST API with Python SDK. [Docs](https://github.com/Beatoven/public-api) | SDK: Python
- **[Google Lyria](https://ai.google.dev/gemini-api/docs/music-generation)** – Music generation models in the Gemini API (Lyria 3 Clip and Lyria 3 Pro in preview, Lyria 3.5 for longer songs, experimental Lyria RealTime for streaming) producing 44.1 kHz stereo audio from text or images. Python, JavaScript, Go, and Java SDKs. SDK: Python, JavaScript, Go, Java
- **[Soundraw](https://soundraw.io)** – Enterprise/B2B royalty-free music generation. Up to 1000 songs/month via API. [Docs](https://discover.soundraw.io/api)
- **[Stability AI (Stable Audio)](https://stability.ai/stable-audio)** – Commercial Stable Audio 2.5 model for music and sound generation. Also available on Replicate and fal.ai.
- **[Suno](https://suno.com)** – Leading music generation (V5 model). No official public API as of early 2026; beta/partner access only.
- **[Udio](https://www.udio.com)** – Music generation with v1.5 and v1.5 Allegro models. Developer portal available; limited public docs.

## Open Source TTS Models

> Open-weight speech-synthesis models you can run locally or self-host.

- **[Bark (Suno)](https://github.com/suno-ai/bark)** – Generative text-to-audio (speech, music, sound effects). GPT-style + EnCodec architecture. [Docs](https://huggingface.co/suno/bark)
- **[OpenVoice](https://github.com/myshell-ai/OpenVoice)** – Instant voice cloning by MIT + MyShell. V2 clones tone color across multiple languages. [Docs](https://huggingface.co/myshell-ai/OpenVoiceV2)
- **[Fish Speech / FishAudio S1](https://github.com/fishaudio/fish-speech)** – SOTA multilingual TTS with fine-grained emotion control. 13+ languages. Zero-shot voice cloning with 10-30s reference. [Docs](https://huggingface.co/fishaudio/fish-speech-1.5)
- **[Chatterbox (Resemble AI)](https://github.com/resemble-ai/chatterbox)** – SOTA open-source TTS. Outperformed ElevenLabs in blind tests (63.75% preference). 1M+ HF downloads. Includes Perth neural watermarking. [Docs](https://huggingface.co/ResembleAI/chatterbox) | SDK: Python
- **[Tortoise TTS](https://github.com/neonbjb/tortoise-tts)** – Multi-voice, high-quality TTS with autoregressive + diffusion decoders. Excellent for voice cloning. SDK: Python
- **[F5-TTS](https://github.com/SWivid/F5-TTS)** – Flow-matching zero-shot voice cloning. 335M params, trained on 95k hours. English and Chinese.
- **[MeloTTS](https://github.com/myshell-ai/MeloTTS)** – Fast, CPU-capable multilingual TTS. English, Spanish, French, Chinese, Japanese, Korean. SDK: Python
- **[Kokoro TTS](https://github.com/hexgrad/kokoro)** – 82M param model, top-ranked on TTS Arena. ~210x real-time on RTX 4090. 8 languages, 26 voices. [Docs](https://huggingface.co/hexgrad/Kokoro-82M) | SDK: Python
- **[StyleTTS2](https://github.com/yl4579/StyleTTS2)** – Style diffusion + adversarial training. Achieves human-level MOS on LJSpeech. Architecture basis for Kokoro. [Docs](https://huggingface.co/yl4579/StyleTTS2-LJSpeech)
- **[Piper TTS](https://github.com/OHF-Voice/piper1-gpl)** – Fast local TTS that runs on CPU. ~60MB ONNX-based, designed for edge/IoT. Original repo archived; active at OHF-Voice. [Docs](https://rhasspy.github.io/piper-samples/)
- **[Coqui TTS / XTTS-v2](https://github.com/idiap/coqui-ai-TTS)** – 17 languages, <200ms streaming latency, zero-shot voice cloning. Company closed Dec 2023; IDIAP maintains the fork. [Docs](https://huggingface.co/coqui/XTTS-v2) | SDK: Python
- **[ChatTTS](https://github.com/2noise/ChatTTS)** – Conversational TTS with multi-speaker synthesis, prosody control, and emotion tags (laughter, pauses). pip install. 39k stars. Code AGPL-3.0; model weights CC-BY-NC-4.0 (non-commercial). [Docs](https://huggingface.co/2Noise/ChatTTS) | SDK: Python
- **[CosyVoice (FunAudioLLM)](https://github.com/FunAudioLLM/CosyVoice)** – Alibaba/FunAudioLLM multilingual TTS. CosyVoice2 streaming at 150ms latency; CosyVoice3 (Dec 2025) adds RL-tuned voice quality. 9+ languages, zero-shot cloning. [Docs](https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B) | SDK: Python
- **[Dia (Nari Labs)](https://github.com/nari-labs/dia)** – 1.6B-param dialogue TTS. Generates multi-speaker audio with nonverbal cues (laughter, sighs) in one pass. Voice cloning via audio prompt. Apache-2.0. [Docs](https://huggingface.co/nari-labs/Dia-1.6B) | SDK: Python
- **[Higgs Audio](https://github.com/boson-ai/higgs-audio)** – Boson AI expressive multi-speaker speech models. Repo code is Apache-2.0; model weights are licensed separately (v2: Boson community license based on Llama 3; v3, now Higgs TTS 3: research and non-commercial). Hosted API available. [Docs](https://docs.boson.ai/models/higgs-tts/overview) | SDK: Python
- **[IndexTTS](https://github.com/index-tts/index-tts)** – Zero-shot TTS with duration control and emotion-timbre disentanglement. IndexTTS-2 adds multilingual support (Chinese, English, Japanese, Spanish). Bilibili model license. [Docs](https://index-tts.github.io/)
- **[Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts)** – CPU-friendly text-to-speech with voice cloning and audio streaming, via pip install pocket-tts, a Python API, and a CLI. Supports English, French, German, Portuguese, Italian, Spanish, and Dutch. SDK: Python
- **[MOSS-TTS (OpenMOSS)](https://github.com/OpenMOSS/MOSS-TTS)** – Open-source TTS model family (Apache-2.0). Five variants covering voice cloning, dialogue, voice design, realtime streaming, and sound effects. 20 languages; MOSS-TTS-Nano runs on 4 CPU cores. Launched Feb 2026. [Docs](https://huggingface.co/collections/OpenMOSS/moss-tts-family) | SDK: Python
- **[Orpheus-TTS](https://github.com/canopyai/Orpheus-TTS)** – Llama-3B-based TTS with guided emotion tags (laughter, sighs, etc.), zero-shot voice cloning, and 200ms streaming latency. Trained on 100k hours of English speech. [Docs](https://huggingface.co/canopylabs/orpheus-3b-0.1-ft) | SDK: Python
- **[OuteTTS](https://github.com/edwko/OuteTTS)** – Extends any LLM with TTS via a pure-language-model approach. 0.6B and 1B variants. One-shot voice cloning, multilingual, no phoneme pre-processing required. Backends for CUDA, ROCm, Metal, Vulkan. [Docs](https://huggingface.co/OuteAI/OuteTTS-1.0-1B) | SDK: Python
- **[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** – Alibaba Cloud open-source TTS series (0.6B–1.7B). Voice cloning from 3s reference, free-form voice design, 97ms streaming latency. 10 languages. [Docs](https://huggingface.co/collections/Qwen/qwen3-tts) | SDK: Python
- **[TADA (Hume AI)](https://github.com/HumeAI/tada)** – Open-source speech-language model (1B/3B) with 1:1 text-acoustic alignment. Zero content hallucinations, RTF 0.09 (5x faster than comparable LLM-TTS), 10 languages. Weights under Llama 3.2 license; code MIT. [Docs](https://huggingface.co/HumeAI/tada-3b-ml) | SDK: Python
- **[VibeVoice (Microsoft)](https://github.com/microsoft/VibeVoice)** – MIT open-source TTS family (1.5B) for long-form multi-speaker conversational audio up to 90 min. Next-token diffusion at 7.5 Hz. ICLR 2026 Oral. Also ships a Realtime-0.5B streaming variant. [Docs](https://microsoft.github.io/VibeVoice/)
- **[VoxCPM2 (OpenBMB)](https://github.com/OpenBMB/VoxCPM)** – 2B tokenizer-free diffusion-AR TTS. Voice Design (voice from text description), controllable cloning, 30 languages, 48kHz stereo. Streaming API support. [Docs](https://huggingface.co/openbmb/VoxCPM2-2B) | SDK: Python
- **[Voxtral TTS (Mistral)](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603)** – 4B open-weight TTS from Mistral. 9 languages, 20 preset voices, 24 kHz output. Deployable via vLLM-Omni; also available as hosted API at console.mistral.ai. [Docs](https://docs.mistral.ai/capabilities/audio/text_to_speech)

## Open Source Music and Audio Models

> Open-weight models for music, soundscapes, and general audio generation.

- **[AudioCraft (Meta)](https://github.com/facebookresearch/audiocraft)** – MusicGen (text-to-music), AudioGen (text-to-SFX), EnCodec (neural codec), AudioSeal (watermarking). [Docs](https://audiocraft.metademolab.com) | SDK: Python
- **[ACE-Step](https://github.com/ace-step/ACE-Step)** – 3.5B param music foundation model. Up to 4 min of music in 20s on A100. 19 languages, all mainstream styles. [Docs](https://huggingface.co/ACE-Step/ACE-Step-v1-3.5B)
- **[Riffusion](https://github.com/riffusion/riffusion-hobby)** – Fine-tuned Stable Diffusion generating spectrograms from text, converted to audio. Flask server + Streamlit app included. [Docs](https://huggingface.co/riffusion/riffusion-model-v1)
- **[Stable Audio Open](https://github.com/Stability-AI/stable-audio-tools)** – Open-weight music and sound generation up to 47s (44.1kHz stereo). [Docs](https://huggingface.co/stabilityai/stable-audio-open-1.0)
- **[Mustango](https://github.com/AMAAI-Lab/mustango)** – Text-to-music with controllable chords, beats, tempo, and key. LDM + Flan-T5. [Docs](https://amaai-lab.github.io/mustango/)
- **[ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5)** – Music generation model combining LM planning + Diffusion Transformer synthesis. Full songs in <2s on A100, <10s on RTX 3090. XL variant (4B DiT) released April 2026. SDK: Python
- **[Amphion](https://github.com/open-mmlab/Amphion)** – OpenMMLab toolkit for TTS, voice conversion, singing voice conversion, and text-to-audio. Includes Vevo2 (speech + singing) and DualCodec neural codec.
- **[AudioX](https://github.com/ZeyueT/AudioX)** – Unified diffusion transformer for anything-to-audio generation. Takes text, video, image, music, or audio as input; outputs general audio or music. Accepted at ICLR 2026. CC-BY-NC. [Docs](https://huggingface.co/HKUSTAudio/AudioX)
- **[DiffRhythm](https://github.com/ASLP-lab/DiffRhythm)** – Latent diffusion model for end-to-end full-song generation (vocals + accompaniment). Generates up to 4m45s of music in ~10s. Trained on 1M songs (60k hours). Apache-2.0. [Docs](https://huggingface.co/ASLP-lab/DiffRhythm)
- **[DiffSinger (OpenVPI)](https://github.com/openvpi/DiffSinger)** – Advanced singing voice synthesis system using shallow diffusion conditioned on musical score (lyrics, pitch, MIDI). 44.1kHz output with variance models for pitch, energy, and breathiness control. v2.5.1 released Jan 2026.
- **[HeartMuLa (heartlib)](https://github.com/HeartMuLa/heartlib)** – 3B open-source music LM conditioned on lyrics, style tags, and reference audio. Includes HeartCodec (12.5Hz music codec), HeartCLAP (audio-text alignment), and HeartTranscriptor (lyrics ASR). [Docs](https://heartmula.github.io/) | SDK: Python
- **[InspireMusic (FunAudioLLM)](https://github.com/FunAudioLLM/InspireMusic)** – Alibaba toolkit for text-to-music, music continuation, and audio super-resolution. Autoregressive transformer + flow-matching model generates 48kHz music from text and audio prompts. [Docs](https://funaudiollm.github.io/inspiremusic/)
- **[Ming-omni-tts (inclusionAI)](https://github.com/inclusionAI/Ming-omni-tts)** – Unified autoregressive model generating speech, environmental sounds, and music in a single channel. 0.5B and 16.8B-A3B variants. Fine-grained vocal control (emotion, pitch, dialect), zero-shot voice design from text description. MIT license, released March 2026. [Docs](https://huggingface.co/inclusionAI/Ming-omni-tts-0.5B) | SDK: Python
- **[SongGeneration (Tencent / LeVo)](https://github.com/tencent-ailab/SongGeneration)** – 4B-param open-source song generation model producing vocals + accompaniment from lyrics and style prompts. LeVo-v2-large released March 2026. Non-commercial license. [Docs](https://huggingface.co/tencent/LeVo-v2-large)
- **[SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer)** – Zero-shot singing voice synthesis supporting Mandarin, English, and Cantonese. Trained on 42k hours of vocal data. Supports melody-conditioned (F0) and score-conditioned (MIDI) control. Companion SVC model released March 2026. [Docs](https://soul-ailab.github.io/soulx-singer/)
- **[Step-Audio-EditX](https://github.com/stepfun-ai/Step-Audio-EditX)** – 3B-param RL-trained model for expressive audio editing. Modifies emotion, speaking style, and paralinguistic cues (laugh, exhale, etc.) on existing audio clips. Also supports zero-shot TTS. Apache-2.0. [Docs](https://stepaudiollm.github.io/step-audio-editx/)
- **[TangoFlux](https://github.com/declare-lab/TangoFlux)** – Flow-matching DiT model for text-to-audio and sound-effects generation. 44.1kHz stereo, up to 30s, generated in ~3s on one A40. Research use only (Stability AI Community License). [Docs](https://huggingface.co/declare-lab/TangoFlux)
- **[ThinkSound (FunAudioLLM)](https://github.com/FunAudioLLM/ThinkSound)** – Chain-of-Thought guided any-modality-to-audio framework (video, text, audio input). Supports video-to-audio SOTA, object-centric sound editing, and targeted audio refinement. NeurIPS 2025. pip install thinksound. [Docs](https://huggingface.co/FunAudioLLM/ThinkSound) | SDK: Python
- **[YuE (M-A-P)](https://github.com/multimodal-art-projection/YuE)** – Open-source LLaMA2-based foundation model for full-song generation. Converts lyrics to vocals + accompaniment across diverse genres and languages. Supports LoRA fine-tuning and in-context style transfer. [Docs](https://map-yue.github.io/)

## Audio Processing

> Libraries and CLIs for manipulating, analysing, and encoding audio.

- **[PyDub](https://github.com/jiaaro/pydub)** – High-level Python audio manipulation. Slicing, concatenating, normalizing, format conversion. SDK: Python
- **[librosa](https://github.com/librosa/librosa)** – Python audio analysis. Spectrograms, MFCCs, beat tracking, pitch analysis. [Docs](https://librosa.org/doc/latest/) | SDK: Python
- **[Pedalboard (Spotify)](https://github.com/spotify/pedalboard)** – Python library wrapping JUCE for audio effects, VST/AU plugin loading, audio I/O. SDK: Python
- **[Torchaudio](https://github.com/pytorch/audio)** – PyTorch's official audio library. I/O, feature extraction, transforms, pretrained models. [Docs](https://pytorch.org/audio/) | SDK: Python
- **[soundfile](https://github.com/bastibe/python-soundfile)** – Reads and writes WAV, FLAC, OGG via libsndfile. Pairs with NumPy/librosa. SDK: Python
- **[BigVGAN (NVIDIA)](https://github.com/NVIDIA/BigVGAN)** – Universal neural vocoder converting mel spectrograms to waveforms. 112M-param model with HuggingFace Hub integration. Generalizes zero-shot to speech, music, and instruments at up to 44kHz. [Docs](https://nv-adlr.github.io/projects/bigvgan/)
- **[ClearerVoice-Studio](https://github.com/modelscope/ClearerVoice-Studio)** – ModelScope toolkit for speech enhancement, separation, super-resolution, and target speaker extraction. Includes SpeechScore quality metrics (PESQ, STOI, DNSMOS). SDK: Python
- **[FFmpeg](https://ffmpeg.org)** – Universal audio/video processing CLI. Backend for PyDub and many TTS pipelines. SDK: [Python](https://github.com/kkroening/ffmpeg-python), Node
- **[LALAL.AI](https://www.lalal.ai)** – Commercial API for AI-powered stem separation (vocals, drums, bass, guitar, strings) and voice cloning. API v1 released Feb 2026 with OpenAPI spec and Python code examples. [Docs](https://www.lalal.ai/api/v1/docs/)
- **[RealtimeTTS](https://github.com/KoljaB/RealtimeTTS)** – Python library for streaming TTS with minimal latency. Wraps OpenAI, ElevenLabs, Azure, Kokoro, Piper, Coqui, and 15+ other engines. Automatic fallback across engines. v0.6.0 released March 2026. SDK: Python
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** – Offline, on-device speech toolkit covering TTS, speech recognition, VAD, and speaker diarization via ONNX Runtime, with bindings for many languages.
- **[Silero VAD](https://github.com/snakers4/silero-vad)** – Pre-trained voice activity detection model for detecting speech in audio streams. Install with pip install silero-vad. SDK: Python

## Voice Agent Frameworks

> Frameworks for building real-time STT → LLM → TTS voice agents.

- **[Pipecat (Daily)](https://github.com/pipecat-ai/pipecat)** – Open-source Python framework for STT → LLM → TTS voice agent pipelines. Modular adapters for ElevenLabs, Cartesia, Deepgram, OpenAI, and more. [Docs](https://docs.pipecat.ai) | SDK: Python
- **[LiveKit Agents](https://github.com/livekit/agents)** – Open-source framework for real-time voice AI agents with semantic turn detection. [Docs](https://docs.livekit.io) | SDK: JavaScript, Python, Swift, Android, Flutter, Go, Rust
- **[Kyutai Unmute](https://github.com/kyutai-labs/unmute)** – Modular voice-chat system that wraps any text LLM with Kyutai's streaming speech-to-text and text-to-speech models over a WebSocket backend.
- **[TEN Framework](https://github.com/TEN-framework/ten-framework)** – Open-source framework for real-time conversational voice AI agents. Apache 2.0 with added conditions: no hosting on end-user devices and no deployment that competes with Agora's offerings.
- **[Vapi](https://vapi.ai)** – Managed voice AI agent platform. Abstracts STT/LLM/TTS orchestration. Integrates ElevenLabs, Deepgram, OpenAI, Anthropic. [Docs](https://docs.vapi.ai) | SDK: JavaScript, Python, Java, Swift

## Real-Time Audio Infrastructure

> WebRTC, streaming, and low-latency audio transport platforms.

- **[LiveKit](https://livekit.io)** – Open-source WebRTC SFU (Go). Managed cloud available. Foundation for voice AI agents. [Docs](https://docs.livekit.io)
- **[Cloudflare Realtime](https://developers.cloudflare.com/realtime/)** – WebRTC SFU, TURN relay, and RealtimeKit meeting SDKs for web and mobile, with a WebSocket adapter for exchanging PCM audio with external services.
- **[Daily](https://www.daily.co)** – WebRTC audio/video API. Creator of Pipecat. Supports OpenAI Audio Models natively. [Docs](https://docs.daily.co)
- **[mediasoup](https://mediasoup.org)** – Open-source WebRTC SFU usable as a Node.js module or Rust crate, with client libraries for browsers and native apps. SDK: Node, Rust
- **[OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime)** – Native speech-to-speech with GPT-4o. WebSocket and WebRTC. Audio streamed as base64 PCM chunks.

## GPU Cloud Providers

> Serverless and on-demand GPU platforms for running audio models.

- **[Baseten](https://www.baseten.co)** – Model-serving platform whose model library includes Orpheus TTS and Whisper, deployed with the open-source Truss packaging framework. [Docs](https://www.baseten.co/library/) | SDK: Python
- **[CloudGPU](https://cloudgpu.app)** – GPU rental marketplace with a REST API and MCP server, plus guides for running open audio models such as Bark, XTTS-v2, Orpheus TTS and Stable Audio Open. [Docs](https://cloudgpu.app/docs) | SDK: [JavaScript](https://www.npmjs.com/package/cloudgpu-mcp)
- **[fal.ai](https://fal.ai)** – Serverless inference for generative media. [Docs](https://docs.fal.ai)
- **[Modal](https://modal.com)** – Serverless Python-first GPU platform. Sub-second cold starts. [Docs](https://modal.com/docs/guide)
- **[Replicate](https://replicate.com)** – Serverless model hosting for open-source audio models. [Docs](https://replicate.com/docs)
- **[RunPod](https://www.runpod.io)** – GPU pods and serverless endpoints. REST, GraphQL, and CLI. [Docs](https://docs.runpod.io)
- **[Together AI](https://www.together.ai)** – Serverless inference platform with text-to-speech endpoints (e.g. Kokoro-82M, Orpheus 3B, Qwen3-TTS) over REST and a WebSocket streaming API. [Docs](https://docs.together.ai/docs/inference/text-to-speech/overview)

## Evaluation and Observability

> Benchmarks, leaderboards, and perceptual quality metrics for audio and speech.

- **[WER via Whisper](https://github.com/openai/whisper)** – Standard intelligibility metric. Run synthesized speech through Whisper ASR and measure transcription error rate.
- **[DNSMOS (Microsoft)](https://github.com/microsoft/DNS-Challenge)** – Deep Noise Suppression MOS. Non-intrusive perceptual quality metric for speech enhancement. P.835 framework. Also in torchmetrics.
- **[UTMOS](https://github.com/sarulab-speech/UTMOS22)** – MOS prediction system from UTokyo-Sarulab. Predicts Mean Opinion Score without human listeners. Pearson correlation ~0.82. [Docs](https://arxiv.org/abs/2204.02152)
- **[EVA](https://github.com/ServiceNow/eva)** – Open-source framework that scores multi-turn spoken voice-agent conversations on task accuracy and conversational experience, for cascaded and audio-native systems. SDK: Python
- **[Speech Arena (Artificial Analysis)](https://huggingface.co/spaces/ArtificialAnalysis/Speech-Arena-Leaderboard)** – Broader speech model leaderboard including latency, cost, and quality dimensions.
- **[TTS Arena (HuggingFace)](https://huggingface.co/spaces/TTS-AGI/TTS-Arena-V2)** – Community blind pairwise voting with Elo-style ranking. The most referenced human-preference benchmark for TTS. [Docs](https://huggingface.co/blog/arena-tts)

## Templates and Example Projects

> Reference implementations, demos, and starter projects.

- **[Real-Time Voice Cloning](https://github.com/CorentinJ/Real-Time-Voice-Cloning)** – Classic SV2TTS demo. Clone a voice in 5 seconds. ~55k stars.
- **[Kokoro Web](https://github.com/eduardolat/kokoro-web)** – Self-hosted, OpenAI API-compatible TTS server using Kokoro-82M. Drop-in replacement for OpenAI TTS endpoint.
- **[Stable Audio Open Demo](https://github.com/Stability-AI/stable-audio-open-demo)** – Official Stability AI demo notebook for Stable Audio Open 1.0.
- **[B2 Whisper Transcriber](https://github.com/backblaze-b2-samples/b2-whisper-transformersjs-transcriber)** – Audio transcription app using Whisper and Transformers.js with Backblaze B2 cloud storage. [B2 integration](https://github.com/backblaze-b2-samples/b2-whisper-transformersjs-transcriber)
- **[ACE-Step Demo](https://ace-step.github.io/)** – Official music generation samples and comparisons.
- **[HuggingFace Speech-to-Speech](https://github.com/huggingface/speech-to-speech)** – Cascaded VAD → STT → LLM → TTS pipeline for local voice agents. Supports Whisper, MeloTTS, and Hugging Face LLMs via server/client or WebSocket.
- **[Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI)** – Dockerized FastAPI wrapper for Kokoro-82M. OpenAI-compatible /v1/audio/speech endpoint with CPU ONNX and NVIDIA GPU PyTorch support. Drop-in replacement for OpenAI TTS. 4700+ stars.
- **[LiveKit Agent Examples](https://github.com/livekit-examples)** – Official examples for building voice/video AI agents.
- **[Voicebox](https://github.com/jamiepine/voicebox)** – Local-first open-source voice synthesis studio with 7 TTS engines, voice cloning, timeline editor, and REST API. Runs on CUDA, Metal, ROCm, and DirectML. MIT license. [Docs](https://voicebox.sh)

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per PR — edit `entries.yaml` only and let the maintainers regenerate `README.md`.

## Start building with Genblaze

Save on tokens by using the [Genblaze](https://github.com/backblaze-labs/genblaze) SDK — Backblaze's open-source Python SDK for AI-generated video, audio, and images. It orchestrates multi-provider generation pipelines with built-in, tamper-evident provenance and native Backblaze B2 storage.

## License

Released under [CC0 1.0 Universal](LICENSE). You may copy, modify, and redistribute without attribution.

## About Backblaze B2

[Backblaze B2 Cloud Storage](https://www.backblaze.com/cloud-storage) is S3-compatible object storage designed for AI and media workloads. This list is maintained as part of our work making B2 a convenient storage layer for AI workflows.

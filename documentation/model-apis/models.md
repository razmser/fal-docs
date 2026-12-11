---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://fal.ai/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://fal.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> fal has two developer products. Model APIs run hosted models through an API key. fal Serverless deploys your own Python apps and models on fal GPUs.
> To call a hosted model, start with the [Quick Start](../quickstart.md) and the [Model APIs overview](overview.md).
> To deploy your own model with fal Serverless, start with these pages:
> - [Introduction to Serverless](../serverless.md): What fal Serverless is and the three ways to deploy on it.
> - [Installation & Setup](../development/getting-started/installation.md): Install the fal CLI with `pip install fal` and authenticate.
> - [Quick Start](../development/getting-started/quick-start.md): Build a Hello World app, test it with `fal run`, and ship it with `fal deploy`.
> - [App Lifecycle](../development/app-lifecycle.md): How a `fal.App` goes from code to running runners.
> - [Define Your Endpoints](../development/endpoints-overview.md): Structure the API endpoints that your app exposes.
> - [Deploy to Production](../deployment/deploy-to-production.md): Persistent URLs, authentication modes, and automatic scaling.
> - [Machine Types](../deployment/machine-types.md): Available GPU and CPU machine types and how to choose one.
> - [Pricing](../serverless/pricing.md): Per-second billing and the runner states that are billed.
> - [Scaling Parameter Reference](../deployment/scale-your-application.md): Parameters that control runners, concurrency, and scale to zero.
> - [Optimizing Cold Starts](../serverless/optimizations/optimize-cold-starts.md): Causes of cold starts and ways to make them shorter.
> - [Examples](../../examples.md): Complete Serverless apps for image, video, audio, 3D, real-time, multi-GPU, and LLM workloads, and for open-source models from Hugging Face.
> - [Migrating to fal](../development/migrating-to-fal.md): Guides to move an existing Docker server or an app from another platform to fal.
> fal Serverless deploys need access that the fal team approves for each account. Request access at https://fal.ai/dashboard/serverless-get-started.

# Available Models

> Endpoint IDs, inputs, outputs, and typical uses of the top fal models for video, image, audio, vision, and 3D.

This page lists the top models for each task. Pass the **Endpoint ID** to any [client library](inference/client-setup.md) or to `https://queue.fal.run/<endpoint-id>`.

> [!NOTE]
>
> fal hosts 1,000+ models. Browse every model on [fal.ai/models](https://fal.ai/models), or list them programmatically with [`GET /v1/models`](../../api-reference/platform-apis/for-models.md). For per-model costs, see [Pricing](pricing.md).

**Input → Output** lists the media types that an endpoint accepts and returns. Under each model, **API** links to the endpoint's schema and code examples, and **Model page** links to its playground on fal.ai. Most models have more than one endpoint, for example text-to-video and image-to-video. The model page lists all of them.

## Generate Video

Create video from a text prompt, a starting image, or audio.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **MiniMax H3 Max Text to Video** [API](https://fal.ai/models/minimax/h3-max/text-to-video/api) · [Model page](https://fal.ai/models/minimax/h3-max/text-to-video) | Default for most text-to-video. Up to 15s at 480p or 768p, and closely follows prompts | `minimax/h3-max/text-to-video` | Text, Audio → Video |
| **Kling Video v3 Image to Video \[Pro]** [API](../../model-api-reference/video-generation-api/kling-video-v3-pro.md) · [Model page](https://fal.ai/models/fal-ai/kling-video/v3/pro/image-to-video) | Animating a still into a cinematic shot with native audio | `fal-ai/kling-video/v3/pro/image-to-video` | Text, Image → Video |
| **LTX 2.5 Pro Audio to Video** [API](https://fal.ai/models/lightricks/ltx-2.5/audio-to-video/pro/api) · [Model page](https://fal.ai/models/lightricks/ltx-2.5/audio-to-video/pro) | Lightricks LTX 2.5, for final video timed to music, dialogue, or a soundtrack | `lightricks/ltx-2.5/audio-to-video/pro` | Text, Image, Audio → Video |
| **H3 Max Turbo Text to Video** [API](https://fal.ai/models/minimax/h3-max-turbo/text-to-video/api) · [Model page](https://fal.ai/models/minimax/h3-max-turbo/text-to-video) | Cheaper H3 Max for drafts and high-volume runs | `minimax/h3-max-turbo/text-to-video` | Text, Audio → Video |
| **Kling LipSync Audio-to-Video** [API](../../model-api-reference/video-generation-api/kling-video-lipsync.md) · [Model page](https://fal.ai/models/fal-ai/kling-video/lipsync/audio-to-video) | Lip movement generated to match an audio clip | `fal-ai/kling-video/lipsync/audio-to-video` | Text, Video, Audio → Video |
| **PixVerse VibeMV** [API](https://fal.ai/models/pixverse/music-video/vibemv/api) · [Model page](https://fal.ai/models/pixverse/music-video/vibemv) | Music videos from a song, with optional character references and lyric subtitles | `pixverse/music-video/vibemv` | Text, Image, Audio → Video |

## Edit and Transform Video

Edit, restyle, dub, upscale, extend, or otherwise transform an existing video.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **Wan 3.0 Reference to Video** [API](https://fal.ai/models/alibaba/wan-3.0/reference-to-video/api) · [Model page](https://fal.ai/models/alibaba/wan-3.0/reference-to-video) | Keeping characters and scenes consistent from image, video, and audio references | `alibaba/wan-3.0/reference-to-video` | Text, Image, Video, Audio → Video |
| **ElevenLabs Dubbing** [API](https://fal.ai/models/fal-ai/elevenlabs/dubbing/api) · [Model page](https://fal.ai/models/fal-ai/elevenlabs/dubbing) | Translating the dialogue in a video or audio file into another language | `fal-ai/elevenlabs/dubbing` | Video, Audio → Video |
| **sync-3 Lipsync** [API](https://fal.ai/models/fal-ai/sync-lipsync/v3/api) · [Model page](https://fal.ai/models/fal-ai/sync-lipsync/v3) | Matching lip movement in existing video to a new audio track. Newest sync model | `fal-ai/sync-lipsync/v3` | Video, Audio → Video |
| **Kling 4.0 Reference to Video** [API](https://fal.ai/models/kling/v4/reference-to-video/api) · [Model page](https://fal.ai/models/kling/v4/reference-to-video) | Video from image or video references at up to native 4K, with optional HDR and per-shot prompts | `kling/v4/reference-to-video` | Text, Image, Video → Video |
| **ByteDance Video Upscaler** [API](https://fal.ai/models/fal-ai/bytedance-upscaler/upscale/video/api) · [Model page](https://fal.ai/models/fal-ai/bytedance-upscaler/upscale/video) | Raising the resolution of existing video | `fal-ai/bytedance-upscaler/upscale/video` | Video → Video |
| **Kling O3 Edit Video \[Pro]** [API](../../model-api-reference/video-generation-api/kling-video-o3-pro-video-to-video.md) · [Model page](https://fal.ai/models/fal-ai/kling-video/o3/pro/video-to-video/edit) | Changing existing footage with a text prompt (restyle, swap, or remove elements) | `fal-ai/kling-video/o3/pro/video-to-video/edit` | Text, Image, Video → Video |

## Generate Images

Create images from a text prompt.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **Nano Banana Pro** [API](../../model-api-reference/image-generation-api/nano-banana-pro.md) · [Model page](https://fal.ai/models/fal-ai/nano-banana-pro) | Complex graphic design, precise brand work, and product mockups | `fal-ai/nano-banana-pro` | Text → Image |
| **FLUX.1 \[schnell]** [API](../../model-api-reference/image-generation-api/flux-schnell.md) · [Model page](https://fal.ai/models/fal-ai/flux/schnell) | Fastest drafts in 1–4 steps, good for quick iteration | `fal-ai/flux/schnell` | Text → Image |
| **Nano Banana 2.1** [API](https://fal.ai/models/google/nano-banana-2.1/api) · [Model page](https://fal.ai/models/google/nano-banana-2.1) | Default text-to-image, including text, infographics, and consistent people or products. 1K–4K, up to 14 references | `google/nano-banana-2.1` | Text → Image |
| **GPT Image 2** [API](https://fal.ai/models/openai/gpt-image-2/api) · [Model page](https://fal.ai/models/openai/gpt-image-2) | High-fidelity images with dense or exact typography | `openai/gpt-image-2` | Text → Image |
| **Nano Banana** [API](../../model-api-reference/image-generation-api/nano-banana.md) · [Model page](https://fal.ai/models/fal-ai/nano-banana) | Basic images where cost matters more than resolution | `fal-ai/nano-banana` | Text → Image |
| **GPT Image 2.5 Flare Text to Image** [API](https://fal.ai/models/openai/gpt-image-2.5/flare/text-to-image/api) · [Model page](https://fal.ai/models/openai/gpt-image-2.5/flare/text-to-image) | OpenAI's standard GPT Image 2.5 for general prompts | `openai/gpt-image-2.5/flare/text-to-image` | Text → Image |

## Edit and Transform Images

Edit, restyle, upscale, segment, or otherwise transform existing images.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **Nano Banana Pro Edit** [API](../../model-api-reference/image-generation-api/nano-banana-pro.md) · [Model page](https://fal.ai/models/fal-ai/nano-banana-pro/edit) | Brand and product edits that need Pro's established look | `fal-ai/nano-banana-pro/edit` | Text, Image → Image |
| **Nano Banana 2.1 Edit** [API](https://fal.ai/models/google/nano-banana-2.1/edit/api) · [Model page](https://fal.ai/models/google/nano-banana-2.1/edit) | Default image edit. Semantic and region edits, up to 14 reference images, 1K–4K | `google/nano-banana-2.1/edit` | Text, Image, Video → Image |
| **BiRefNet v2 Background Removal** [API](../../model-api-reference/image-generation-api/birefnet.md) · [Model page](https://fal.ai/models/fal-ai/birefnet/v2) | Removing image backgrounds with high-resolution segmentation | `fal-ai/birefnet/v2` | Image → Image |
| **Nano Banana Edit** [API](../../model-api-reference/image-generation-api/nano-banana.md) · [Model page](https://fal.ai/models/fal-ai/nano-banana/edit) | Basic edits where cost matters more than resolution | `fal-ai/nano-banana/edit` | Text, Image → Image |
| **GPT Image 2 Edit** [API](https://fal.ai/models/openai/gpt-image-2/edit/api) · [Model page](https://fal.ai/models/openai/gpt-image-2/edit) | Edits that add or fix text and fine detail | `openai/gpt-image-2/edit` | Text, Image → Image |
| **GPT Image 2.6 Sunburst Edit** [API](https://fal.ai/models/openai/gpt-image-2.6/sunburst/edit/api) · [Model page](https://fal.ai/models/openai/gpt-image-2.6/sunburst/edit) | Small, targeted changes repeated across many rounds without drift | `openai/gpt-image-2.6/sunburst/edit` | Text, Image → Image |

## Generate Audio

Create speech, music, and sound effects.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **ElevenLabs Eleven v4** [API](https://fal.ai/models/elevenlabs/tts/eleven-v4/api) · [Model page](https://fal.ai/models/elevenlabs/tts/eleven-v4) | Expressive text-to-speech, with emotion and delivery directed by audio tags | `elevenlabs/tts/eleven-v4` | Text → Audio |
| **ElevenLabs Music v2.5** [API](https://fal.ai/models/elevenlabs/music/v2.5/api) · [Model page](https://fal.ai/models/elevenlabs/music/v2.5) | ElevenLabs' newest music model, for songs with fine-grained controls | `elevenlabs/music/v2.5` | Text → Audio |
| **Seed Audio 1.5 Video Dubbing** [API](https://fal.ai/models/bytedance/seed-audio-1.5/video-dubbing/api) · [Model page](https://fal.ai/models/bytedance/seed-audio-1.5/video-dubbing) | Re-voicing a video from its script, with control over emotion, pacing, and pitch | `bytedance/seed-audio-1.5/video-dubbing` | Text, Video, Audio → Audio |
| **Gemini 3.8 Flash TTS** [API](https://fal.ai/models/google/gemini-3.8-flash-tts/api) · [Model page](https://fal.ai/models/google/gemini-3.8-flash-tts) | Narration or two-speaker dialogue in 30 voices, directed with style instructions | `google/gemini-3.8-flash-tts` | Text → Audio |
| **ElevenLabs Music** [API](https://fal.ai/models/fal-ai/elevenlabs/music/api) · [Model page](https://fal.ai/models/fal-ai/elevenlabs/music) | ElevenLabs' music model, for songs with fine-grained controls | `fal-ai/elevenlabs/music` | Text → Audio |
| **Mirelo SFX 2.0 Video to Audio** [API](https://fal.ai/models/mirelo-ai/sfx2.0/video-to-audio/api) · [Model page](https://fal.ai/models/mirelo-ai/sfx2.0/video-to-audio) | Synced sound effects for a video, with speech kept or separated | `mirelo-ai/sfx2.0/video-to-audio` | Text, Video → Audio |

## Process Audio

Transcribe speech, convert voices, and transform audio.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **ElevenLabs Speech to Text - Scribe V2** [API](https://fal.ai/models/fal-ai/elevenlabs/speech-to-text/scribe-v2/api) · [Model page](https://fal.ai/models/fal-ai/elevenlabs/speech-to-text/scribe-v2) | ElevenLabs Scribe v2, for fast speech-to-text | `fal-ai/elevenlabs/speech-to-text/scribe-v2` | Audio → Text |
| **NVIDIA Nemotron 3 Nano Omni Audio** [API](https://fal.ai/models/nvidia/nemotron-3-nano-omni/audio/api) · [Model page](https://fal.ai/models/nvidia/nemotron-3-nano-omni/audio) | Audio variant of NVIDIA Nemotron 3 Nano Omni, for questions about audio | `nvidia/nemotron-3-nano-omni/audio` | Text, Audio → Text |
| **Demucs** [API](https://fal.ai/models/fal-ai/demucs/api) · [Model page](https://fal.ai/models/fal-ai/demucs) | Source-separation model, for splitting vocals, drums, bass, and other stems | `fal-ai/demucs` | Audio → Audio |
| **Resemble AI Chatterbox HD Speech to Speech** [API](https://fal.ai/models/resemble-ai/chatterboxhd/speech-to-speech/api) · [Model page](https://fal.ai/models/resemble-ai/chatterboxhd/speech-to-speech) | Resemble AI Chatterbox, for voice conversion with built-in watermarking | `resemble-ai/chatterboxhd/speech-to-speech` | Audio → Audio |
| **Wizper (Whisper v3, fal edition)** [API](https://fal.ai/models/fal-ai/wizper/api) · [Model page](https://fal.ai/models/fal-ai/wizper) | fal-optimized Whisper v3 Large, with the same accuracy at about twice the speed | `fal-ai/wizper` | Audio → Text |
| **Mureka Lyrics Recognition** [API](https://fal.ai/models/mureka/api/song/recognize/api) · [Model page](https://fal.ai/models/mureka/api/song/recognize) | Timed lyrics from a song | `mureka/api/song/recognize` | Audio → Text |

## Vision

Caption, describe, detect, and answer questions about images and video.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **OpenRouter \[Vision]** [API](../../model-api-reference/vision-api/openrouter-router.md) · [Model page](https://fal.ai/models/openrouter/router/vision) | Router to many vision-language models (Claude, GPT, Gemini, and others) through one endpoint | `openrouter/router/vision` | Text, Image → Text |
| **NVIDIA Nemotron 3 Nano Omni Vision** [API](https://fal.ai/models/nvidia/nemotron-3-nano-omni/vision/api) · [Model page](https://fal.ai/models/nvidia/nemotron-3-nano-omni/vision) | Vision variant of NVIDIA Nemotron 3 Nano Omni, for visual reasoning | `nvidia/nemotron-3-nano-omni/vision` | Text, Image → Text |
| **NSFW Filter** [API](../../model-api-reference/vision-api/imageutils.md) · [Model page](https://fal.ai/models/fal-ai/imageutils/nsfw) | Lightweight classifier, for NSFW probability scores | `fal-ai/imageutils/nsfw` | Image → Text |
| **NVIDIA Nemotron 3.5 Super Vision** [API](https://fal.ai/models/nvidia/nemotron-3-5-super/vision/api) · [Model page](https://fal.ai/models/nvidia/nemotron-3-5-super/vision) | Reading text and charts, and reasoning over what an image shows | `nvidia/nemotron-3-5-super/vision` | Text, Image → Text |
| **Video Understanding** [API](https://fal.ai/models/fal-ai/video-understanding/api) · [Model page](https://fal.ai/models/fal-ai/video-understanding) | Video question answering, for describing what happens in a video | `fal-ai/video-understanding` | Text, Image, Video → Text |
| **NSFW Checker** [API](https://fal.ai/models/fal-ai/x-ailab/nsfw/api) · [Model page](https://fal.ai/models/fal-ai/x-ailab/nsfw) | Lightweight classifier, for yes/no NSFW checks | `fal-ai/x-ailab/nsfw` | Image → Text |

## Generate 3D

Create and process 3D assets from text, images, or meshes.

| Model | When to use | Endpoint ID | Input → Output |
| :- | :- | :- | :- |
| **Tripo H3.1 Text to 3D** [API](https://fal.ai/models/tripo3d/h3.1/text-to-3d/api) · [Model page](https://fal.ai/models/tripo3d/h3.1/text-to-3d) | Tripo H3.1, for 3D models from a text prompt | `tripo3d/h3.1/text-to-3d` | Text → 3D |
| **Hunyuan 3D Pro Image to 3D** [API](../../model-api-reference/3d-api/hunyuan-3d-v3.1-pro.md) · [Model page](https://fal.ai/models/fal-ai/hunyuan-3d/v3.1/pro/image-to-3d) | Pro tier of Tencent Hunyuan 3D v3.1, for 3D models from images | `fal-ai/hunyuan-3d/v3.1/pro/image-to-3d` | Image → 3D |
| **Meshy Rigging** [API](https://fal.ai/models/fal-ai/meshy/rigging/api) · [Model page](https://fal.ai/models/fal-ai/meshy/rigging) | Meshy's rigging model, for rigging humanoid models with basic animations | `fal-ai/meshy/rigging` | 3D → 3D |
| **Hyper3D Rodin v2.5 Text to 3D** [API](https://fal.ai/models/fal-ai/hyper3d/rodin/v2.5/text-to-3d/api) · [Model page](https://fal.ai/models/fal-ai/hyper3d/rodin/v2.5/text-to-3d) | Production-ready 3D models from a text prompt | `fal-ai/hyper3d/rodin/v2.5/text-to-3d` | Text → 3D |
| **Hunyuan Motion \[1B]** [API](https://fal.ai/models/fal-ai/hunyuan-motion/api) · [Model page](https://fal.ai/models/fal-ai/hunyuan-motion) | Tencent's 1B-parameter Hunyuan Motion, for 3D human motion from text | `fal-ai/hunyuan-motion` | Text → 3D |
| **Hyper3D Rigging** [API](https://fal.ai/models/hyper3d/rigging/api) · [Model page](https://fal.ai/models/hyper3d/rigging) | Adding an animation skeleton to an existing 3D model | `hyper3d/rigging` | Image, 3D → 3D |

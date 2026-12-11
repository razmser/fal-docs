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
> To call a hosted model, start with the [Quick Start](../quickstart.md) and the [Model APIs overview](../model-apis/overview.md).
> To deploy your own model with fal Serverless, start with these pages:
> - [Introduction to Serverless](../serverless.md): What fal Serverless is and the three ways to deploy on it.
> - [Installation & Setup](../development/getting-started/installation.md): Install the fal CLI with `pip install fal` and authenticate.
> - [Quick Start](../development/getting-started/quick-start.md): Build a Hello World app, test it with `fal run`, and ship it with `fal deploy`.
> - [App Lifecycle](../development/app-lifecycle.md): How a `fal.App` goes from code to running runners.
> - [Define Your Endpoints](../development/endpoints-overview.md): Structure the API endpoints that your app exposes.
> - [Deploy to Production](../deployment/deploy-to-production.md): Persistent URLs, authentication modes, and automatic scaling.
> - [Machine Types](../deployment/machine-types.md): Available GPU and CPU machine types and how to choose one.
> - [Pricing](pricing.md): Per-second billing and the runner states that are billed.
> - [Scaling Parameter Reference](../deployment/scale-your-application.md): Parameters that control runners, concurrency, and scale to zero.
> - [Optimizing Cold Starts](optimizations/optimize-cold-starts.md): Causes of cold starts and ways to make them shorter.
> - [Examples](../../examples.md): Complete Serverless apps for image, video, audio, 3D, real-time, multi-GPU, and LLM workloads, and for open-source models from Hugging Face.
> - [Migrating to fal](../development/migrating-to-fal.md): Guides to move an existing Docker server or an app from another platform to fal.
> fal Serverless deploys need access that the fal team approves for each account. Request access at https://fal.ai/dashboard/serverless-get-started.

# Open-Source Model Inference on fal: LLMs, Image, Video and Audio

> Run open-source model inference on fal. Call hosted open-weight image, video and audio models, train LoRAs on them, or deploy any open-source model from Hugging Face, LLMs included, on a serverless GPU.

Open-source and open-weight models publish their weights, so you can run them where you choose, fine-tune them, and keep the result. fal gives you three ways to run inference on these models. You can run an open-source model of any modality on fal, including large language models (LLMs). Generative media is the specialty of fal, with the largest set of hosted image, video and audio models.

| You want to | Use | Start here |
| :- | :- | :- |
| Call an open image, video, or audio model with no setup | Model APIs | [Available Models](../model-apis/models.md) |
| Train a LoRA on an open-weight model with your own data | Hosted LoRA trainers | [fal.ai/models](https://fal.ai/models) |
| Run your own weights, a Hugging Face checkpoint, or any open-source model on a serverless GPU | Serverless | [Deploy a Hugging Face Model](../../examples/serverless/deploy-hugging-face-model.md) |
| Serve an open LLM from your own vLLM or SGLang server | Serverless | [Serve an LLM with vLLM or SGLang](../../examples/serverless/serve-llm-vllm-sglang.md) |

## Call hosted open-source models with Model APIs

fal hosts more than 1,000 models as ready-to-call APIs. Many of them are open-weight media models, for example FLUX, Wan, LTX, Qwen Image, Z-Image, and Hunyuan. You call each model with its endpoint ID, and fal runs the GPUs, scaling, and queue. You pay for each output, not for GPU time.

```python theme={null}
import fal_client

result = fal_client.subscribe(
    "fal-ai/z-image/turbo",
    arguments={"prompt": "a lighthouse on a cliff at dusk, film photo"},
)
print(result["images"][0]["url"])
```

Browse the full catalog on [fal.ai/models](https://fal.ai/models). The [Available Models](../model-apis/models.md) page lists the top models for each task. To call a model, see [Inference Methods](../model-apis/inference.md).

## Train LoRAs on open weights

fal hosts LoRA trainer endpoints for open-weight image and video models, for example FLUX, Z-Image, LTX, Wan, and Qwen Image. You upload a set of images or clips, and the trainer returns a LoRA file. You then use that LoRA with the matching LoRA inference endpoint. For example, the [Z-Image Trainer](https://fal.ai/models/fal-ai/z-image-trainer) trains LoRAs for Z-Image. Find all trainers in the training category on [fal.ai/models](https://fal.ai/models).

If you want full control of the training loop, run your own training code on Serverless. The [WAN LoRA training example](../../examples/image-generation/deploy-wan-lora-training.md) shows one way. For long training jobs on dedicated GPU clusters, see [fal Compute](../compute.md).

## Deploy any open-source model on a serverless GPU

Serverless runs your own code on GPUs that scale from zero. You can deploy an open-source model of any modality, for example image, video, audio, 3D, or text. Serverless gives you these options:

* **Weights from Hugging Face.** Download public or gated checkpoints in `setup()`. fal caches them on the persistent `/data` volume. See [Deploy a Hugging Face Model](../../examples/serverless/deploy-hugging-face-model.md).
* **Your own fine-tuned weights.** Load weights from a private Hugging Face repository, a private URL, or files that you upload to `/data`. See [Download Model Weights and Files](../development/download-model-weights-and-files.md).
* **Your own container.** Build from a Dockerfile or pull an image from a [private registry](../development/private-registries.md). See [Use a Custom Container Image](../development/use-custom-container-image.md).
* **Your existing server.** Run an existing HTTP server as is with Direct Server Mode. This includes inference servers such as vLLM and SGLang. See [Migrate an External Docker Server](../development/migrate-external-docker-server.md).

> [!NOTE]
>
> **Serverless access is approved per account.** A fal account is free. To deploy your own apps on fal Serverless, the fal team must approve access for your account. Request access on the [Serverless Get Started page](https://fal.ai/dashboard/serverless-get-started). You do not need this approval to call [Model APIs](../model-apis/overview.md).

### Bring your own LLM

fal does not run an LLM API of its own that you pay for by the token. Instead, you bring the model and the inference server, and fal runs them on Serverless GPUs. You pay for runner time, as for any other Serverless app. See [Serverless Pricing](pricing.md).

You can serve an LLM in two ways:

* Start vLLM or SGLang inside a `fal.App` and forward its OpenAI-compatible routes. This is the method in [Serve an LLM with vLLM or SGLang](../../examples/serverless/serve-llm-vllm-sglang.md).
* Run the official vLLM or SGLang container image with Direct Server Mode. fal forwards all requests to the server port.

Both methods give you an OpenAI-compatible API on your own fal endpoint. Any OpenAI client can call it. For models that do not fit on one GPU, choose a machine type with more GPU memory, such as `GPU-B200`, or set `num_gpus`. See [Machine Types](../deployment/machine-types.md).

> [!NOTE]
>
> To call a third-party LLM through fal without running it yourself, use the [OpenRouter router endpoint](../../model-api-reference/vision-api/openrouter-router.md). OpenRouter serves these requests, not fal GPUs, and you pay for them by the token.

## Load model weights faster

Large open-weight checkpoints increase cold start time. fal gives you these tools to load them faster:

* **Persistent cache.** fal sets `HF_HOME` to `/data/.cache/huggingface`. Downloaded weights stay on `/data` for all runners. See [Use Persistent Storage](../development/use-persistent-storage.md).
* **FlashPack.** This open-source library from fal streams PyTorch weights from disk to GPU at up to 25 Gbps. See [FlashPack](optimizations/flashpack.md).
* **Compiled caches.** Save compiled kernels to `/data` so that new runners do not compile again. See [Optimize Startup with Compiled Caches](optimizations/optimize-startup-with-compiled-caches.md).

The [Cut Cold Starts](../../examples/serverless/cut-cold-starts.md) example uses these tools together. On `GPU-H100`, setup time went from 275 s to 96 s, and the FlashPack weight load took 7.66 s.

## Next steps

> [card] [Deploy a Hugging Face Model](../../examples/serverless/deploy-hugging-face-model.md)
>
> Cache public and gated weights on `/data` and serve them from a `fal.App`.

> [card] [Serve an LLM with vLLM or SGLang](../../examples/serverless/serve-llm-vllm-sglang.md)
>
> Run an open LLM on one H100 with an OpenAI-compatible API.

> [card] [Available Models](../model-apis/models.md)
>
> Find hosted open image, video, and audio models.

> [card] [Migrate an External Docker Server](../development/migrate-external-docker-server.md)
>
> Run your existing inference server as is with Direct Server Mode.

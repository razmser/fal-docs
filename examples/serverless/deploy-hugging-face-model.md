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
> To call a hosted model, start with the [Quick Start](../../documentation/quickstart.md) and the [Model APIs overview](../../documentation/model-apis/overview.md).
> To deploy your own model with fal Serverless, start with these pages:
> - [Introduction to Serverless](../../documentation/serverless.md): What fal Serverless is and the three ways to deploy on it.
> - [Installation & Setup](../../documentation/development/getting-started/installation.md): Install the fal CLI with `pip install fal` and authenticate.
> - [Quick Start](../../documentation/development/getting-started/quick-start.md): Build a Hello World app, test it with `fal run`, and ship it with `fal deploy`.
> - [App Lifecycle](../../documentation/development/app-lifecycle.md): How a `fal.App` goes from code to running runners.
> - [Define Your Endpoints](../../documentation/development/endpoints-overview.md): Structure the API endpoints that your app exposes.
> - [Deploy to Production](../../documentation/deployment/deploy-to-production.md): Persistent URLs, authentication modes, and automatic scaling.
> - [Machine Types](../../documentation/deployment/machine-types.md): Available GPU and CPU machine types and how to choose one.
> - [Pricing](../../documentation/serverless/pricing.md): Per-second billing and the runner states that are billed.
> - [Scaling Parameter Reference](../../documentation/deployment/scale-your-application.md): Parameters that control runners, concurrency, and scale to zero.
> - [Optimizing Cold Starts](../../documentation/serverless/optimizations/optimize-cold-starts.md): Causes of cold starts and ways to make them shorter.
> - [Examples](../../examples.md): Complete Serverless apps for image, video, audio, 3D, real-time, multi-GPU, and LLM workloads, and for open-source models from Hugging Face.
> - [Migrating to fal](../../documentation/development/migrating-to-fal.md): Guides to move an existing Docker server or an app from another platform to fal.
> fal Serverless deploys need access that the fal team approves for each account. Request access at https://fal.ai/dashboard/serverless-get-started.

# Deploy Any Hugging Face Model on a Serverless GPU

> Deploy any open-source model from Hugging Face for inference on a serverless GPU. Cache weights on /data, load gated or private repositories with an HF_TOKEN secret, and speed up loads with FlashPack.

You can deploy any model from the Hugging Face Hub on fal Serverless. This includes public, gated, and private repositories, and your own fine-tuned checkpoints. The model can be of any modality. This page shows the pattern with an image model. The same steps apply to audio, video, 3D, and text models.

The pattern has four parts:

1. Download the weights in `setup()`. fal keeps them on the persistent `/data` volume.
2. Give the runner a Hugging Face token if the repository is gated or private.
3. Load the model on the GPU and serve it from an endpoint.
4. Optionally, convert the weights to FlashPack to load them faster.

> [!NOTE]
>
> **Serverless access is approved per account.** A fal account is free. To deploy your own apps on fal Serverless, the fal team must approve access for your account. Request access on the [Serverless Get Started page](https://fal.ai/dashboard/serverless-get-started). You do not need this approval to call [Model APIs](../../documentation/model-apis/overview.md).

## How fal caches Hugging Face weights

Every runner mounts the [persistent `/data` volume](../../documentation/development/use-persistent-storage.md). fal sets `HF_HOME` to `/data/.cache/huggingface` on every runner. Thus, `transformers`, `diffusers`, and `huggingface_hub` store downloads on `/data` with no extra configuration.

The first runner downloads the weights. All runners that start after that read the weights from `/data`, and they do not download them again. The cache stays when runners stop, and when you deploy a new revision.

## Example: serve SDXL-Turbo from Hugging Face

This app downloads `stabilityai/sdxl-turbo` to `/data/models`, loads it with `diffusers`, and returns an image.

```python sdxl_turbo.py theme={null}
import os
from pathlib import Path

import fal
from fal.toolkit import Image
from pydantic import BaseModel, Field

MODEL_ID = "stabilityai/sdxl-turbo"
MODEL_DIR = "/data/models/sdxl-turbo"


class Input(BaseModel):
    prompt: str = Field(description="The prompt to generate an image from.")
    seed: int = Field(default=42, description="Seed for reproducible generation.")
    num_inference_steps: int = Field(default=4, ge=1, le=10)


class Output(BaseModel):
    image: Image
    seed: int


class SDXLTurbo(fal.App, name="sdxl-turbo-hf", keep_alive=300):
    machine_type = "GPU-H100"
    requirements = [
        "torch==2.4.0",
        "diffusers==0.30.3",
        "transformers==4.44.2",
        "accelerate==0.34.2",
        "safetensors==0.4.5",
        "huggingface_hub==0.25.2",
        "pillow==10.4.0",
    ]
    # Inject only this secret into the runner.
    secrets = ["HF_TOKEN"]

    def setup(self):
        import torch
        from diffusers import AutoPipelineForText2Image
        from huggingface_hub import snapshot_download

        # Write a marker file only after the full download completes.
        # A runner that stops during the download leaves no marker, so the
        # next runner resumes the download.
        done = Path(MODEL_DIR) / ".download-complete"
        if not done.exists():
            snapshot_download(
                MODEL_ID,
                local_dir=MODEL_DIR,
                token=os.getenv("HF_TOKEN"),
                allow_patterns=["*.json", "*.txt", "*.fp16.safetensors"],
            )
            done.touch()

        self.pipe = AutoPipelineForText2Image.from_pretrained(
            MODEL_DIR,
            torch_dtype=torch.float16,
            variant="fp16",
        ).to("cuda")

    @fal.endpoint("/")
    def generate(self, input: Input) -> Output:
        import torch

        generator = torch.Generator(device="cuda").manual_seed(input.seed)
        image = self.pipe(
            prompt=input.prompt,
            num_inference_steps=input.num_inference_steps,
            guidance_scale=0.0,
            generator=generator,
        ).images[0]
        return Output(image=Image.from_pil(image), seed=input.seed)
```

The first runner downloads the weights and then writes the `.download-complete` marker. Later runners find the marker and load the weights from `/data` without calls to the Hub. If a runner stops during the download, the marker does not exist, and the next runner resumes the download. The `allow_patterns` argument downloads only the fp16 weights that the app loads.

> [!NOTE]
>
> fal builds the runner environment for the Python version on your machine. The pinned `torch==2.4.0` has wheels only for Python 3.8 to 3.12. Run `fal run` and `fal deploy` from Python 3.11 or 3.12, or set `python_version` in [`pyproject.toml`](../../api-reference/python-sdk/pyproject-toml.md).

Test the app on a real runner:

```bash theme={null}
fal run sdxl_turbo.py::SDXLTurbo --auth private
```

Deploy it as a persistent app:

```bash theme={null}
fal deploy sdxl_turbo.py::SDXLTurbo
```

Call the deployed app with any [client library](../../documentation/development/calling-your-endpoints.md):

```python theme={null}
import fal_client

result = fal_client.subscribe(
    "your-username/sdxl-turbo-hf",
    arguments={"prompt": "an origami fox in a snowy forest"},
)
print(result["image"]["url"])
```

To deploy a different model, change `MODEL_ID`, the `requirements`, and the code that loads the pipeline. Choose a [machine type](../../documentation/deployment/machine-types.md) with enough GPU memory for the weights.

## Use gated and private repositories

Some repositories are gated. You must accept the model license on the Hugging Face model page before you can download them. Private repositories need a token from an account with access.

1. On Hugging Face, accept the license of the gated model, or get access to the private repository.
2. Create a Hugging Face access token with read permission.
3. Store the token as a fal secret:

```bash theme={null}
fal secrets set HF_TOKEN=hf_your_token
```

4. Add `"HF_TOKEN"` to the `secrets` attribute of the app, as in the example above.

fal injects the secret into the runner as an environment variable. `huggingface_hub` reads `HF_TOKEN` from the environment, and the example also passes it explicitly. Authenticated downloads can also be faster than anonymous downloads. See [Secrets](../../documentation/development/manage-secrets-securely.md) for environment scoping and the `secrets` allowlist.

> [!NOTE]
>
> A runner reads secrets when it starts. If you change `HF_TOKEN`, deploy the app again so that new runners get the new value.

Your own weights do not have to be on Hugging Face. To load weights from a private URL or bucket, use `download_model_weights` with `request_headers`. See [Download Model Weights and Files](../../documentation/development/download-model-weights-and-files.md).

## Make the first download faster

Large repositories can take a long time to download for the first time. These settings help:

* Pass `max_workers=32` to `snapshot_download` to download more files at the same time.
* Use `allow_patterns` to download only the files that the app loads.
* Run the download one time with `fal run` before the first deploy. Later runners then start from a full cache on `/data`.

For more settings, see [Improving Hugging Face download speeds](../../documentation/development/download-model-weights-and-files.md#improving-hugging-face-download-speeds).

## Load weights faster with FlashPack

After the weights are on `/data`, the next cost is the load from disk to the GPU. [FlashPack](../../documentation/serverless/optimizations/flashpack.md) is an open-source library from fal that streams PyTorch weights from disk to GPU at up to 25 Gbps. You convert the weights to a FlashPack file one time and store the file on `/data`. Then each new runner loads the file instead of the original checkpoint.

FlashPack works with PyTorch modules and has an integration for `diffusers` models. The [Cut Cold Starts](cut-cold-starts.md) example converts a model to FlashPack and caches compiled kernels. On `GPU-H100`, the weight load took 7.66 s, and setup time went from 275 s to 96 s.

LLM inference servers such as vLLM and SGLang load weights with their own loaders. To serve an LLM, see [Serve an LLM with vLLM or SGLang](serve-llm-vllm-sglang.md).

## Related pages

* [Open-Source Model Inference on fal](../../documentation/serverless/open-models.md)
* [Use Persistent Storage](../../documentation/development/use-persistent-storage.md)
* [Optimizing Cold Starts](../../documentation/serverless/optimizations/optimize-cold-starts.md)
* [Use a Custom Container Image](../../documentation/development/use-custom-container-image.md)

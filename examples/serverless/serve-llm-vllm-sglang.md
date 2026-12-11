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

# Serve an Open-Source LLM with vLLM or SGLang on Serverless GPUs

> Run open-source LLM inference on a serverless GPU. Deploy Qwen3-8B from Hugging Face with vLLM or SGLang, and call it with any OpenAI-compatible client.

This example deploys the open-source LLM [Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) on one `GPU-H100`. vLLM serves the model, and the fal app gives it an OpenAI-compatible API. You can call the app with the OpenAI SDK or with any client that supports the OpenAI chat completions format.

You bring the model and the inference server, and fal runs them on Serverless GPUs. You pay for runner time, as for any other Serverless app. fal does not run an LLM API of its own that you pay for by the token. For an overview of the ways to run open-source models on fal, see [Open-Source Model Inference on fal](../../documentation/serverless/open-models.md).

This page shows two methods:

| Method | Use it when |
| :- | :- |
| [vLLM in a `fal.App`](#method-1-vllm-in-a-fal-app) | You want to control the routes, add your own code around the server, or use fal endpoint features. |
| [Direct Server Mode](#method-2-direct-server-mode) | You want to run the official vLLM or SGLang container image as is. |

> [!NOTE]
>
> **Serverless access is approved per account.** A fal account is free. To deploy your own apps on fal Serverless, the fal team must approve access for your account. Request access on the [Serverless Get Started page](https://fal.ai/dashboard/serverless-get-started). You do not need this approval to call [Model APIs](../../documentation/model-apis/overview.md).

## Method 1: vLLM in a fal.App

The app starts `vllm serve` as a subprocess in `setup()`. Then it waits until the vLLM health check passes. The `/v1/chat/completions` and `/v1/completions` endpoints of the app forward each request to vLLM and return the response. If the request sets `"stream": true`, the app streams the server-sent events back to the client.

```python app.py theme={null}
"""Qwen3-8B on fal Serverless, one H100, served by vLLM."""

import os
import subprocess
import time

import fal
from fal.container import ContainerImage
from fastapi import Request
from fastapi.responses import JSONResponse, StreamingResponse

MODEL_ID = "Qwen/Qwen3-8B"
VLLM_PORT = 8001
VLLM_URL = f"http://127.0.0.1:{VLLM_PORT}"
VLLM_BIN = "/opt/vllm/bin/vllm"

# vLLM lives in its own virtual environment. The fal runtime pins its own
# fastapi version, so vLLM must not share packages with the app.
DOCKERFILE = """
FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends \\
        build-essential curl git && rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir uv \\
    && uv venv /opt/vllm --python /usr/local/bin/python3.11 \\
    && uv pip install --python /opt/vllm/bin/python --no-cache vllm==0.34.0
"""


class Qwen3LLM(fal.App, name="qwen3-8b-llm", keep_alive=300):
    image = ContainerImage.from_dockerfile_str(DOCKERFILE)
    machine_type = "GPU-H100"
    num_gpus = 1
    min_concurrency = 0
    max_concurrency = 1  # Increase to let fal start more runners.
    max_multiplexing = 32  # vLLM batches concurrent requests on one GPU.
    startup_timeout = 1800
    request_timeout = 600
    requirements = ["httpx"]

    def setup(self):
        import httpx

        # fal sets HF_HOME to /data/.cache/huggingface. The weights stay
        # on /data, so later runners do not download them again.
        os.environ.setdefault("HF_HOME", "/data/.cache/huggingface")

        self.proc = subprocess.Popen(
            [
                VLLM_BIN, "serve", MODEL_ID,
                "--host", "127.0.0.1",
                "--port", str(VLLM_PORT),
                "--served-model-name", MODEL_ID,
                "--max-model-len", "32768",
                "--gpu-memory-utilization", "0.90",
                "--reasoning-parser", "qwen3",
            ]
        )

        deadline = time.time() + 1700
        while time.time() < deadline:
            if self.proc.poll() is not None:
                raise RuntimeError(f"vLLM exited with code {self.proc.returncode}")
            try:
                if httpx.get(f"{VLLM_URL}/health", timeout=2).status_code == 200:
                    break
            except httpx.HTTPError:
                pass
            time.sleep(2)
        else:
            raise RuntimeError("vLLM did not become healthy in time")

        self.client = httpx.AsyncClient(base_url=VLLM_URL, timeout=600)

    def teardown(self):
        self.proc.terminate()

    async def _proxy(self, path: str, request: Request):
        body = await request.json()
        if body.get("stream"):
            req = self.client.build_request("POST", path, json=body)
            upstream = await self.client.send(req, stream=True)

            async def relay():
                try:
                    async for chunk in upstream.aiter_raw():
                        yield chunk
                finally:
                    await upstream.aclose()

            return StreamingResponse(
                relay(),
                status_code=upstream.status_code,
                media_type="text/event-stream",
            )
        resp = await self.client.post(path, json=body)
        return JSONResponse(resp.json(), status_code=resp.status_code)

    @fal.endpoint("/v1/chat/completions")
    async def chat_completions(self, request: Request):
        return await self._proxy("/v1/chat/completions", request)

    @fal.endpoint("/v1/completions")
    async def completions(self, request: Request):
        return await self._proxy("/v1/completions", request)
```

### How the app works

* **Separate virtual environment.** The Dockerfile installs vLLM in `/opt/vllm`. The fal runtime pins its own version of `fastapi`, and recent vLLM releases need a different version. Two environments prevent the conflict. See [Use a Custom Container Image](../../documentation/development/use-custom-container-image.md).
* **Weights on `/data`.** vLLM downloads the weights through `huggingface_hub`, which uses `HF_HOME`. fal sets `HF_HOME` to `/data/.cache/huggingface`, so the first runner downloads the weights and later runners read them from `/data`. See [Use Persistent Storage](../../documentation/development/use-persistent-storage.md).
* **Startup timeout.** The first start builds the image, downloads the weights, and loads them on the GPU. `startup_timeout = 1800` gives `setup()` up to 30 minutes.
* **Concurrent requests.** vLLM batches the requests that arrive at the same time. `max_multiplexing = 32` lets one runner accept up to 32 requests at the same time. `max_concurrency` sets the maximum number of runners. See [Scaling Configuration](../../documentation/deployment/scaling-configuration.md).
* **Reasoning output.** `--reasoning-parser qwen3` puts the thinking text of Qwen3 in the `reasoning` field of the message, apart from `content`. In streamed responses, the thinking text arrives in `delta.reasoning`.

### Gated models

To serve a gated model, for example a Llama or Gemma checkpoint, accept the license on Hugging Face. Then store your token as a fal secret:

```bash theme={null}
fal secrets set HF_TOKEN=hf_your_token
```

fal injects the secret into the runner as an environment variable, and vLLM reads `HF_TOKEN` from the environment. If your account does not expose secrets to apps by default, add `secrets = ["HF_TOKEN"]` to the app class. See [Secrets](../../documentation/development/manage-secrets-securely.md).

### Run and deploy

> [!NOTE]
>
> The Dockerfile sets the runtime to Python 3.11, and fal sends the `fal.App` class from your machine to the runner. Run these commands from Python 3.11.

1. Install fal:

```bash theme={null}
pip install fal
```

2. Log in:

```bash theme={null}
fal auth login
```

3. Test the app on a real runner. This command builds the image, downloads the weights, and prints the URL of a temporary app:

```bash theme={null}
fal run app.py::Qwen3LLM --auth private
```

4. Deploy the app:

```bash theme={null}
fal deploy app.py::Qwen3LLM
```

The deployed app is available at `https://fal.run/your-username/qwen3-8b-llm`.

### Larger models

To serve a model that does not fit on one GPU, set `num_gpus` to the number of GPUs. Then pass `--tensor-parallel-size` with the same number to `vllm serve`. You can also choose a machine type with more GPU memory, such as `GPU-H200` or `GPU-B200`. See [Machine Types](../../documentation/deployment/machine-types.md).

## Call the LLM with an OpenAI client

The app accepts the OpenAI chat completions format. Set the base URL of the client to the `/v1` path of your app. fal authenticates with the `Authorization: Key` header, so pass your fal key in `default_headers`:

```python theme={null}
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://fal.run/your-username/qwen3-8b-llm/v1",
    api_key="not-needed",
    default_headers={"Authorization": f"Key {os.environ['FAL_KEY']}"},
)

response = client.chat.completions.create(
    model="Qwen/Qwen3-8B",
    messages=[{"role": "user", "content": "Explain open-weight models in two sentences."}],
    max_tokens=2048,
)
print(response.choices[0].message.content)
```

> [!NOTE]
>
> Qwen3 thinks before it answers, and the thinking tokens count toward `max_tokens`. If `max_tokens` is too low, the response can stop before the answer starts, and `content` is empty.

To stream the tokens as vLLM generates them, set `stream=True`:

```python theme={null}
stream = client.chat.completions.create(
    model="Qwen/Qwen3-8B",
    messages=[{"role": "user", "content": "Write a haiku about GPUs."}],
    max_tokens=2048,
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

You can also call the app with `curl`:

```bash theme={null}
curl -X POST "https://fal.run/your-username/qwen3-8b-llm/v1/chat/completions" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen3-8B",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

The `model` value must match the `--served-model-name` value in `app.py`.

## Method 2: Direct Server Mode

With Direct Server Mode, fal forwards all requests to a port in your container. You do not write a `fal.App`. Configure the app in `pyproject.toml` as follows:

1. Set `image` to the official vLLM or SGLang image.
2. Set `entrypoint` and `cmd` to start the OpenAI-compatible server.
3. Set `exposed_port` to the server port.

See [Migrate an External Docker Server](../../documentation/development/migrate-external-docker-server.md) for the full guide.

> [tab] vLLM
>
> ```toml pyproject.toml theme={null}
> [tool.fal.apps.qwen3-vllm]
> auth = "private"
> machine_type = "GPU-H100"
> exposed_port = 8000
> keep_alive = 300
> max_multiplexing = 32
> startup_timeout = 1800
>
> [tool.fal.apps.qwen3-vllm.image]
> image = "vllm/vllm-openai:v0.34.0"
> entrypoint = ["vllm"]
> cmd = [
>   "serve", "Qwen/Qwen3-8B",
>   "--host", "0.0.0.0",
>   "--port", "8000",
>   "--max-model-len", "32768",
>   "--reasoning-parser", "qwen3",
> ]
> ```

> [tab] SGLang
>
> ```toml pyproject.toml theme={null}
> [tool.fal.apps.qwen3-sglang]
> auth = "private"
> machine_type = "GPU-H100"
> exposed_port = 30000
> keep_alive = 300
> max_multiplexing = 32
> startup_timeout = 1800
>
> [tool.fal.apps.qwen3-sglang.image]
> image = "lmsysorg/sglang:v1.0.0"
> entrypoint = ["python3", "-m", "sglang.launch_server"]
> cmd = [
>   "--model-path", "Qwen/Qwen3-8B",
>   "--host", "0.0.0.0",
>   "--port", "30000",
>   "--reasoning-parser", "qwen3",
> ]
> ```

The server must listen on `0.0.0.0` and on the same port as `exposed_port`. Do not add a `health_check` table that points to the `/health` route of vLLM. In a test with this configuration, fal did not send requests to the server. See the [pyproject.toml reference](../../api-reference/python-sdk/pyproject-toml.md) for all fields.

Test the app by its name:

```bash theme={null}
fal run qwen3-vllm --auth private
```

Deploy the app:

```bash theme={null}
fal deploy qwen3-vllm
```

fal forwards the request paths without changes. Use the same OpenAI client as in Method 1, with the base URL `https://fal.run/your-username/qwen3-vllm/v1`.

The two servers put the thinking text of Qwen3 in different fields. vLLM uses `reasoning`. SGLang uses `reasoning_content`.

## Next steps

* [Deploy a Hugging Face Model](deploy-hugging-face-model.md) to serve other open-source models from the Hub.
* [Optimizing Cold Starts](../../documentation/serverless/optimizations/optimize-cold-starts.md) to start new runners faster.
* [Scale Your Application](../../documentation/deployment/scale-your-application.md) to set the number of warm runners and the scaling limits.
* [Calling Your Endpoints](../../documentation/development/calling-your-endpoints.md) for queue, webhook, and streaming options.

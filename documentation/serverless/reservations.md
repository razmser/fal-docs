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

# Reserved GPU Capacity and Burst on fal Serverless

> Reserved vs on-demand GPU on fal Serverless. Compare on-demand, reserved, and reserved baseline plus burst, and learn how to size a reservation for production traffic.

fal Serverless gives you three ways to get GPU capacity for your apps. You can run on demand, reserve GPUs, or reserve a baseline and burst above it. This page compares the three options and explains how to choose a reservation size.

fal recommends a reserved baseline plus burst for production workloads. The goal is simple. Your app gets cheaper, better, and more reliable capacity than on-demand alone.

## The three options

| | On-demand | Reserved | Reserved baseline plus burst |
| - | - | - | - |
| **Capacity guarantee** | No | Yes, for the reserved GPUs | Yes, for the baseline |
| **Idle cost** | None. Runners scale to zero. | You pay for reserved GPUs when they are not busy. | You pay for the baseline when it is not busy. |
| **Rate** | List price | Lower than on-demand | Reservation rate on the baseline, burst rate above it |
| **Cold starts** | Possible on every new runner | None on the reserved GPUs | None on the baseline. Possible on burst. |
| **Traffic peaks** | Served when GPUs are available | Limited to the reservation | Served by burst capacity |
| **Best for** | Tests, prototypes, and low or irregular traffic | Flat, steady traffic | Most production traffic |

![A daily GPU traffic curve with an daily low point, a daytime peak, and a launch spike. A flat Reserved band covers the baseline. Above it is a Burst band. During the day, the traffic above the reservation is shaded as traffic on burst. A launch spike in the evening rises close to the top of the Burst band.](https://mintcdn.com/fal-d8505a2e/UdS38Gif1uzw3Djd/images/serverless/reservations/reserve-and-burst-light.svg?fit=max\&auto=format\&n=UdS38Gif1uzw3Djd\&q=85\&s=c7958d57e2209e41cc05700fc9b29e4a)

### On-demand (scale to zero)

On-demand runners start when requests arrive and stop when traffic stops. You pay [per second](pricing.md) only while a runner is alive. There is no idle cost when your app has no traffic.

On-demand has no capacity guarantee. Your runners come from a pool that all customers share. When the pool is busy, a new runner can wait for a GPU. Each new runner can also have a [cold start](optimizations/optimize-cold-starts.md).

### Reserved

A reservation gives you a fixed number of GPUs for a contract term. These GPUs are yours for the full term. The reservation rate is lower than the on-demand rate.

You pay for reserved GPUs whether they are busy or not. If your traffic drops below the reservation, some GPUs are idle for that time. A reservation alone also does not serve traffic above the reserved GPU count.

### Reserved baseline plus burst

This option combines the two. You reserve the GPUs that your app needs at all times. Burst capacity serves the traffic above that baseline.

Most of your traffic runs on the baseline at the reservation rate. Peaks run on burst capacity, so you do not pay for peak capacity all day.

## How the parts work

A reservation contract has two parts, reserved and burst. Each part applies to one machine type, such as H100, H200, B200, or B300.

| Part | What it is | Guaranteed |
| - | - | - |
| **Reserved** | GPUs dedicated to you for the term, at the lowest rate. fal bills reserved GPUs whether you use them or not. | Yes |
| **Burst** | Scaling above your reservation, from the shared pool. fal bills burst per second at your contract's burst rate. | No |

Your contract sets how far you can burst. To scale past your burst limit, [talk to your account team](https://fal.ai/enterprise#contact-sales).

## What you get with a reservation

* **Guaranteed GPUs for the term.** The reserved GPUs are yours until the term ends. A new customer on the platform does not take them.
* **No cold starts on the baseline.** The reserved baseline runs on warm runners, so baseline traffic has no cold starts. Cold starts can occur only on burst capacity.
* **Isolation from other customers' traffic spikes.** A traffic spike from a different customer cannot take your reserved capacity.
* **Predictable spend.** The reservation rate stays the same for the full term. You know what each part of your contract costs.

## Choose the reservation size

The reservation size is a trade-off between idle time and the amount of traffic on warm, guaranteed runners.

![Smaller reservation. The same daily traffic curve with a low reserved line near the daily low point. Most traffic is above the line and runs on burst. Almost no reserved GPUs are idle.](https://mintcdn.com/fal-d8505a2e/UdS38Gif1uzw3Djd/images/serverless/reservations/smaller-reservation-light.svg?fit=max\&auto=format\&n=UdS38Gif1uzw3Djd\&q=85\&s=ffc4189db7ed5729abe98a1ef629550b)

![Larger reservation. The same daily traffic curve with a high reserved line. Most traffic runs on reserved GPUs. Outside peak hours, the gap between the line and the curve shows idle reserved GPUs.](https://mintcdn.com/fal-d8505a2e/UdS38Gif1uzw3Djd/images/serverless/reservations/larger-reservation-light.svg?fit=max\&auto=format\&n=UdS38Gif1uzw3Djd\&q=85\&s=8f3d579f20ac74eb81784112a3645991)

| | Smaller reservation | Larger reservation |
| - | - | - |
| **Reserve** | Near your daily low point of traffic | Near your normal peak, or the capacity that you expect to need during the term |
| **You get** | Lower committed spend and little idle time | A lower rate, more traffic on warm runners, and a price that stays locked for the full term |
| **You give up** | More traffic runs on burst. Burst costs more per GPU-hour, has no guarantee, and can have cold starts. | Higher committed spend and some idle time outside peak hours |

Latency-critical workloads that face your customers usually need a larger reservation. Batch jobs and internal workloads can use a smaller one. Many teams reserve the load that is always on, then add capacity for the workloads that cannot wait.

To size a reservation, start with your GPU usage over 24 hours. A 7-day pattern is better because weekend traffic is often different. The fal team uses this pattern to find your baseline and your peaks.

## Why burst-only capacity fails when GPUs are scarce

Some platforms sell only burst capacity, with no reservation and no limit on scale. This works well until GPUs become scarce.

1. GPUs are finite. Each provider has a fixed pool of GPUs at any time.
2. A burst-only provider puts all customers into one shared pool, with no GPUs reserved for any customer.
3. When GPUs are scarce, all customers compete for the same GPUs. A new large customer can take capacity that an existing customer needs.
4. As a result, no customer has guaranteed performance. Reliability can get worse as the provider grows.

On fal, each customer's baseline is reserved. fal and the customer agree burst volumes before the term starts, so fal can plan capacity for them. When fal adds a new customer, existing customers keep their reserved capacity.

## When to reserve

A reservation is a good fit for these workloads:

* **Steady production traffic.** If your app serves traffic all day, reserve the part that never goes away.
* **Launches.** Reserve capacity before a launch. Burst above it when traffic grows.
* **Latency-critical workloads that face customers.** Keep the most traffic possible on warm runners with no cold starts.
* **Region requirements.** Reserve GPUs in the regions where your users or devices are.

On-demand is a good fit for prototypes, tests, and traffic that is low or irregular.

## Customer examples

> [!NOTE]
>
> "Elasticity is what's changed how we work. Standing up a new model fleet on fal Serverless, sizing it against real traffic, and scaling without hardware procurement helped make our Suno v6 rollout possible."
>
> Georg Kucsko, CTO and Cofounder, Suno

* **[Facetune](https://fal.ai/case-studies/facetune)** runs nearly 70 latency-critical AI features and services on fal Serverless. Dedicated reserved capacity covers the Facetune baseline. At peak, the same apps burst onto the shared pool.
* **[Dream Labs](https://fal.ai/case-studies/dream-labs)** reserved B200 GPUs in three US regions: West, Central, and East. Each region runs its own deployment, so each robot connects to a nearby GPU. When traffic is more than the reservation, the same apps burst onto the shared pool.

## See your reservation in the dashboard

The [Capacity page](https://fal.ai/dashboard/capacity) in the fal dashboard shows how your apps use GPU capacity. To open it, go to **Serverless > Capacity**.

The Capacity page shows this information:

* **GPU usage over time.** A chart shows the GPUs that your account uses across all apps. A dashed **Burst limit** line shows the account-wide limit on concurrent GPUs.
* **A breakdown per machine type.** Each GPU type has its own chart, with lines for your reserved GPUs and your contract's limits.
* **Limit indicators.** The app and runner views show a warning when your usage approaches your limit or reaches it.

![An illustrative GPU usage chart for one day. A usage line rises above a solid Baseline line during the day and stays below a dashed Burst limit line. The chart has no numbers.](https://mintcdn.com/fal-d8505a2e/UdS38Gif1uzw3Djd/images/serverless/reservations/capacity-illustrative-light.svg?fit=max\&auto=format\&n=UdS38Gif1uzw3Djd\&q=85\&s=4960012b31e56663ab03d831c7d18641)

Illustrative example. Your Capacity page shows your account's real usage.

Use this page to compare your traffic with your reservation. If your usage is often above the baseline, a larger reservation can move more traffic onto warm, reserved runners. If your usage is often below the baseline, some reserved GPUs are idle.

### Request more capacity

Click **Request more capacity** on the Capacity page when you need a higher baseline reservation or a higher burst limit. The dialog tells you how to contact your account team or fal support. To plan a new reservation or change its size, [talk to sales](https://fal.ai/enterprise#contact-sales).

## Talk to sales

The fal team can help you find the right reservation size for your traffic. Send the pattern of your GPU usage over 24 hours or 7 days. The team then recommends a reservation and a burst limit.

> [card] [Talk to sales](https://fal.ai/enterprise#contact-sales)
>
> Plan a reserved baseline plus burst for your production workload.

## Related pages

> [card] [Serverless Pricing](pricing.md)
>
> How per-second billing works for each runner state.

> [card] [Optimizing Costs](optimizations/optimizing-costs.md)
>
> Reduce idle time and increase runner utilization.

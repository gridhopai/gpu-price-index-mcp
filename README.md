# GridHop GPU Price & Carbon Index

[![mcptry](https://mcptry.com/badge/io.github.gridhopai/gpu-price-index)](https://mcptry.com/servers/io.github.gridhopai/gpu-price-index)

A free, read-only [MCP](https://modelcontextprotocol.io) server that tells an AI agent what a GPU costs to rent right now, across several clouds and marketplaces, and how clean the electricity is where that GPU sits.

Prices, availability, history and carbon need no account, no API key and nothing to install. Whole-job cost (moving your dataset in and the results out) needs a free GridHop account: see [Whole-job cost](#whole-job-cost-sign-in-once). It cannot rent anything; it only answers questions.

Want your agent to actually run the job, not just price it? That is [GridHop](https://gridhop.dev/?src=github), coming next. [Talk to us](https://gridhop.dev/contact?src=github).

```
https://gridhop.dev/v1/mcp
```

## Add it to your agent

**Claude Code**

```
claude mcp add --transport http gridhop https://gridhop.dev/v1/mcp
```

Or as a plugin, which keeps itself up to date:

```
/plugin install gridhop --marketplace gridhopai/gpu-price-index-mcp
```

On Claude Code older than 2.1.275: `/plugin marketplace add gridhopai/gpu-price-index-mcp`, then `/plugin install gridhop@gridhop`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "gridhop": { "url": "https://gridhop.dev/v1/mcp" } } }
```

**Any other MCP client**: streamable HTTP, URL above, no authentication for prices.

### Whole-job cost: sign in once

`find_offers` with `data_at`, `data_gb` or `results_gb` works out the whole job: the machine, moving the data in and taking the results out. That needs a free GridHop account: 50 whole-job costs a month, no monthly limit on [Pro](https://gridhop.dev/pricing). Without one, those arguments are left out and a warning says why, so your agent still gets the prices. The [job cost page](https://gridhop.dev/job-cost) needs no account.

- **claude.ai, Claude Desktop and Claude mobile:** add a custom connector with the URL `https://gridhop.dev/v1/mcp/account`. It asks you to sign in with your email, then to allow Claude.
- **Claude Code, Cursor and other clients:** make a key on [your account page](https://gridhop.dev/account) and send it as a header:

```
claude mcp add --transport http gridhop https://gridhop.dev/v1/mcp/account --header "Authorization: Bearer YOUR_KEY"
```

`/v1/mcp/account` answers 401 with OAuth protected-resource metadata (RFC 9728), so clients that sign in by OAuth find the sign-in on their own.

### From a script: the HTTP API

The same search answers a plain HTTP request with JSON, no MCP client needed. It takes a key from [your account page](https://gridhop.dev/account); a free account will do.

```
curl -s -G https://gridhop.dev/v1/offers \
  -H 'Authorization: Bearer YOUR_KEY' \
  -d gpu_class=RTX5090 -d hours=2 -d disk_gb=40 \
  -d min_cpu_cores=8 -d exclude_countries=CN,VN
```

Parameters are the arguments of [`find_offers`](#find_offers); lists take commas. The answer is the tool's result. `hours` alone adds `job_total_usd` (machine and disk) and ranks by it. On a free account the answer has `job_costs_left`, the whole-job costs left this month. A search with `hours`, `data_at` or `results_gb` counts as a whole-job cost: 50 a month free, no monthly limit on Pro. Errors are `{"error": {"code", "message"}}` with status 400, 401, 429 or 503.

## What you can ask

- "What's the cheapest RTX 4090 I can rent right now?"
- "Find an 8×H100 machine in a datacenter, under $25 an hour."
- "Which A100 offer runs on the cleanest grid?"
- "Compare T4 prices on AWS, Azure and Google Cloud in Europe."
- "What does an 8×H100 machine cost on demand on AWS and on Azure, and how much cheaper is spot?"
- "Which GPUs with at least 48 GB can I rent, and what do they cost?"
- "My 5 TB dataset is in S3 in us-east-1. Where is an 8×H100 job of 200 hours cheapest, counting the cost of moving the data?"
- "I'll run this training six times this year at different providers. Is it worth copying the data out of AWS once?"
- "Has the H100 price gone up or down this week?"
- "Which European grid is cleanest right now, and when is power cheapest in Texas?"

## The tools

| Tool | What it answers |
| --- | --- |
| `find_offers` | The cheapest or cleanest offers for a GPU class right now. |
| `list_gpus` | Which GPU classes are on offer: VRAM, providers, machine sizes, cheapest on-demand and spot price. |
| `price_history` | How the cheapest price of a class has moved, per day or per hour. |
| `grid_carbon` | How clean and how expensive the electricity is on each power grid, now and at its best hour. |
| `gpu_availability` | Whether a GPU class can be rented now and how that looked over the last week, from the providers that say so. |
| `plan_data_move` (Pro) | A step-by-step plan for getting a dataset to the machine. Listed only to a [Pro](https://gridhop.dev/pricing) account, through `/v1/mcp/account`. |

### `find_offers`

| Argument | Meaning |
| --- | --- |
| `gpu_class` (required) | GPU model. Loose forms work: `4090`, `RTX 4090`, `H100`, `A100-80GB`. |
| `count` | GPUs on one machine. Default 1. |
| `vram_min` | Minimum VRAM per GPU, GB. |
| `region_filter` | Two-letter country codes, e.g. `["US", "DE"]`. |
| `continents` | Any of `africa`, `asia`, `europe`, `north_america`, `oceania`, `south_america`. |
| `us_states` | Two-letter US state codes, e.g. `["TX", "CA"]`. Cloud regions count as the state the provider documents (AWS `us-east-1` is `VA`). |
| `tier` | `datacenter` drops independent marketplace hosts. |
| `max_price_hr` | Ceiling in USD per hour for the whole machine. |
| `providers` | Any of `vastai`, `runpod`, `nebius`, `nebius_spot`, `coreweave`, `lambda`, `ovh`, `verda`, `verda_spot`, `hyperstack`, `crusoe`, `hetzner`, `cloudrift`, `jarvislabs`, `jarvislabs_spot`, `oci`, `aws`, `aws_spot`, `azure`, `azure_spot`, `gcp_spot`. `aws`, `azure`, `nebius`, `verda`, `coreweave`, `lambda`, `ovh`, `hyperstack`, `crusoe`, `hetzner`, `cloudrift`, `jarvislabs` and `oci` (Oracle Cloud) are on-demand prices; the `_spot` ones are spot prices. |
| `include_interruptible` | Omit for on-demand prices plus AWS, Azure, Google Cloud and Nebius spot. `true` adds marketplace minimum bids. `false` drops all spot, which removes Google Cloud entirely. |
| `min_reliability` | Drop hosts below this provider reliability score. Default 0.9. |
| `min_cpu_cores` | Drop machines with fewer CPU cores. Only Vast.ai states it per machine; other offers are kept and named in a warning. |
| `disk_gb` | Disk the job needs, GB. Drops Vast.ai machines with less, and adds `storage`: what that disk costs. |
| `min_download_mbps` | Drop machines measured below this download speed, Mbit/s. Vast.ai only; offers with no figure are kept. |
| `min_dlperf` | Drop machines below this DLPerf score, Vast.ai's own estimate of deep-learning speed for all the offer's GPUs together. Vast.ai only; offers with no score are kept. |
| `min_cuda` | Drop machines whose driver supports only an older CUDA version, e.g. `12.8`. Vast.ai only; offers with no figure are kept. |
| `exclude_countries` | Two-letter codes of countries to leave out, e.g. `["CN", "VN"]`. Offers with no location are kept and named in a warning. |
| `include_unverified` | `true` adds Vast.ai hosts that Vast.ai has not verified. Left out by default; many of the lowest marketplace prices come from them. |
| `only_available` | `true` keeps only offers whose provider says a machine can be rented now (`availability` is `free_now`, `high`, `medium` or `low`). Providers that publish no availability are dropped. |
| `network` | The network between servers, for training across several machines. `multi_node` keeps machine types whose provider states a cluster network, `infiniband` only InfiniBand. Default `any`. Machines whose network is not stated are dropped. |
| `max_carbon_g_kwh` | Only hosts on a grid at or below this carbon intensity. |
| `sort_by` | `price` (default), `carbon`, or `total`: the cost of the whole job, the default once `hours` is given with `data_at` and `data_gb` or with `results_gb`. |
| `data_at` | Where your dataset is now, as `cloud:region`: `aws:us-east-1`, `azure:eastus`, `gcp:us-central1`. Goes with `data_gb`. Needs a free account. |
| `data_gb` | Size of the dataset, GB. |
| `results_gb` | Size of what comes back out of the machine (results, checkpoints), GB. Each offer then says what its provider charges to take it out. Needs a free account. |
| `hours` | How long you need the machine. In the MCP tool it gives a job total only together with `results_gb` (0 is fine) or `data_at`; the HTTP API gives one with `hours` alone. |
| `jobs`, `months` | How many times the data will be needed outside its cloud, and over how many months. Default 1 and 1. |
| `limit` | Up to 50 offers. Default 10. |

Each offer comes back with provider, GPU class and count, price per hour, country and region, host tier, reliability score, whether it can be interrupted, and where known: grid carbon intensity (g CO₂/kWh), how old that reading is, the grid zone it refers to, and a rough estimate of grams of CO₂ per hour for the GPUs at full load.

One offer from a real answer to "cheapest RTX 4090 in the US" (15 November 2026):

```json
{
  "provider": "vastai",
  "gpu_class": "RTX4090",
  "gpu_count": 1,
  "vram_gb": 24,
  "price_usd_hr": 0.575,
  "price_per_gpu_hr": 0.575,
  "region": "Texas",
  "country": "US",
  "tier": "community",
  "reliability": 0.995,
  "interruptible": false,
  "carbon_g_kwh": 410,
  "carbon_source": "eia",
  "carbon_lag_h": 48,
  "est_gco2_per_hr": 184,
  "grid_zone": "US-TEX-ERCO",
  "carbon_uncertain": false,
  "price_observed_at": "2026-11-15T14:00+00:00"
}
```

| Field | Meaning |
| --- | --- |
| `price_usd_hr`, `price_per_gpu_hr` | List price for the whole machine, and per GPU. |
| `state` | US state of the host, two-letter code, where known. |
| `tier` | `datacenter`, or `community` for an independent host on a marketplace. |
| `reliability` | The provider's own score, 0 to 1. Empty where the provider publishes none. |
| `verified` | `false` for a Vast.ai host that Vast.ai has not verified (only with `include_unverified`); `true` for a verified Vast.ai host or a cloud selling its own machines; empty where the provider publishes no such flag (RunPod). |
| `stock` | RunPod: its own stock level for that GPU and tier, `high`, `medium` or `low`. CloudRift: `on_request` when CloudRift listed the model with no free node when its prices were read (`price_observed_at`); empty otherwise, which is not a promise of a free node. |
| `availability` | What the provider itself says about a machine being free now, the same words for every provider: `free_now` (a Vast.ai listing, idle when it was read: it can be rented by someone else within minutes, so check it before renting), `high` / `medium` / `low` / `none` (RunPod's stock level, Nebius's capacity level), `on_request` (CloudRift listed the model with no free node), `unknown` (the provider publishes no availability, or the reading is more than a few hours old). A level is the provider's signal, not a promise that a launch will succeed. |
| `availability_at` | When that reading was taken. Empty with `unknown`. |
| `interruptible` | `true` for spot and bid prices: the machine can be taken back. |
| `price_observed_at` | When the price was read from the provider: up to about a day earlier for cloud price lists, which change rarely. |
| `signup_url` | RunPod and Vast.ai offers only: GridHop's referral link to that provider. See [How GridHop earns](#how-gridhop-earns). |
| `source_url` | CloudRift offers only: CloudRift's console, linked at CloudRift's request. Not a referral link. |
| `egress` | What the provider says about data out of its machines: `free`, `charged` (AWS, Azure, Google Cloud), `per_host` (Vast.ai), `quota` (Oracle Cloud, and OVHcloud in Singapore and Sydney) or `not_stated` (the provider's pages do not say; not the same as free). |
| `bw_in_usd_tb`, `bw_out_usd_tb` | Vast.ai offers only: the host's own price for data in and out, USD per TB. |
| `download_mbps` | Vast.ai offers only, where known: the machine's own download speed as Vast.ai measured it, Mbit/s. |
| `cpu_cores`, `disk_available_gb`, `storage_usd_gb_month` | Vast.ai offers only: the machine's CPU cores, free disk, and the host's price for disk. |
| `storage` | With `disk_gb`: what that disk adds per hour and, with `hours`, for the job. `terms` is `per_host` (Vast.ai, beyond the 8 GB in its price per hour), `listed` (RunPod) or `not_stated`. |
| `data_transfer` | With `data_at`: the route to this machine (`same_region`, `same_cloud` or `internet`), what one copy of the dataset costs, the price per GB, and the `hours` the copy takes. `gbps` is the speed that assumes and `speed` where it comes from: `host`, the Vast.ai machine's own measured download speed, or `assumed`, 1 Gbit/s, since the other providers publish none. For a Vast.ai offer it includes the host's charge for data coming in (`ingress_usd`). |
| `results_transfer` | With `results_gb`: the provider's `egress` terms and what taking that much out costs, or empty where the terms are not stated. |
| `job_total_usd` | With `hours` as well: machine hours plus the data moved in and out, and the disk with `disk_gb`. |
| `job_total_missing` | With `job_total_usd`: the costs it leaves out because the provider gives no figure (`storage`, `results_transfer`, `data_in`). Empty when everything asked for is counted. |
| `dlperf`, `cuda_max` | Vast.ai only: its DLPerf score, and the highest CUDA version the driver supports. |
| `offer_id`, `machine_id` | [Pro](https://gridhop.dev/pricing) accounts, Vast.ai only: Vast.ai's own ids. The offer's changes when it is listed again, so check it at Vast.ai before renting. |
| `break_even_hours` | Hours of running after which this offer's lower hourly price has paid for the move. Empty when it is not cheaper per hour than staying put. |
| `carbon_g_kwh` | Grid carbon intensity, g CO₂eq per kWh. Empty where no open data covers the grid. |
| `carbon_source` | `entsoe_gen` (Europe), `neso` (Great Britain) or `eia` (US). |
| `carbon_lag_h` | Age of the carbon reading in hours. 0 to 3 is live; US readings are 24 or 48 (same hour of day, one or two days earlier). |
| `est_gco2_per_hr` | Rough grams of CO₂ per hour: carbon intensity × nameplate GPU power × GPU count. |
| `grid_zone` | The power grid the reading refers to. Pass it to `grid_carbon` for more. |
| `carbon_uncertain` | `true` when part of that grid's generation has no fuel type and the mix is partly assumed. |

The answer wraps the offers with `observed_at` (snapshot time), `total_matching`, `warnings` (things the agent should tell you, such as stale carbon readings), and `sources`.

#### Counting the data

A cheaper GPU hour can be the dearer job once the dataset has to leave the cloud it lives in. Say where the data is and how big, and the tool prices the move for every offer at that cloud's list prices:

| Route | Price |
| --- | --- |
| Same cloud, same region | Free. |
| Same cloud, another region | The cloud's inter-region rate: AWS $0.02 per GB; Azure and Google Cloud $0.02 inside North America or Europe, $0.05 between them, $0.08 on the long routes. |
| Any other provider | The cloud's internet egress rate, tiered by volume: AWS from $0.09 per GB, Azure from $0.087, Google Cloud from $0.12, after the first 100 GB a month. |

The answer also gives:

- `stay_put`: the cheapest on-demand machine of that class in the region the data is in, to compare against. Empty when the cloud does not list the class there.
- `staging`: what it costs to take the dataset out `jobs` times over `months`, paying the egress every time or once into low-cost object storage that charges little or nothing to read from (list prices; one kind reads free without limit, another free up to three times the stored size a month). From the second move the one-off copy is usually the cheaper way; it suits data that changes little.

Example: 5 TB in AWS `us-east-1`, an 8×H100 machine for 200 hours (26 November 2026). Staying on AWS: $55.04 an hour, $11,008. Nebius in Finland: $36 an hour plus $441 to move the data, $7,641, ahead after 23 hours. With 100 TB the move costs $7,812 and takes about 220 hours at 1 Gbit/s, and staying put is cheaper unless the job runs past 410 hours.

Taking results out costs nothing at most GPU clouds. From their own pages (8 December 2026): CoreWeave, Crusoe, Hyperstack, Nebius, CloudRift, Hetzner and RunPod (24 December 2026) say data in and out is free; OVHcloud too, except Singapore and Sydney (1,024 GB a month, then €0.069 per GB). Oracle Cloud includes 10 TB a month, then $0.0085 to $0.05 per GB depending on the region (21 December 2026). AWS, Azure and Google Cloud charge their internet egress rate. Each Vast.ai host sets its own price per TB, both ways, and every Vast.ai offer carries it. Lambda, Verda and Jarvis Labs do not say, so `results_transfer` leaves them empty rather than guess.

These are list prices. Not counted: committed-use discounts, private interconnects, the clouds' free-egress programmes for customers who leave, and storage at the destination, all of which change the real bill. Copy time assumes one sustained speed; real links vary widely.

Vast.ai's search returns only part of the machines that match, so its rows are a sample: it may have more, and cheaper, than are listed. A warning says so whenever they are in the results.

RTX 4090, 5090 and 3090 are consumer cards: only the marketplaces (Vast.ai, RunPod) rent them out, no cloud does. If you ask a cloud provider for one, or ask for a datacenter and none has it, the answer says so and adds `alternatives`: datacenter cards with at least as much memory (L4, A10, A6000, L40S and the like), cheapest first.

### `list_gpus`

One optional argument, `vram_min` (GB). Returns one row per GPU class, cheapest first, with `vastai_machines_listed` (machines of that class free to rent on Vast.ai now) and `runpod_stock` where those providers list it.

### `gpu_availability`

One argument, `gpu_class`. For each matching class, what the providers that report availability say, now and over the last 7 days:

- **Vast.ai**: machines listed now (each is an idle machine), the low, typical and high count over the week, and the share of the time with at least one. Minimums, since its search shows a changing part of its listings. Hosts with reliability 0.9 or more that Vast.ai has verified.
- **RunPod**: its stock level per tier now, and the share of the time at each level.
- **Nebius**: its capacity advisor's level for on-demand and preemptible VMs now, and the share of the time at each level.

Other providers publish prices without availability and are not covered.

### `price_history`

| Argument | Meaning |
| --- | --- |
| `gpu_class` (required) | As for `find_offers`. `H100` returns one series per variant. |
| `granularity` | `daily` (default) or `hourly` (last 72 hours). |
| `days` | How far back, 1 to 90. Default 14. |

Each point has the cheapest on-demand price seen, the typical one (median of that day's lows across snapshots), the cheapest AWS, Azure, Google Cloud or Nebius spot price, all per GPU, and how much of the day has data (24 for a complete day). A summary gives the low, the high and the change over the period. Prices follow `find_offers`' defaults: no marketplace minimum bids, no hosts under 0.9 reliability. History starts 1 November 2026 and is hourly from 10 November.

### `grid_carbon`

| Argument | Meaning |
| --- | --- |
| `region_filter` | Two-letter country codes. |
| `grid_zone` | One grid by id, e.g. `SE-SE3`, `US-TEX-ERCO`. The ids match `grid_zone` on offers. |
| `sort_by` | `carbon` (default, cleanest first) or `power_price`. |
| `limit` | Up to 60 grids. Default 20. |

Per grid: carbon intensity now and how old the reading is, the low and high of the last 24 hours and when, the hour of day that is usually cleanest, the day-ahead wholesale power price now and the cheapest hour in the next 24. Wholesale prices cover Europe (ENTSO-E), Texas (ERCOT) and California (CAISO); a GPU host may pay a fixed tariff, so a cheap hour on the grid does not by itself make a GPU cheaper.

## Where the data comes from

Every result carries `observed_at`, the time of the snapshot, and each offer its `price_observed_at`.

- **Prices**: Vast.ai and RunPod public listings, Nebius spot prices from Nebius's public spot-price API and its on-demand list prices via the [SkyPilot catalog](https://github.com/skypilot-org/skypilot-catalog) (checked against Nebius's pricing page), CoreWeave on-demand list prices from its public pricing page, Lambda on-demand list prices via the SkyPilot catalog (checked daily against Lambda's pricing page), OVHcloud on-demand prices from its public order catalog (European prices converted from euros at the ECB rate), Verda (formerly DataCrunch) on-demand and spot prices from its public API, Hyperstack, Crusoe and Hetzner on-demand list prices from their public pricing pages, CloudRift on-demand prices from its public pricing page with CloudRift's permission ([console.cloudrift.ai](https://console.cloudrift.ai)), Jarvis Labs on-demand and spot prices from its public pricing page (its datacenters in India, priced in US dollars), Oracle Cloud on-demand list prices via the SkyPilot catalog (checked against Oracle's own price list), AWS EC2 on-demand price files and AWS spot prices via the SkyPilot catalog, the Azure Retail Prices API (pay-as-you-go and Spot), and Google Cloud's Billing Catalog (Spot; vCPU + memory + GPU, added up per machine type).
- **Carbon intensity**: computed from each grid's generation mix with IPCC lifecycle emission factors. Generation data: ENTSO-E Transparency Platform (Europe), NESO Carbon Intensity API (Great Britain, CC BY 4.0), US Energy Information Administration (US).

## What to keep in mind

- **Prices are list prices at snapshot time**, before any fee, and they move. A marketplace machine can be rented by someone else a minute later.
- **AWS, Azure and Nebius have both on-demand and spot prices; Google Cloud has spot only.** Its on-demand prices are not in the index yet, so every Google Cloud row is interruptible and `include_interruptible: false` returns none of them.
- **Nebius spot prices move fast**: with demand, as often as every 15 minutes, several-fold within a day, and they can exceed the on-demand price. A spot price in the index can be behind the current one.
- **AWS spot prices are not live.** AWS has no key-less feed of current spot prices, so they come from the SkyPilot catalog, updated a few times a day: the cheapest availability zone of each region, up to most of a day old. (Until 16 November 2026 this index read an AWS feed that turned out to be frozen since 2024; those prices were wrong and have been removed from the history.)
- **CoreWeave is on-demand only, whole 8-GPU nodes, with no region.** Its pricing page gives one price for all regions, so those rows have no country and no carbon value, and `region_filter` leaves them out. The spot prices on that page are updated by hand every few days, not a live market, so they are not in the index. A CoreWeave account is opened through its sales team.
- **Lambda is on-demand list prices with no region.** Lambda charges the same in every region, and its instances are first come, first served and often sold out, so those rows say what a machine costs, not where one is free. They have no country and no carbon value, and `region_filter` leaves them out.
- **OVHcloud's European prices have no country.** Its catalog gives one euro price for datacenters in several countries and does not say which datacenter sells which machine, so those rows have no country or carbon value and location filters leave them out. Rows from its US catalog are in the US. The dollar price of a European row moves a little from day to day with the exchange rate.
- **Availability is known for three providers only.** Every Vast.ai row is a machine that can be rented now, RunPod publishes a stock level and Nebius a capacity level (`availability`). CloudRift says whether a node is free, but its capacity changes live and GridHop's copy is not, so its rows are at best on request. AWS, Azure, Google Cloud, CoreWeave, Lambda, OVHcloud and the others publish prices without saying whether a machine is free.
- **Cloud rows are list prices, not machines confirmed available.** On AWS and Azure the large GPU types usually need a quota increase first, and Azure Spot capacity can be unavailable. Some Azure sizes are left out until their GPU count is confirmed (NCads A10 v4, RTX PRO 6000, GB200), as are sizes with a fraction of a GPU.
- **Google Cloud rows are what a machine would cost, not proof it is available.** Spot GPU capacity is often unavailable; the tool says so when it shows those rows.
- **Marketplace bid prices are minimum bids**, a floor rather than the price of keeping the machine, so they are left out unless you ask for them.
- **Carbon values cover about half of the offers**: Europe, Great Britain and most US states. Elsewhere the field is empty rather than guessed.
- **US carbon readings are one or two days old** (same hour of day), because the source publishes late. `carbon_lag_h` says how old each reading is.
- **Some readings are estimates.** Where a grid operator reports part of its generation without a fuel type, the offer is marked `carbon_uncertain`.
- Carbon intensity counts what is generated in a grid zone, not imports. The CO₂-per-hour figure uses nameplate GPU power only; it is an estimate, not a measurement.
- **Location filters add up**: a host matches if it is in any country, continent or US state you list (`US` plus `us_states` means only those states). Offers with no published location (Lambda, CoreWeave, RunPod) match none of them.
- Outside the US, Vast.ai gives only a host's country, so countries with several grid zones use one default zone. `grid_zone` shows which.

## What is logged

To see whether the server works and what people look for, each request is logged with: the name and version your agent reports for itself, the country Cloudflare saw the request come from, the tool called, its arguments, and the outcome. **No IP address, account, or anything else that identifies a person is stored.**

## How GridHop earns

The server is free. RunPod and Vast.ai offers carry a `signup_url`: GridHop's referral link to that provider (through `gridhop.dev/go/runpod` or `gridhop.dev/go/vastai`, which count clicks with no data about the visitor). If a new user signs up through it, GridHop gets a share of what they spend there. The link is added to those offers wherever they rank; it does not change which offers are returned, their order or their prices. No other provider pays GridHop.

## Limits

60 requests a minute per client. Beyond that the server answers `429` with a `Retry-After` header. A normal agent session uses a handful.

## Status

Early and free. The server may change; breaking changes will get a new path (`/v2/mcp`).

## What comes next: GridHop

This index is the first public piece of GridHop, a broker for AI agents. Not open yet: your agent will hand over a GPU job with a budget and a deadline, and GridHop will pick the machine and the hour across marketplaces, run it, and return the results, with spend caps enforced on our side, the provider chosen by price and the hour by grid carbon.

It is not open yet. **[Talk to us](https://gridhop.dev/contact?src=github)** if you want to be among the first, and tell us what you would run.

## Licence

The files in this repository are under the [MIT licence](LICENSE). The hosted server and its data are a separate thing: free to use, provided as is, with the data sources credited above.

Questions, wrong prices, a GPU class you could not find: write to [support@gridhop.dev](mailto:support@gridhop.dev) or [open an issue](https://github.com/gridhopai/gpu-price-index-mcp/issues).

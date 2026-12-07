# Cost Management throttling and staggered schedule plan

Status: proposal for review. Nothing here is implemented, committed or deployed.

Prepared: 2026-12-07.

## Question

Can each subscription be scanned at a different time (for example 1.5 hours apart) so that Cost Management never returns HTTP 429?

Short answer: yes, staggering is possible, but the evidence below shows it is not the main fix. Most 429s come from short, shared limits that a staggered schedule cannot avoid, and our own retry policy turns a 5-second wait into a lost cost report. The recommended plan fixes the request handling first and keeps staggering as an optional second phase.

## Evidence

### What the job saw

Scheduled run `rai-devsub-monitor-job-29944260` (Monday 2026-12-07, 15:00 UTC):

| Time (UTC) | Event |
|---|---|
| 15:00:44 | First cost query (Kensho) succeeds |
| 15:01:04 | Second cost query (Anomaly Finder) succeeds |
| 15:01:09 | Third cost query gets HTTP 429; pacing slows to 30 s |
| 15:02–15:09 | Each 429 doubles our interval: 60, 120, 240, 300 s |
| 15:05, 15:09 | RAI AI Integrity Dev and OpenAI RAI Dev give up after the 300 s budget; reported with costs marked HTTP 429 |
| 15:24, 15:48 | Daily cost trend and the retry after the scan fail the same way (our cooldown needs 300 s, budget is 300 s) |

Across the last five days, the job logged 45 Cost Management 429s and 107 other ARM 429s (metrics, Activity Log), which ARM retries absorbed.

### What Cost Management reports

Live test queries (one subscription, 2026-12-07) returned these headers:

| Header | No `ClientType` | `ClientType: RAISubAuditor` |
|---|---|---|
| `remaining-...-clienttype-requests` | `DefaultQuota:0` (earlier call), then 1304 | `DefaultQuota:1997` |
| `...-qpu-remaining` | `QueriesPerHour:334, QueriesPerMin:30, QueriesPer10Sec:0` | `QueriesPerHour:322, QueriesPerMin:18, QueriesPer10Sec:0` |
| `...-qpu-retry-after` / `...-clienttype-retry-after` | 4–5 s | 8 s |
| `remaining-...-tenant-requests` | 19 | 18 |
| `remaining-...-entity-requests` | 3 | 2 |
| `...-qpu-consumed` | 0–1 | 0 |

Microsoft documents the QPU quotas as **per tenant** (12 QPU per 10 s, 60 per minute, 600 per hour; about one QPU per month of data queried) ([Manage costs with automation](https://learn.microsoft.com/azure/cost-management-billing/costs/manage-automation#data-latency-and-rate-limits)). Our tenant is the Microsoft corporate tenant, so every caller at Microsoft shares those buckets.

### Conclusions

1. **Most 429s are short.** The exhausted buckets were the shared 10-second QPU bucket and, without a `ClientType`, the shared default client-type bucket. The server asked for 4–8 seconds.
2. **Our retry policy is the main cause of lost cost data.** It enforces at least 30 s after any 429, doubles to 300 s, and then gives up because the per-query budget is also 300 s. A 5-second server wait became a missing cost report.
3. **`ClientType` gives the job its own client-type bucket.** Without the header we share `DefaultQuota` with every caller that omits it; with it the bucket had 1997 requests left.
4. **The hourly bucket was not exhausted** (322–334 of 600 left), so long cooldowns were not required today. They can still happen when other teams consume the hour; the job must still handle that.
5. **Staggering our subscriptions cannot control the shared buckets.** The job makes only about eight small cost queries per run. Spacing them 1.5 hours apart reduces our own bursts, but other callers can still exhaust the tenant's 10-second bucket at any moment.

## Can the cost queries be batched?

The job makes two Cost Management queries per subscription: the per-resource 30-day costs and the daily subscription totals (for the cost tile and trend chart). These were checked:

| Option | One call for all subscriptions? | Finding |
|---|---|---|
| Query API at management-group scope, grouped and filtered by `SubscriptionId` | Yes | All four subscriptions are under **NonProduction-CoreAI Team** (`c7db5188-c1cc-869c-ba84-0bdf8a1a7b09`). A test query returned HTTP 401 `RBACAccessDenied`: neither suxi@microsoft.com nor the job identity has Cost Management Reader there. Granting it would expose every CoreAI non-production subscription's costs to the job. Management-group cost also excludes purchases such as reservations and Marketplace, so totals could differ from the subscription view. |
| Query API at billing scope (enrollment, department, account) | Yes | Needs EA enrollment roles; not realistic for these internal subscriptions. |
| ARM `$batch` endpoint | Bundles HTTP calls | Each bundled request still counts against the same Cost Management quotas, so no throttling benefit. |
| Cost Management exports | Per scope | Avoids the Query API and its throttling entirely. Exports are per subscription (management-group exports are EA only) and need Cost Management Contributor to create. |
| Combine the two queries into one daily per-resource query | Per subscription | Rejected: about 30 times more rows (Kensho: ~6,500 resources × 30 days), so far more pages and requests. |

Conclusion: batching across subscriptions is supported by the API but blocked by access. It is listed below as an optional phase that needs a role grant from the management-group owners.

## Recommended plan

### Phase 1: Fix request handling (small change, recommended first)

1. **Identify the client.** Send `ClientType: RAISubAuditor` on every Cost Management request.
2. **Honor the server's wait.** On 429, wait for the largest Cost Management `*-retry-after` header (QPU, client type, entity, tenant) plus 1–3 s jitter, instead of a 30 s minimum that doubles to 300 s. Keep the shared pacing so subscriptions do not retry in parallel.
3. **Separate short and long throttling.**
   - Short waits (up to 60 s): retry without counting against a small attempt limit.
   - Long waits (hourly bucket exhausted, retry-after over 5 minutes): keep the current behavior: send the report with costs marked HTTP 429 rather than hold the run.
4. **Pace our own requests.** Keep at least 10 s between cost requests (the 10-second bucket) and read `qpu-remaining`: if `QueriesPer10Sec` is 0, wait for the bucket before sending.
5. **Lengthen the per-query budget** from 300 s to 15 minutes for short waits only.
6. **Log the limiting quota.** For every 429, log which header was exhausted and the retry-after, so later runs show whether throttling is ours or shared.
7. **Tests.** Simulated 429 responses with each header type: short waits are honored and succeed; long waits still produce the HTTP 429 cost marker; the `ClientType` header is always sent; nothing waits longer than the budget.

Expected effect: today's run would have waited seconds, not minutes, and all four subscriptions would most likely have had cost data. This phase changes only `ArmClient` cost handling and its tests; no schedule or deployment change.

### Phase 1b: Prioritize the subscription's overall and daily cost

The overall 30-day subscription cost (the *Subscription cost* tile) and the daily cost trend come from one small query per subscription: daily granularity, no grouping, about 30 rows on a single page. Today it runs last, just before each email, after up to two hours of scanning, so it hits whatever throttling exists at that moment. The per-resource query is larger (several pages for big subscriptions).

Change the order and priority:

1. **First, before anything else**, fetch the daily totals for every subscription, one after another with the Phase 1 pacing. This gives the overall 30-day cost and the daily trend for all subscriptions within the first minutes of the run.
2. **Give it the longest budget**: up to 15 minutes of short retries per subscription, and keep it in the cost cache (`-daily`), so a rerun within `COST_CACHE_HOURS` does not query again.
3. **Then** fetch the per-resource 30-day costs (unchanged), followed by the scans.
4. **Report degrades gracefully**: if the per-resource costs are throttled but the daily totals succeeded, the email still shows the subscription's overall cost, the daily chart, and the usage-based idle classification; only the per-resource cost column shows HTTP 429. The summary states which cost data is missing.
5. Optionally derive the overall 30-day total from the per-resource rows when the daily query fails, labelled as "resource-attributed cost" because it excludes charges without a resource ID.
6. **Tests**: order of queries (daily totals first for all subscriptions), per-resource throttled while daily succeeds, daily throttled while per-resource succeeds, both throttled, and cache reuse.

### Phase 1c (optional, needs a role grant): one batched query for all subscriptions

If the owners of **NonProduction-CoreAI Team** grant the job identity (`51ebd3d6-b37b-4a7a-9343-500a0406aede`) Cost Management Reader at that management group, replace the four daily-total queries with one management-group query, filtered to the configured subscriptions and grouped by `SubscriptionId` and day. Keep the per-subscription query as a fallback when the batched query fails or a subscription moves out of the management group. Before switching, compare its totals with the subscription-scope totals, because management-group cost excludes purchases.

### Phase 2 (optional): Staggered schedule per subscription

Do this only if Phase 1 logs still show cost data lost to throttling, or if you want shorter, independent runs per subscription.

Two designs were considered.

#### Option A: One job per subscription (preferred if staggering is wanted)

- `monitor-config.json` gains a per-subscription `schedule` (cron, UTC), for example:

  | Subscription | Schedule (UTC, Monday) | Typical duration |
  |---|---|---|
  | Cognitive Services Anomaly Finder API | 15:00 | ~10 min |
  | RAI AI Integrity Dev | 16:30 | ~15 min |
  | Kensho | 18:00 | ~30 min |
  | OpenAI RAI Dev (longest, last) | 19:30 | ~1 to 1¾ h |

  Subscriptions without a `schedule` get the default `0 15 * * 1` plus a 90-minute offset per position in the list.
- `deploy.ps1` creates or updates one Container Apps job per subscription, named `rai-devsub-monitor-<first 8 characters of the subscription ID>` (within the 32-character name limit), each with only its own subscription in `SCAN_CONFIG_JSON` and its own cron. Same image, identity, secrets and timeout.
- The existing `rai-devsub-monitor-job` becomes a manual-trigger job that scans all subscriptions, for on-demand runs like today's.
- `alerts.bicep` gets one failed-execution alert per job, still sent to `monitor_owners`.
- Pros: no scanner code change; each subscription has its own retries, timeout and failure alert; one slow subscription cannot delay the others.
- Cons: more jobs to deploy and watch; adding a subscription requires a redeploy (already true today because the config is baked into the job at deploy time); four weekly emails arrive over about six hours instead of within two.

#### Option B: One job, time slots chosen by the job

- The job runs every 30 minutes during the Monday window (`*/30 15-21 * * 1`). At start it scans only the subscriptions whose slot matches the scheduled time, and exits immediately otherwise.
- The slot must be recorded on the first attempt (in the existing delivery ledger), because an Azure Container Apps retry restarts later and would otherwise choose a different slot.
- Pros: one job and one alert; adding a subscription is a config edit plus redeploy.
- Cons: scanner code change for slot selection and retry safety; about 12 empty executions every Monday; overlapping executions when a scan outlasts 90 minutes.

#### Option C (rejected): Sleep 1.5 hours between subscriptions in one run

Four subscriptions plus scan time exceed the six-hour job timeout, one failure retries the whole run, and the container idles for hours.

## Not recommended now

- **Cost Management exports.** A daily export to storage avoids the Query API entirely and is the most robust option. It needs one export per subscription, created by someone with Cost Management Contributor, and storage that accepts the export. Worth revisiting if throttling continues after Phase 1.
- **Moving the schedule off-peak.** Monday 15:00 UTC is the start of the US workday. Phase 1 logs will show whether a different time helps.

## Rollout

Status (2026-12-07): Phases 1 and 1b are implemented on branch `suxi/cost-throttling`, with tests (451 passed, 5 skipped). Not yet deployed.

Live check of the new code with the job's query order (four subscriptions, read-only):

- **Daily totals (Phase 1b): all four succeeded within about two minutes** despite nine 429s, each resolved in about 12 seconds (server retry-after 0–16 s). Kensho USD 32,733; Anomaly Finder USD 12,267; AI Integrity Dev USD 4,908; OpenAI RAI Dev USD 221,357.
- **Per-resource costs:** Kensho and Anomaly Finder succeeded. Then the tenant's **hourly** QPU quota reached 0 (it fell from 348 to 0 in about five minutes while our throttled requests consumed nothing, so other callers drained it) and the server asked for a 47-minute wait. The client gave up immediately, as designed, and the cooldown made the next subscription give up too instead of waiting.
- **Logging:** each 429 named the exhausted quota: `QueriesPer10Sec`, `QueriesPerMin`, `entity` (per-subscription request quota, after repeated retries) and finally `QueriesPerHour`.

So Phase 1b already makes the overall and daily cost reliable. Per-resource costs remain exposed to other callers exhausting the shared hourly quota; if that keeps happening, staggering (Phase 2) or exports are the next step.

1. Implement Phases 1 and 1b on a new branch, with tests. Done.
2. Deploy and trigger one run with reports sent only to suxi@microsoft.com; compare 429 counts and cost availability with run `29944260`.
3. Redeploy with the branch recipients.
4. After two weekly runs, decide whether Phase 1c (needs the role grant) or Phase 2 is needed.

Rollback: redeploy the previous image tag (`b6c61b5-20261207t015839z`).

## Questions for review

1. Approve Phases 1 and 1b as described?
2. Should I ask the management-group owners for Cost Management Reader for Phase 1c, given it exposes other teams' costs to the job?
3. If Phase 2 is wanted now: Option A (one job per subscription) or Option B (one job with slots)?
4. Is 90 minutes the spacing you want, and is the proposed order (smallest first, OpenAI RAI Dev last) acceptable?
5. Should on-demand runs keep scanning all subscriptions at once?

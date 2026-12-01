# Monitor your generative AI application

- Module ID: G05
- Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/
- Curriculum verified: 2026-10-28
- Exam objectives: D4 observability, performance, token usage, and cost.

## Overview and learning goals

Planned source goals: explain production monitoring, interpret latency/throughput/token/error metrics, use Azure Monitor with Foundry, and apply insights to performance, cost, and user experience.

## Notes by Microsoft Learn unit

### G05-U01 — Introduction
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/1-introduction

Source fetched: 2026-12-01; page updated 2026-11-04.

A demo shows that an assistant can work. Production monitoring shows how it behaves under real demand: whether users wait longer, costs rise, or compute capacity no longer matches usage. Microsoft Learn's Trail Guide support assistant also illustrates why teams need to watch response quality and safety after launch, not just uptime.

**Tutor example:** If Trail Guide slows down during weekend sales and spending rises, check latency during the sale to assess customer impact and total cost to confirm the spending increase. Then compare request volume and tokens per request: more requests and more tokens per request can both raise spending, but suggest different fixes.

### G05-U02 — Why do you need to monitor?
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/2-why-monitor

Source fetched: 2026-12-01; page updated 2026-11-04.

#### Size for the workload, not just the request rate

Microsoft Learn uses VM sizing to illustrate the trade-off between response time, concurrency, and cost. The same incoming request rate can hide a shift toward longer inputs or outputs. A bigger VM may help under concurrent load but costs more and does not inherently reduce tokens per request. Compare input and output tokens per request alongside latency, completed throughput, and errors or timeouts before deciding what to change.

#### Test a change against your targets

Simulate representative traffic, measure latency, throughput, and cost, then change the configuration and measure again. **Tutor example (illustrative, not executed):** Replay the same prompt mix and concurrency on two VM sizes. If both meet peak-load response-time and timeout targets and the larger VM costs substantially more, keep the smaller one. Repeated breaches during production peaks warrant investigation; check for workload changes before attributing the breach to capacity.

### G05-U03 — Understand key metrics to monitor
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/3-what-to-monitor

Source fetched: 2026-12-01; page updated 2026-11-04.

#### Measure the start and the finish separately

Microsoft Learn distinguishes the delay before processing begins from total response time, which runs from sending the request to receiving the full answer. For streaming, time to first token measures when the user first sees output, not when the server starts work. Check which interval a dashboard calls “latency.”

**Tutor example:** If the first token still arrives in 0.5 seconds but the full answer takes 8 seconds instead of 3, compare output tokens per response and the rate at which they arrive after the first token. More tokens at the same rate point to longer answers; similar lengths at a lower rate point to slower delivery, not necessarily a slower model.

#### Count arrivals, completions, and failures separately

Throughput measures requests processed per unit time. Specify whether the count covers all completed requests or only successes. If 100 requests arrive per minute and 60 finish successfully per minute, successful throughput is 60/minute. The gap does not mean 40 were dropped: requests may be queued, running, or failing. Track failure categories separately: timeouts, input parsing errors, and infrastructure limits point to different investigations.

#### Separate traffic volume from tokens per request

Track input and output tokens per request alongside traffic and errors. A rise in total tokens can reflect more requests, longer inputs, or longer outputs. Per-request usage helps explain cost when pricing is token-based. At steady traffic, if input tokens double and timeouts rise after a prompt change, compare the prompts under the same load and check whether timeouts cluster among longer inputs. The timing suggests a hypothesis, not proof of cause.

### G05-U04 — Explore how to monitor with Azure
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/4-how-to-monitor

Source fetched: 2026-12-01; page updated 2026-11-04.

#### Use evaluation to flag a problem and tracing to investigate it

Microsoft Learn describes sending OpenTelemetry traces to Azure Monitor Application Insights to inspect request flow, latency, API calls, and token usage. Online evaluation adds a different signal: whether responses meet criteria such as groundedness. A fast request with no error can still return an unsupported answer. Application Insights brings telemetry and evaluation results into view for ongoing monitoring.

**Tutor example:** If an answer says returns are allowed for 60 days but the retrieved policy says 30, a groundedness evaluator can flag the mismatch. Use the trace to check what the retrieval step found and, if instrumentation captures it, what context was passed to the model. If the correct policy reached the model, investigate how the model used it. If the policy was missing or outdated, investigate retrieval or indexing first.

#### Choose the alert by how the condition is expressed

- **Metric alert:** Use an existing metric for a near-real-time threshold condition, such as sustained high request latency.
- **Log alert:** Use a log query when the condition needs to combine records, such as joining groundedness failures with deployment metadata to isolate a deployment.
- **Action group:** Configure what happens when the rule fires, such as emailing on-call or invoking a webhook. The rule decides when to fire; the action group defines the response.

### G05-U05 — Integrate monitoring into your app
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/5-prepare-scripts

Source fetched: 2026-12-01; page updated 2026-11-04.

#### Create spans for the work you need to see

Microsoft Learn describes instrumenting a Foundry inference call with OpenTelemetry and exporting the resulting telemetry to Application Insights. A span records one operation, including its timing and status; a trace connects related spans. Automatic inference instrumentation can cover supported model calls. Instrument app-specific work separately when it isn't already covered. A child span created in the active parent context joins the same trace; no manual trace assembly is needed.

**Tutor example:** If a user waits five seconds but model inference takes 800 ms, time the whole server request and add child spans around policy retrieval and response preparation. If the server finishes in under a second, check for time spent outside that server trace, such as on the client or network. Record the operation name and status without capturing policy text just to measure timing.

#### Separate missing instrumentation from missing export

- If the request and model spans arrive but the custom lookup span is absent even locally, check that the lookup runs and that its code creates a span.
- If all spans are visible locally but none arrive in Application Insights, check the export path first. Per [Azure Monitor setup guidance](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=python), verify that the running app's `APPLICATIONINSIGHTS_CONNECTION_STRING` identifies the Application Insights resource you're viewing. Local visibility does not prove Azure export works.

### G05-U06 — Interpret monitoring results
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/6-informed-decisions

Source fetched: 2026-12-01; page updated 2026-11-04.

#### Turn observations into a testable change

Microsoft Learn describes monitoring as a feedback loop: observe behavior, compare it with objectives, adjust, and measure again. Azure Monitor Workbooks combine and correlate telemetry. The prebuilt generative AI workbook exposes execution times, token consumption, and errors; these signals suggest investigations, not automatic diagnoses.

**Tutor worked example (illustrative, not executed):** After a prompt update, traffic stays at 100 requests/minute and output length stays at 200 tokens/request, while input length rises from 800 to 2,400 tokens/request. Full response time rises from 2 to 5 seconds and timeouts from 1% to 6%. Inspect the prompt and retrieved context before assuming more compute is needed: duplicated instructions, unnecessary preambles, or excess context are plausible causes. The timing supports a hypothesis, not proof.

Compare the old and revised prompts under the same representative request mix and load. Measure response time, timeouts, tokens, and answer quality. A shorter prompt is not an improvement if it removes grounding instructions or necessary evidence and produces more unsupported answers. Inspect retrieval spans and the context passed to the model to locate the change; use groundedness evaluation to check whether the revised answers remain supported.

#### Distinguish compute limits from service quotas

- **Timeouts:** May indicate insufficient compute, but investigate workload and dependency timing before scaling.
- **Rate-limit errors:** Identify the service enforcing the limit and compare request/token rates with its quota. Some requests can be rejected or throttled while others succeed; rate limiting does not imply all processing has stopped.
- **Flow-step failures:** Inspect the affected operation for logic or data-quality problems.

**Tutor application:** If traffic doubles with stable tokens per request and rate-limit errors increase, inspect logs for the affected dependency and error code. A larger app-server VM does not increase a downstream model service's quota. Depending on the findings, consider controlling concurrency, smoothing bursts, bounded retries that respect service retry guidance, or requesting additional quota. No retry implementation or Azure configuration was executed.

### G05-U07 — Exercise - Enable monitoring for a generative AI application
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/7-exercise

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this unit in lesson selection, teaching, checks, and review scheduling; it is excluded from tutor completion and TLDR readiness. No website confirmation is required.

### G05-U08 — Knowledge check
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/8-knowledge-check

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this closing unit; it is excluded from tutor completion, review scheduling, and TLDR readiness. No website confirmation is required.

### G05-U09 — Summary
Source: https://learn.microsoft.com/en-us/training/modules/monitor-generative-ai-app/9-summary

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this closing unit; it is excluded from tutor completion, review scheduling, and TLDR readiness. No website confirmation is required.

<a id="key-concepts-and-decision-points"></a>
<a id="python-examples"></a>
<a id="javascript-examples"></a>
<a id="azure-cli-commands"></a>
<a id="related-configuration-yaml-bicep-or-github-actions"></a>
<a id="worked-examples-and-practice"></a>
<a id="common-pitfalls-and-clarifications"></a>

## Remaining study and examples

- G05-U06: independently specify a before/after test with explicit performance and groundedness acceptance criteria. The worked comparison and quality guardrail above were tutor-supplied.
- Live Azure telemetry export, configuration, and alert testing were not performed.
- Python, JavaScript, Azure CLI, and YAML/Bicep/GitHub Actions examples remain pending; relevance is not yet assessed. Record prerequisites, versions, expected outcomes, and execution status where applicable.

[Optional quiz history](quizzes.md)

## Microsoft Learn search terms
- Microsoft Foundry monitoring latency throughput token usage
- Azure Monitor generative AI application performance
- generative AI cost monitoring error rates

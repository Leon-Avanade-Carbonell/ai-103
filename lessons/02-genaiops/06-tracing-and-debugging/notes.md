# Analyze and debug your generative AI app with tracing

- Module ID: G06
- Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/
- Curriculum verified: 2026-10-28
- Exam objectives: D4 detailed logging, tracing, and production debugging.

## Overview and learning goals

Planned source goals: configure Foundry/Application Insights tracing, implement custom spans for AI and business operations, and analyze traces for bottlenecks/failures.

## Notes by Microsoft Learn unit

### G06-U01 — Introduction
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/1-introduction

Source fetched: 2026-12-01; page updated 2025-08-11. The concepts below follow Microsoft Learn; the diagnostic example is tutor-created and conceptual, with no code or Azure execution.

#### Monitoring detects; tracing investigates

Monitoring alerts you when something goes wrong. Tracing follows an application's execution to help identify what happened and where. A working generative AI prototype still needs this visibility before production: prompt changes, chained operations, and nested model calls can produce inconsistent outputs or failures.

A trace can capture user input and processing, workflow components, each step's duration and output, and errors. It records application execution and available inputs/outputs—not the model's private internal reasoning.

#### Locate the problem before changing the model

**Tutor example:** A hiking assistant gives outdated safety advice despite a documentation update. Inspect the workflow:

`Document retrieval → prompt construction → model call → response processing`

- **Retrieval:** Did the app retrieve the revised documentation or an older document?
- **Prompt construction:** Did the revised safety passage actually appear in the context sent to the model, or was it omitted, replaced, or truncated?

Instructions such as “use the supplied documentation” affect behavior, but do not prove that the correct documentation was supplied. Inspect the document context as well as the instructions. Retrieving the correct document does not guarantee that the model received it.

**Worked diagnostic decision:** If retrieval returns the updated document but the constructed prompt contains only the old passage, investigate prompt construction and its context assembly before blaming model generation. The final response alone cannot distinguish these causes.

### G06-U02 — Why do you need to use tracing?
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/2-why-tracing

Source fetched: 2026-12-01; page updated 2025-08-11. Concepts follow Microsoft Learn; the worked examples below are tutor-created, conceptual, and not executed.

#### Successful requests can still produce bad answers

An endpoint can return successful responses while an assistant gives unsuitable advice, such as recommending winter gear for a summer hike. Availability alone does not establish answer quality.

- **Monitoring** detects conditions through signals such as failures, latency, and output quality when configured.
- **Tracing** follows connected operations and their recorded inputs, outputs, timings, and errors to locate where a request went wrong.

Both support **observability**: understanding a system from the telemetry it produces. Traces reveal recorded application execution, not a model's private internal reasoning. They provide diagnostic evidence, not automatic proof of a root cause.

#### Find the bottleneck before optimizing

**Worked example:** An eight-second response has this trace:

| Operation | Duration |
| --- | ---: |
| Retrieve documents | 6.5 seconds |
| Construct prompt | 0.2 seconds |
| Call model | 1.1 seconds |
| Format response | 0.2 seconds |

Investigate retrieval first: it accounts for about 81% of total latency. Even eliminating model-call time would leave 6.9 seconds. Whether 1.1 seconds is acceptable requires a performance target; being faster than retrieval does not establish that the model meets its target.

#### Follow incorrect content through the workflow

**Worked example:** Retrieval returns the correct summer-hiking documents, but the final answer recommends winter gear. Inspect the constructed prompt actually sent to the model, including user input, instructions, and retrieved context—not only the prompt template. Then compare model output with the final formatted response.

- Winter content already in the prompt points to upstream input, instruction, or context assembly issues.
- A correct summer-specific prompt followed by a winter recommendation points toward generation behavior. Hallucination is a hypothesis to investigate, not a conclusion from the final answer alone.
- Appropriate model output changed by response formatting points to post-processing.

#### Use tracing throughout the lifecycle

- **Development:** inspect component interactions and find problems before release.
- **Deployment and scaling:** catch integration issues and locate performance bottlenecks.
- **Post-deployment:** investigate failures as inputs, dependencies, and application behavior evolve.

### G06-U03 — Identify what to trace in generative AI applications
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/3-what-to-trace

Source fetched: 2026-12-01; page updated 2025-08-11. Definitions follow Microsoft Learn; the examples below are tutor-created, conceptual, and not executed.

#### Trace the journey, its steps, and useful details

- **Trace:** the connected journey of a request or operation through the application.
- **Span:** one unit of work within that journey, with start and end times. Spans can contain child spans.
- **Attribute:** metadata attached to a span, describing the operation or resources involved.

For example, “Call language model” is work and belongs in a span; the model name describes that work and belongs in an attribute. Token usage can also be recorded when the instrumentation captures it—it is not automatically present in every trace.

```text
Trace: handle one hiking recommendation request
└─ Session span
   ├─ Retrieve trail information
   ├─ Generate recommendation
   │  └─ Call language model
   └─ Format response
```

**Distributed tracing** connects spans across services under the same trace so one request can be followed across service boundaries.

#### Capture evidence at the handoffs

**Worked diagnostic example:** An assistant recommends a closed trail. Give retrieval its own span and capture useful details such as the trail ID, retrieved open/closed status, and source version or last-updated timestamp. These are illustrative tracing details, not mandatory attribute names; capture only necessary data with appropriate privacy controls.

If retrieval returns “closed,” follow the evidence through the constructed prompt, model output, and final response. A prompt that omits the status points to prompt construction and field selection. Check both the instructions and the actual payload: “never recommend closed trails” cannot substitute for supplying the trail's status.

#### Separate model time from surrounding application work

```text
Generate recommendation: 5 seconds
└─ Model call: 1 second
```

The parent includes the child; adding their durations would double-count overlapping time. With one nested call and no parallel work, about four seconds occurs outside the model call. Investigate input preparation, dependency waits, or output processing before switching to a faster model. Additional spans can locate that surrounding time.

### G06-U04 — Implement tracing in generative AI applications
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/4-how-to-trace

Source fetched: 2026-12-01; page updated 2025-08-11. Concepts follow Microsoft Learn; the hierarchy below is a tutor illustration, not executed. Current SDK implementation remains to be verified.

#### Capture operations and export their evidence

Instrumentation creates spans; export configuration sends telemetry to a destination. The source uses OpenTelemetry with Azure Monitor and requires a Microsoft Foundry project associated with Application Insights.

- Automatic OpenAI SDK instrumentation captures supported model calls.
- Custom spans capture business operations such as retrieval, prompt preparation, and response formatting.
- Configuring Application Insights does not automatically give every business operation its own span.

Trace meaningful operations rather than every tiny function. A one-second model span cannot explain the other five seconds of a six-second request without visibility into surrounding work.

**Tutor application:** When only the model call is traced, add custom spans around document retrieval, prompt building, and answer formatting under the active request span. Their durations help locate unexplained request time; exporting existing telemetry alone does not expose these steps.

#### Active context connects spans; attributes label them

Create a parent span for the request and make it current. Create the step spans inside that active context, using OpenTelemetry's `start_as_current_span(...)` pattern. The tracing context establishes shared trace identity and parent–child relationships. Across service boundaries, propagate the trace context.

A custom `session.id`, request label, step name, or timestamp helps describe or find operations, but does not by itself join unrelated spans into one trace. A business session ID is not the OpenTelemetry trace ID.

For a separate retrieval service, send the active trace context with the outgoing request. The receiving service extracts it before creating its span under that context. Adding a parent span only in the caller is insufficient if the receiving service gets only a session label. Start/end times help investigate execution, but do not establish parentage.

```text
Hiking request                   6 seconds
├─ Retrieve trail information    4 seconds
├─ Prepare prompt                0.5 seconds
├─ Model-call wrapper            1 second
│  └─ Automatic SDK span         roughly the same model-call interval
└─ Format recommendation         0.5 seconds
```

The wrapper and SDK spans describe overlapping work at different levels, not two separate model calls. Parent duration includes child duration; do not sum them as independent work.

#### Reusable wrappers and meaningful metadata

A model-call wrapper can consistently create a custom span and record selected metadata; automatic instrumentation can capture the underlying API call as a child. Span duration already records elapsed work, so an extra timing attribute is optional.

Record actual token usage from API usage data when available. The source's `len(output.split())` counts whitespace-separated words, not model tokens. Record prompts and outputs only when necessary and permitted by privacy controls, rather than indiscriminately logging sensitive content.

#### Execution success is not answer quality

**Worked diagnostic example:** A request finishes without errors but recommends a closed trail. Inspect retrieval for the correct trail status, then inspect the actual constructed prompt for that status and appropriate instructions. If both are correct, compare model output with the final formatted response. A successful-session flag alone cannot establish correctness.

### G06-U05 — Debug complex workflows with advanced tracing patterns
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/5-advanced-tracing

Source fetched: 2026-12-01; page updated 2025-08-11. Patterns follow Microsoft Learn; diagnostic scenarios below are tutor-created and conceptual, not executed.

#### Trace structured output through its processing boundaries

A successful model call can still produce an unusable application result. Follow the stages separately:

`Model call → response cleanup → JSON parsing → schema validation → business processing`

The source traces generation, cleanup, and parsing; schema validation is an additional tutor clarification. Valid JSON does not establish the expected data types: `{"recommendedGear": "boots"}` parses, but supplies a string rather than the expected list.

Record parsing success and failure details, such as the source's custom `parsing.success` and `error.type` attributes. These are illustrative names, not mandatory standard attributes. If an error handler returns `{}` after a parsing failure, an apparently successful request may have silently lost useful output. Inspect the returned text and what cleanup passed to the parser before changing downstream logic. Any captured response excerpts require privacy controls; truncation alone does not remove sensitive data.

**Worked diagnostic example:** A successful model call is followed by `json_decode_error`; the handler returns `{}`, and product matching receives no gear. Investigate the parsing boundary first. Malformed output or incorrect cleanup could explain the failure; product matching cannot recover recommendations that never reached it.

#### Trace business logic, not only model calls

Give product matching its own operation span and record requested-item count, matched-item count, and matching rate. The source's `match.success_rate` is an application-processing measure, not proof of model quality or product suitability.

**Worked diagnostic example:** Three valid gear recommendations reach matching, but zero products return despite suitable catalog entries. Inspect matching inputs, outputs, and rules. Add visibility at catalog lookup to distinguish access failure or an empty candidate set from rules that reject suitable candidates. Useful details include lookup outcome, candidate count, and safe acceptance/rejection reasons.

The source's illustrative matcher accepts a product when any word in a gear description appears in the product name. This rule is brittle: synonyms may be missed and generic words may produce false matches. Diagnose the processing evidence before blaming generation.

### G06-U06 — Make informed decisions with trace data analysis
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/6-analyze-trace-data

Source fetched: 2026-12-01; page updated 2025-11-18. The analysis framework follows Microsoft Learn; examples and diagnostic qualifications below are tutor-created, conceptual, and not executed.

#### Match the signal to the investigation

| Dimension | Trace signals | Question |
| --- | --- | --- |
| Quality | Parsing failures, validation failures, business-processing results | Is the output usable and suitable? |
| Performance | Span durations and recorded token usage | Where are time and resources being spent? |
| Reliability | Errors and recurring failure patterns | Can the application consistently deliver service? |

The dimensions can overlap: a parsing failure can make an answer unusable and fail the request. Signals guide investigation rather than prove the cause. Although the source associates parsing failures with unusable model output, faulty cleanup can also break parsing; inspect the raw output and processing boundary before changing the prompt or model.

**Worked example:** Retrieval takes five seconds, the model call takes 0.8 seconds, and parsing and validation succeed without recorded errors. Investigate retrieval first because it dominates the measured latency. The model being faster than retrieval does not establish that it meets the latency target or produces good answers.

#### Retry transient failures, not unchanged invalid requests

Use bounded retries with exponential backoff for transient dependency failures. Progressively increasing waits avoid immediately repeating requests against an impaired service.

**Worked example:** An intermittent catalog timeout that usually succeeds shortly afterward is a retry candidate. A consistently missing required trail ID needs investigation and input validation before downstream processing; retrying the unchanged request cannot supply the missing field. Malformed generated output needs inspection of generation, cleanup, and validation; a targeted reprompt may help.

#### Optimize within quality and freshness constraints

The source recommends reducing redundant prompt text, caching frequently requested data, and parallelizing independent operations. Preserve essential instructions and context, give cached information a freshness strategy, and do not parallelize a model call with retrieval when that call depends on retrieval results.

**Worked example:** Removing trail status makes prompts cheaper and responses faster but leads to recommendations for closed trails. Keep the status and seek savings in redundant wording or retrieval improvements instead. Required quality constrains latency optimization; compare both trace signals and output quality on comparable requests after a change.

### G06-U07 — Exercise - Enable tracing for a generative AI application
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/7-exercise

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this unit in lesson selection, teaching, checks, and review scheduling; it is excluded from tutor completion and TLDR readiness. No website confirmation is required.

### G06-U08 — Knowledge check
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/8-knowledge-check

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this closing unit; it is excluded from tutor completion, review scheduling, and TLDR readiness. No website confirmation is required.

### G06-U09 — Summary
Source: https://learn.microsoft.com/en-us/training/modules/tracing-generative-ai-app/9-summary

Website-only. Use the Microsoft Learn source link above independently. The tutor skips this closing unit; it is excluded from tutor completion, review scheduling, and TLDR readiness. No website confirmation is required.

<a id="key-concepts-and-decision-points"></a>
<a id="python-examples"></a>
<a id="javascript-examples"></a>
<a id="azure-cli-commands"></a>
<a id="related-configuration-yaml-bicep-or-github-actions"></a>
<a id="worked-examples-and-practice"></a>
<a id="common-pitfalls-and-clarifications"></a>

## Remaining study and examples

- G06-U05: runnable structured-output/error-handling and business-logic instrumentation remain pending. Independent application of catalog-lookup versus matching-rule evidence remains to be checked; the worked distinction above is tutor-supplied.
- G06-U04: independently apply active parent context rather than relying on session attributes or timestamps. Current SDK setup, runnable instrumentation, and cross-service propagation implementation remain unverified; no code or Azure execution was performed.
- Python, JavaScript, Azure CLI, and YAML/Bicep/GitHub Actions examples remain pending; relevance is not yet assessed. Record prerequisites, versions, expected outcomes, and execution status where applicable.

[Optional quiz history](quizzes.md)

## Microsoft Learn search terms
- Microsoft Foundry OpenTelemetry Application Insights tracing
- generative AI custom spans distributed tracing
- AI agent workflow trace analysis debugging

# Review the model’s extraction and finding against the evidence

Use this workflow when evidence spans pages, files, exports or reporting periods. Review one exact assessment objective at a time. The reviewer needs the original, the actual input and returned answer at each pass, and the version of the control and assessment method. Keep customer evidence and model responses inside the approved engagement environment.

## Before running either pass

1. Write the objective as an observable claim with the entity, system, population, required action and period. Define what would support or contradict it, what this source could reasonably prove, and who owns any formal assessment decision. A report about financial reporting controls and a report about all enterprise security controls answer different questions.
2. Manifest every admitted file and version, including unreadable pages, attachments, blank pages, hidden sheets and extraction failures where applicable. Assign stable document, physical page, printed page, table/row and chunk identifiers. Preserve page boundaries, table headers, units, footnotes and overlap. Check the parsed text against the original layout when these carry meaning.
3. Record the source set, chunk coverage, routing decisions, input/prompt and model versions, actual responses, retries, truncation and errors. In the secure workpaper distinguish the raw response from a corrected observation. If the system only exposes a polished report, label the intermediate passes unavailable for inspection.
4. Independently read the relevant source and write down the strongest supporting and adverse facts, their locators and what remains unproved. On a benchmark, seal that reference separately from the model’s inputs before judging its responses. In an engagement, reviewer sampling measures review coverage only. Preserve every admitted record and account for every chunk, including those marked irrelevant.

## Pass 1 · Inspect what the model took from each chunk

**Prompt to the extracting agent:** “For the stated objective, identify specific observations in this chunk. For each, give the source and locator, speaker or custodian, event or as-of date, scope, whether it is a prescribed action, assertion, observed result or exception, and what it supports or contradicts. Preserve material qualifiers. When there is no relevant passage, record that outcome for this chunk. Identify any content you could not read.”

Open the original page beside the **actual first response**. Ask whether a more informative passage was available for this objective. Check for a stronger implementation record, superseding entry, contrary row, missing population, negation, footnote or change of speaker. Follow adjacent pages when a row or qualification crosses a boundary. A correct quotation can still be poor evidence for the question. A faithful paraphrase must retain its scope and be identified as a paraphrase.

Record each missed fact and the earliest point at which it disappeared. If a row never reached the model, fix the parser, header or chunk boundary. If it was never routed to this objective, examine routing and omitted chunks. If it was visible and overlooked, refine the extraction instruction or rerun the affected pair. If it was returned and discarded, inspect validation, deduplication and packing. Preserve the first attempt and independently compare the replacement with the source. A no-evidence response, a parse error and a source that affirmatively records a failure are three different observations.

## Pass 2 · Inspect the model’s finding for the objective

**Prompt to the assessing agent:** “Using the identified observations, state the narrow finding for this objective. Cite the original locations. Explain the strongest contrary evidence, the time and population covered, and what remains unknown. Distinguish the author’s assertion, auditor’s conclusion, policy design, operating evidence, planned correction and verified retest. Use the governing assessment method where applicable.”

Inspect exactly which first-pass observations the second call received, including inherited controls and excerpts shared across objectives. Compare its **actual returned finding** with that input, the independent source reading and the original pages. Resolve each citation to the correct file, page, period and proposition. Multiple copies of one assertion count once. Join excerpts from different files only where the entity, control and dates support the join.

If the strongest fact never reached pass 2, reopen pass 1 or packing. If it reached pass 2 but the conclusion overstated it, correct the synthesis instruction or adjudication and rerun only the dependent finding. A processing failure goes in the coverage record. Where an authorized assessment method assigns a specific result for missing evidence, cite the method, document the search scope, and distinguish the formal result from observed control behavior.

## Workpaper and release decision

| Record | What the reviewer writes down |
| --- | --- |
| Criterion and capture | Exact objective, source/version, file/chunk/page coverage, population, applicable dates and read errors |
| Source benchmark | Best supported answer, decisive locators, strongest disconfirming passage, unresolved questions, reviewer |
| First response | Returned passages and rationale, missing or distorted facts, corrected extraction and earliest failed step |
| Second response | Inputs actually received, original finding and citations, what the evidence supports, omitted exceptions, corrections |
| Retest | Change made, affected chunk/objective, before/after outputs, regressions on comparable unchanged evidence, disposition and owner |

An output is ready for the engagement reviewer when each material assertion has a valid source, each decisive exception or limitation survives synthesis, the right scope and time are preserved, and open issues have owners. Record any residual disagreement. When benchmarking several runs, report separately the decisive source facts captured out of those identified, material claims supported out of those made, and adverse facts retained out of those present. Explain every miss that could change a finding. A combined score can hide the error the review was designed to catch.

Follow the [worked public audit](two-pass-worked-audit.md) to compare actual intermediate responses with the underlying pages. Use the [work item](../templates/work-item.md) to retain the trace in a private engagement.

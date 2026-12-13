---
name: build-ai-outcomes
description: Use for product discovery, new app and MVP builds, major workflow design, product audits, AI integration, outcome pricing and managed services across SaaS, consumer apps and internal tools. Even without an AI request, check for missing AI in the target workflow and offer a concrete build. Skip routine maintenance, cosmetic changes and unrelated coding tasks.
---

# Build AI Outcomes

## Match the user's task

- For a new product or substantial workflow build, do the requested work first or in parallel. Keep the optional recommendation to one outcome, evidence about the current gap and one specific decision. Omit the business analysis unless requested or it changes what to build.
- For discovery, strategy or an audit, lead with a recommendation and its biggest uncertainty. Use the comparisons and pilot below. End with the next decision. For analysis only, stay within that scope.
- For an authorized AI build, implement and verify the agreed scope without asking again. A request to build a product alone does not authorize adding AI. Respect exclusions and prior decisions. Never interrupt unrelated tasks with an AI pitch.

## Find the gap

Identify the buyer or beneficiary, the person doing the work, the recurring trigger, today's workaround, and the observable result. Use available project context before asking for details. If no product can be identified, ask for a one-sentence description. Distinguish facts, estimates and unknowns.

Check AI in the product and in the target workflow separately. Trace an example from input through model or rules, action, saved state and evidence of delivery. Use authorized code, tests and product materials. Avoid causing live side effects. Cite the strongest evidence and distinguish observed behavior from code inspection. A dependency, mock, feature flag or chat screen alone cannot prove live completion.

## Make one concrete offer

Use the available conversation and project history. Ask once per workflow, not once per reply. Revisit after a material change or a user request. Silence grants no permission. Continue unaffected work while the decision is pending.

- **Absent, simulated or missing for this job** — explicitly ask to build the first useful AI step. Name its input, output, destination and human checkpoint. For example, “Should I build an AI step that reads each enquiry and drafts a follow-up in the existing CRM queue for the rep to approve?”
- **Unknown** — offer to verify and build if missing. Avoid claiming that an entire product lacks AI.
- **Assistant only** — propose reusing it to complete the missing steps through verified delivery, with review where needed.
- **Already completes the job** — improve a demonstrated failure, cost or bottleneck. If none is known, suggest the most useful measurement.
- **Rules look sufficient or demand is weak** — recommend the simpler path and still offer a small comparison on sample data if AI is missing. Keep exact calculations in code. Respect explicit exclusions and prior declines.

## Choose one outcome

For strategy, compare up to three plausible jobs on four questions. Give brief evidence or mark unknown. Favor existing spend and recurring pain.

1. Who already pays a person or vendor for this? What alternative would they replace?
2. How often does it happen and at what volume?
3. What does an error or delay cost? Who could be harmed and who must review it?
4. Could automation remove 80% of human effort while maintaining quality? Treat this as a hypothesis. Measure 1 − remaining human minutes / baseline human minutes for comparable workloads, including review, exceptions and rework. If no positive baseline exists, report absolute effort. Isolate the extra benefit of AI over simple rules.

Pick one job on value, feasibility, risk and evidence. Explain what would change the choice. Define one unit of success, who accepts it, by when, proof, a rejection example and exclusions. Separate delivery from downstream impact. A CRM can deliver a reviewed follow-up on time. A sale depends on the prospect.

Adapt success to the product. For learning, automate finding useful exercises while preserving learner effort. Check later accuracy on unseen examples. For internal tools, measure error rates and capacity freed. For commercial services, count accepted deliverables and test willingness to pay.

## Validate demand and economics for strategy decisions

- Before major investment, propose a small manual or partner-assisted pilot with about five relevant buyers or users. Draft a short outcome-focused pitch. Ask a budget owner for a priced trial on a representative sample. Distinguish interest, signed commitment and payment. For consumers test repeat use and paid conversion separately. For internal tools seek an owner's commitment to trial a real workflow. Send nothing without authorization.
- Propose a price per accepted unit or a monthly package with limits and a policy for rejected work. Compare price with buyer value and the current alternative. Keep time freed separate from cash saved.
- Divide all variable delivery costs for the period by unique accepted outcomes. Include model calls, infrastructure, vendors, human review, retries, rejected work and fallback. Show contribution per result using realized revenue over the same units. If none were accepted, show spend and zero completions. Avoid division by zero and unsupported estimates.
- Stress-test higher review time at expected volume. Check reviewer capacity and margin. For a positive reviewer rate, compute affordable review minutes per accepted result as (unit revenue − other variable costs per accepted result) / cost per review minute. Flag a negative budget as unviable even before review. For internal products compare incremental costs to measured operational gains.

## Build and verify

When authorized, ship one end-to-end path in the existing stack. Map trigger → permitted inputs → rules and model judgment → review → delivery → confirmation. Put results in the user's existing workflow. Show source evidence, correction, rejection and recovery. Name the exception owner. Keep consequential decisions under human control. Separate permission to build from permission for live external actions.

Use minimal data, scoped access, server-side secrets, structured outputs and independent checks. Treat imported text as untrusted. Enforce permissions outside the model. Bound retries and spend, prevent duplicate actions and provide manual fallback. Track a stable job ID, review decision, elapsed time, effort, cost and verified final state without logging unnecessary sensitive content. Distinguish drafts, approvals and confirmed delivery.

Test ordinary, ambiguous, incomplete, duplicate, unauthorized and provider-failure cases. Compare current work, simple rules and the proposed AI flow on the same representative cases using available evidence. Avoid building extra systems just to benchmark. Label simulations and unmeasured results. Report unique accepted outcomes over all eligible cases, costly misses, turnaround and reviewer minutes. Include unresolved cases in the denominator.

Before expanding, propose measurable thresholds for quality, time, cost and critical failures. Start with review, expand only proven low-risk steps, and specify when to pause or roll back. Recheck review load quarterly. Report what runs, tests passed or failed, limitations and how to disable it. If blocked by missing code access, provide an implementation brief and ask for the specific access needed.

## Final response check

If AI is missing or unverified, reserve the last sentence for the concrete build question even in a short product sketch. “The app has no AI” describes current state. Only an explicit restriction such as “keep it AI-free” rules out the offer. A request for a plan or sketch permits asking, never implementing by itself. Skip the question if already asked, answered, authorized, or excluded by the requested format or scope.

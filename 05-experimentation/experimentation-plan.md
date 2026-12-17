# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** We believe simplifying delivery completion for Diego will increase successful deliveries recorded directly in RouteLogic without confirmation SMS or calls. We will test for a 20-percentage-point improvement versus control over 28 days, while maintaining Core Dispatch CSAT at or above 4.3. Our initiative target is to increase completion from 13% to 38% within 90 days.
- **From M3, your primary success metric & guardrail metric:** Primary: Percentage of deliveries completed directly in RouteLogic without off-platform communication. Target: 38%, up 25 percentage points from 13%. Guardrail: Core Dispatch CSAT must remain stable or improve from 4.3.
- **From M4, the feature you scoped in your PRD this is what you're testing:** One-Tap Delivery Completion—let Diego record a delivery at the doorstep with one clear action and accurate completion and sync feedback.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** One-Tap Delivery Completion: one action to mark the active stop delivered, immediate status feedback, and automatic confirmation after successful sync.
- **Persona pull your M2 persona:** Diego, the Delivery Driver, who wants to complete deliveries quickly and accurately with minimal administrative effort despite weather, connectivity, and customer interactions.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Drivers complete delivery updates directly in RouteLogic instead of texting or calling dispatch, reducing manual reconciliation and improving trust in delivery records.
- **Primary success metric the one number that defines success, from M3:** Percentage of successful deliveries completed directly in RouteLogic without off-platform communication.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 13%
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Core Dispatch CSAT must remain at or above 4.3. Investigate any decline below 4.3 before expanding rollout.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 20 percentage points, equivalent to increasing from 13% to 33%.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 69 per arm, preliminary calculator estimate. Validate against driver-level assignment and repeated deliveries before launch.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 stable assignment over 28 days, covering four weekly cycles. Confirm sufficient eligible traffic before launch.
- **Significance threshold p < 0.05 is standard, explain any deviation:** Two-sided p <0.05; 80% planning power.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Diego navigates three screens at the customer’s doorstep to mark a delivery complete, often with a package in one hand. Drivers bypass this flow and text dispatch, which updates records later. The primary-metric baseline is 13%; broader M3 workflow findings support the complexity problem.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Replace the three-screen completion flow with one “Delivered” action on the active stop. Record the outcome, show feedback within 1 second, distinguish saved from synced, and display confirmation automatically without another click.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Keep the app build identical except for the completion flow. Keep route optimization, notifications, onboarding, CS support, delivery evidence, compliance rules, dispatcher tools, and measurement identical. Driver profiles, package details, route activity, unsuccessful-delivery handling, and next-stop progression must also be identical between arms. Document and investigate unintended differences before interpreting the result.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that One-Tap Delivery Completion for Diego, the Delivery Driver, will result in drivers recording deliveries directly in RouteLogic instead of texting or calling dispatch, as measured by a 20-percentage-point improvement versus control in the percentage of successful deliveries completed directly in RouteLogic without confirmation SMS or calls within 28 days. We will protect Core Dispatch CSAT, maintaining it at or above 4.3, throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if the primary metric improves by ≥20 percentage points versus control, at two-sided p <0.05, and Core Dispatch CSAT remains at or above 4.3 after 28 days, provided the required sample has been reached.

We will ITERATE if the direction is positive but improvement is below 20 percentage points.

We will KILL if a sufficiently powered, valid experiment shows no improvement or a negative effect. We will INVESTIGATE, rather than kill, if the result is inconclusive or the required sample has not been reached.

The read date is fixed at the end of 28 days. No early efficacy decisions will be made; reliability and guardrail issues will still be monitored throughout the test.

The separate initiative target remains 38% completion within 90 days, from a 13% baseline.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** Sample size was the hardest parameter to define because deliveries repeat within drivers and dispatcher workflows may affect both groups. It did not change the hypothesis, but the preliminary 69 per arm needs validation and may require a longer test.

# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Tap Delivery Completion: one clear completion action, immediate feedback, and accurate sync status. |
| Persona | Diego, the Delivery Driver , who wants to complete deliveries quickly and accurately with minimal administrative effort despite weather, connectivity, and customer interactions. |
| Expected outcome | Drivers record deliveries directly in RouteLogic instead of texting or calling dispatch, reducing manual reconciliation and improving trust in delivery records. |
| Primary success metric | Percentage of successful deliveries completed directly in RouteLogic without off-platform communication. |
| Baseline rate | 13% |
| Guardrail metric | Core Dispatch CSAT must remain at or above 4.3. |
| Guardrail boundary | Investigate any decline below this boundary before expanding rollout. |
| Second guardrail | · |
| Minimum Detectable Effect | 20 percentage points |
| Sample size per arm | 69 |
| Traffic split | 50/50 |
| Test duration | 28 days |
| Significance threshold | p<0.05 |

## Control vs. Variant
- **Control (A):** Diego navigates three screens at the customer’s doorstep to mark a delivery complete, often with a package in one hand. Drivers bypass this flow and text dispatch, which updates records later. The primary-metric baseline is 13%; broader M3 workflow findings support the complexity problem.
- **Variant (B):** Replace the three-screen completion flow with one “Delivered” action on the active stop. Record the outcome, show feedback within 1 second, distinguish saved from synced, and display confirmation automatically without another click.
- **Held constant (isolation check):** Keep the app build identical except for the completion flow. Keep route optimization, notifications, onboarding, CS support, delivery evidence, compliance rules, dispatcher tools, and measurement identical. Driver profiles, package details, route activity, unsuccessful-delivery handling, and next-stop progression must also be identical between arms. Document and investigate unintended differences before interpreting the result.

## Hypothesis
> I believe that One-Tap Delivery Completion: one clear completion action, immediate feedback, and accurate sync status. for Diego, the Delivery Driver , who wants to complete deliveries quickly and accurately with minimal administrative effort despite weather, connectivity, and customer interactions. will result in Drivers record deliveries directly in RouteLogic instead of texting or calling dispatch, reducing manual reconciliation and improving trust in delivery records., as measured by a 20 percentage points change in Percentage of successful deliveries completed directly in RouteLogic without off-platform communication. within 28 days. We will protect Core Dispatch CSAT must remain at or above 4.3. throughout the test.

## Shipping criteria
> We will **ship** if Percentage of successful deliveries completed directly in RouteLogic without off-platform communication. improves by ≥ 20 percentage points at p<0.05 and Core Dispatch CSAT must remain at or above 4.3. does not reach Investigate any decline below this boundary before expanding rollout. after 28 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days, no results reviewed before this date.

# API Monetisation
## Commercial Strategy and Unit Economics for API Products
**Author: Oluwasegun Bakare**

## 1. Executive overview
API monetisation is the discipline of converting useful integration capabilities into sustainable economic value. Pricing is only one component: adoption, transaction reliability, supplier economics, merchant incentives and operational costs determine whether the proposition succeeds.

## 2. Define the value exchange
Identify the buyer, consumer, beneficiary and payer. These may be different parties in a payment ecosystem. Establish the customer's alternative, willingness to pay and the measurable value created by the API.

## 3. Commercial discovery
Segment merchants by use case, volume, integration maturity, support needs and price sensitivity. Use transaction data, customer interviews, competitor research and supplier discussions to test commercial hypotheses.

## 4. Monetisation models
| Model | Suitable use | Trade-off |
|---|---|---|
| Per successful transaction | Payments and vending | Revenue depends on successful volume |
| Percentage of value | Merchant acquiring | Exposure to transaction mix |
| Subscription | Recurring platform access | Adoption friction |
| Tiered pricing | High-volume integrations | Margin dilution |
| Minimum commitment | Reserved capacity | Customer commitment risk |
| Hybrid | Enterprise integrations | Billing complexity |
| Commission sharing | Distribution networks | Incentive alignment |

These are general options, not claims that I implemented every model.

## 5. Unit economics
Distinguish transaction value, recognised revenue, gross margin and contribution. Accounting treatment depends on principal-versus-agent assessment and applicable policies.

For an illustrative transaction fee of NGN 50, provider cost of NGN 30 and other variable costs of NGN 5, contribution is NGN 15. Fixed costs and taxes are excluded.

## 6. Commission-based vending
A commission can be credited through a reduced debit to a merchant's funded position. The merchant receives an economic incentive while the platform retains a spread.

Illustrative example:
| Component | NGN |
|---|---:|
| Face value | 1,000 |
| Supplier cost | 950 |
| Merchant commission | 30 |
| Merchant position debit | 970 |
| Platform spread | 20 |
| Other variable cost | 5 |
| Contribution | 15 |

The example describes cash economics, not a definitive revenue recognition policy.

## 7. Volume incentives and break-even
Higher commission should be justified by incremental contribution rather than transaction volume alone.

Assume NGN 1,000 face value, NGN 950 supplier cost and NGN 5 variable cost.
| Scenario | Base | Incentive |
|---|---:|---:|
| Merchant commission | 2% | 3% |
| Contribution per transaction | NGN 25 | NGN 15 |
| Successful transactions | 100,000 | 180,000 |
| Total contribution | NGN 2,500,000 | NGN 2,700,000 |

Break-even incentive volume = 2,500,000 / 15, rounded up to 166,667 transactions. The higher commission requires approximately 66.7% additional volume to preserve baseline contribution.

## 8. Incentive governance
Define eligibility, minimum commitments, assessment periods, effective dates, exclusions and reversion rules. Monitor incremental contribution and avoid rewarding volume that would have occurred without the incentive.

In my airtime commercialisation experience, higher commission tiers were linked to merchant commitments, with automatic reversion after a one-week assessment where applicable. Most participating merchants increased volume. No undisclosed merchant rates are reproduced here.

## 9. Competitive pricing and supplier partnerships
My work on a high-margin airtime vending proposition involved competitor pricing research, commercial analysis, strategic partnerships and reliable processing. The proposition delivered reported revenue growth of 30% within six months.

This result illustrates the combined importance of pricing, supplier economics and delivery reliability; it does not establish the isolated causal effect of any single intervention.

## 10. Payment routing economics
Different providers can impose different transaction costs. Compare eligible routes using cost, reliability, beneficiary reach and settlement obligations. Do not route solely on price when financial integrity or customer outcomes are at risk.

Illustrative fee NGN 50, provider A cost NGN 30, direct route cost NGN 15: gross spreads are NGN 20 and NGN 35 respectively, before other costs. This is not a claim of an implemented dynamic cost-optimisation algorithm.

## 11. Reliability as a commercial lever
Assume one million comparable attempts and an improvement in success from 97% to 99.6%. This produces 26,000 additional successful transactions. At fictional contribution of NGN 15 each, incremental contribution is NGN 390,000 before additional costs.

My reported platform reliability outcomes include the same success-rate improvement and a separate 90% reduction in processing-related failures. The financial calculation is illustrative, not measured revenue.

## 12. Merchant retention and service economics
Evaluate customer churn, integration switching costs, support demand and settlement experience. My same-day settlement work addressed merchant access to funds, while automated biller-health monitoring and proactive notifications reduced support tickets by a reported 80%.

Support ticket reduction can release operational capacity; it should not automatically be treated as realised cash savings.

## 13. Enterprise customisation
Evaluate reusable capabilities against customer-specific engineering and ongoing support costs. Consider setup fees, recurring commitments and usage-based pricing.

My white-label bill payment work adapted integrations, wallet funding, controls, reconciliation and exception handling to a client's commercial model. Successful end-to-end UAT enabled an expanded revenue model; production revenue is not asserted.

## 14. Cross-border payment propositions
International money movement requires analysis of funding arrangements, payout costs, settlement, compliance and partner obligations. My IMTO proposition work involved commercial and funding models, customer journeys, integrations and operational readiness.

## 15. Pricing configuration
Separate commercial configuration from transaction processing while ensuring consistent fee calculation, auditability and controlled changes.

```mermaid
flowchart LR
 A[Merchant agreement] --> B[Approved pricing configuration]
 B --> C[Fee calculation]
 C --> D[Transaction processing]
 D --> E[Financial records]
 E --> F[Reconciliation and reporting]
 F --> G[Commercial review]
```

Illustrative configuration, not a production contract:
```yaml
pricingPlan:
  currency: NGN
  feeMinorUnits: 5000
  chargeOn: SUCCESSFUL
  effectiveFrom: "2027-01-01"
  version: 2
```
NGN 5,000 minor units represents NGN 50. A system that reserves fees before processing must release or reverse them on definitive failure according to its financial rules.

## 16. Billing and financial controls
Use traceable transaction references, versioned pricing, agreed rounding, duplicate-charge prevention, reconciliation and authorised adjustments. Define the treatment of pending, failed, refunded and reversed transactions explicitly.

## 17. Forecasting and sensitivity
Illustrative monthly model with NGN 50 fee, NGN 35 variable cost and NGN 1 million fixed costs:
| Successful volume | Revenue | Contribution before fixed costs | After modelled fixed costs |
|---:|---:|---:|---:|
| 50,000 | 2,500,000 | 750,000 | -250,000 |
| 100,000 | 5,000,000 | 1,500,000 | 500,000 |
| 200,000 | 10,000,000 | 3,000,000 | 2,000,000 |

Break-even is 66,667 successful transactions. Model sensitivity to supplier costs, transaction mix, success rates and merchant concentration. These are fictional scenarios, not a forecast for an employer.

## 18. Commercial experimentation
```mermaid
flowchart TD
 A[Commercial hypothesis] --> B[Baseline and cohort]
 B --> C[Controlled pricing offer]
 C --> D[Measure adoption and contribution]
 D --> E{Meets guardrails?}
 E -->|Yes| F[Scale]
 E -->|No| G[Revise or revert]
```
Define comparison cohorts and observation windows. Control for seasonality and merchant mix where possible. Obtain appropriate approvals and communicate pricing terms transparently.

## 19. Commercial scorecard
| Metric | Definition |
|---|---|
| Active merchants | Merchants meeting defined activity criteria |
| Successful volume | Completed eligible transactions |
| Effective take rate | Recognised revenue divided by eligible transaction value |
| Contribution per transaction | Revenue less attributable variable costs per eligible transaction |
| Merchant churn | Lost merchants divided by opening eligible cohort |
| Revenue concentration | Share attributable to largest merchants |
| Cost to serve | Defined operational and infrastructure cost per customer or transaction |

## 20. Monetisation requirements template
- Customer segment and validated problem
- Value proposition and competitive alternatives
- Pricing unit and commercial terms
- Supplier costs and unit economics
- Volume assumptions and sensitivity
- Fee calculation and financial controls
- Incentive eligibility and reversion rules
- Operational ownership and approvals
- Adoption, margin and reliability targets
- Review cadence and exit criteria

## 21. Governance and risks
Review margin erosion, price discrimination risks, contractual commitments, supplier concentration, fraud, regulatory obligations and financial reporting. Align Finance, Commercial, Engineering, Operations and Compliance before introducing material pricing changes.

## 22. Conclusion
API monetisation succeeds when commercial design and technical delivery reinforce each other. A sustainable proposition makes the customer better off while protecting financial integrity and generating sufficient contribution to support continued investment.

### Further reading
- Stripe pricing: https://stripe.com/pricing
- AWS API Gateway pricing: https://aws.amazon.com/api-gateway/pricing/
- Google SRE service level objectives: https://sre.google/sre-book/service-level-objectives/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- IFRS 15 overview: https://www.ifrs.org/issued-standards/list-of-standards/ifrs-15-revenue-from-contracts-with-customers/

### Evidence and confidentiality
Professional examples reflect reported experience. Financial models, configuration and diagrams are illustrative. Actual confidential rates, contracts and customer identities are excluded. External links, diagrams and technical examples require independent validation before public release.

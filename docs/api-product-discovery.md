# API Product Discovery: From Customer Problems to Validated Product Opportunities

**Author:** Oluwasegun Bakare  
**Domain:** Technical Product Management | API Platforms | Enterprise Software

## 1. Introduction

One of the most expensive mistakes a technology business can make is successfully building a product that its customers do not need.

The risk becomes particularly significant when developing API products because the investment extends beyond software development. It may involve infrastructure, third-party integrations, commercial agreements, security controls, regulatory requirements and ongoing operational support.

Throughout my career in enterprise software and financial services, I have encountered situations where the initial product assumptions did not fully reflect customer behaviour, operational realities or commercial requirements.

Some of the most valuable product decisions I have made involved challenging an existing direction rather than introducing another feature.

For me, product discovery is not simply a preliminary activity before development begins. It is a continuous process of reducing uncertainty, understanding customer problems and determining whether a proposed solution deserves investment.

This document presents a practical approach to API product discovery, informed by my professional experience and supported by illustrative frameworks that can be applied across industries.

## 2. Understanding the purpose of API product discovery

API product discovery should establish whether an opportunity is desirable, commercially viable, technically feasible and operationally sustainable.

| Discovery dimension | Fundamental question |
|---|---|
| Customer desirability | Does the proposed capability solve a meaningful customer problem? |
| Commercial viability | Can the business generate sustainable value from the solution? |
| Technical feasibility | Can the required capability be delivered within the existing or planned architecture? |
| Operational feasibility | Can the organisation support the capability reliably? |
| Risk and compliance | Can the solution operate within acceptable security, regulatory and financial boundaries? |
| Strategic alignment | Does the opportunity support the organisation's broader product objectives? |

These dimensions are interconnected.

A customer may express strong interest in an API capability, but the opportunity may not justify investment if the integration costs, operational dependencies or regulatory requirements make the proposition commercially unsustainable.

Similarly, a technically feasible solution may deliver little value if the underlying customer problem has not been properly understood.

Discovery should reduce these uncertainties before significant resources are committed.

## 3. Start with the problem, not the requested solution

Customers and internal stakeholders frequently communicate their needs in the form of proposed features.

A merchant may request a new transaction-status endpoint. An operations team may request an additional dashboard. A commercial stakeholder may request integration with another service provider.

These requests can be valuable starting points, but they do not necessarily describe the underlying problem.

For example:

| Requested solution | Possible underlying problem |
|---|---|
| New transaction-status endpoint | Customers cannot reliably determine the final outcome of transactions |
| Additional reporting dashboard | Finance teams struggle to reconcile transaction records |
| Faster API response | Slow responses are disrupting customer journeys |
| New service provider integration | Existing providers offer insufficient coverage or reliability |
| Automated refunds | Manual reversal processes create delays and operational risks |
| Additional settlement functionality | Existing settlement timelines create cash-flow challenges |

These are illustrative examples rather than descriptions of specific employer systems.

The Product Manager's responsibility is to investigate why the requested capability is needed, who experiences the problem and what outcome would represent a meaningful improvement.

Sometimes, the most effective solution may be different from the feature originally requested.

## 4. Challenging assumptions before committing to development

Product discovery becomes particularly important when a Product Manager inherits an existing initiative.

An approved MVP, an established delivery timeline or an executive commitment does not automatically mean that the underlying product assumptions are correct.

### Experience in practice: Challenging an existing MVP strategy

In one of my previous roles within financial technology, I encountered an existing product direction that required further validation against the needs of the Nigerian market.

Rather than treating the initial MVP strategy as an unquestionable delivery commitment, I conducted market analysis and engaged with the relevant customer segments.

The discovery process involved understanding the needs and behaviour of agents and aggregators, identifying their pain points and evaluating whether the proposed product capabilities addressed those needs.

The findings gave me grounds to challenge the existing direction with executive leadership and recommend prioritising features that were better aligned with validated customer requirements.

This helped redirect product investment and protect the business from a potentially costly product mislaunch.

The experience reinforced an important principle: the responsibility of a Product Manager is not simply to deliver an agreed roadmap. It is also to ensure that the roadmap remains commercially and strategically relevant.

Challenging an assumption should not be about proving that another stakeholder is wrong. It should be about improving the quality of the decision through evidence.

### Assumption validation framework

I recommend maintaining a structured record of the assumptions underlying a product opportunity.

| Assumption category | Example assumption | Validation approach |
|---|---|---|
| Customer need | Customers experience significant difficulty completing a process | Customer interviews and workflow observation |
| Adoption | Customers will integrate the proposed API | Integration discussions and pilot commitments |
| Commercial value | Customers will pay for the capability | Pricing discussions and commercial validation |
| Technical capability | Existing infrastructure can support the required functionality | Architecture reviews and technical experiments |
| Operational readiness | Existing teams can support the new service | Operational process reviews |
| Regulatory feasibility | The proposed service can operate within applicable requirements | Risk and compliance assessment |

The objective is to distinguish what the organisation knows from what it merely believes.

## 5. Identifying the stakeholders behind an API product

API products frequently involve multiple stakeholders whose needs differ considerably.

The developer integrating an API may not be the person approving the commercial agreement. The person responsible for reconciliation may not be the person initiating transactions.

Understanding these distinctions is essential.

| Stakeholder | Discovery focus |
|---|---|
| Business decision-maker | Business objectives, revenue opportunities and commercial expectations |
| Software developer | Integration requirements, documentation and technical constraints |
| Solution architect | System compatibility, dependencies and architectural considerations |
| Operations team | Transaction monitoring, exceptions and incident handling |
| Finance team | Funding, settlement, reconciliation and reporting |
| Risk and compliance team | Security, regulatory requirements and financial controls |
| End user | Convenience, reliability and successful completion of the intended task |

Discovery should establish who experiences the problem, who approves the solution, who integrates the product and who supports it after launch.

Failure to identify these stakeholders early can result in a product that meets its functional requirements but fails to support the customer's wider business operations.

## 6. Combining qualitative and quantitative discovery

Customer interviews provide valuable insights into motivations, frustrations and expectations.

However, customer feedback should be considered alongside behavioural and operational data wherever possible.

A frequently reported problem may affect only a small segment of customers. Conversely, a significant operational issue may generate relatively few complaints because customers have already developed workarounds or moved to competing services.

I recommend combining multiple evidence sources.

| Discovery method | What it helps establish |
|---|---|
| Customer interviews | Motivations, pain points and expectations |
| Workflow observation | Actual behaviour and process inefficiencies |
| Transaction analytics | Usage patterns, failure rates and abandonment |
| Support ticket analysis | Recurring customer and integration challenges |
| Competitive analysis | Market alternatives and capability gaps |
| Commercial stakeholder discussions | Revenue opportunities and customer demand |
| Technical investigation | Platform constraints and integration dependencies |
| Operational process reviews | Manual interventions and exception-handling challenges |

### Experience in practice: Understanding customer behaviour through data

During an earlier business analytics and product role, I analysed transaction behaviour to better understand customer activity.

The insights informed a targeted customer-engagement strategy that contributed to a 10% increase in customer retention.

This experience demonstrated the importance of using behavioural evidence rather than relying exclusively on stated customer preferences.

For API products, similar principles can be applied to transaction frequency, integration abandonment, error patterns, inactive API consumers and changes in customer usage.

The objective is not simply to collect more data. It is to identify evidence that improves the quality of product decisions.

## 7. Discovering opportunities within existing platforms

Product discovery is often associated with developing new products.

However, some of the most valuable opportunities emerge from understanding how customers interact with existing platforms.

### Experience in practice: Improving transaction routing

While managing a multi-tenant financial services platform, I identified an opportunity to improve transaction routing.

I led the development and rollout of an enhanced routing solution, which contributed to a 7% reduction in customer churn and a 5% increase in customer acquisition.

The experience demonstrated how improvements within an existing platform can create measurable commercial value without requiring an entirely new product.

It also reinforced the importance of understanding the relationship between underlying technical capabilities and customer behaviour.

A transaction-routing improvement may appear to be an infrastructure initiative, but its value should ultimately be assessed through the customer and business outcomes it enables.

### Opportunity discovery signals

For an established API product, useful discovery signals include:

- Increasing transaction failure rates.
- Declining customer activity.
- Repeated requests for alternative integrations.
- High customer support demand.
- Recurring operational exceptions.
- Integration delays.
- Increased customer acquisition costs.
- Competitor capabilities attracting existing customers.
- Underutilised product functionality.

Each signal represents a potential opportunity for investigation, not automatic justification for development.

## 8. Understanding multi-market and multi-tenant requirements

A product that succeeds in one market may not necessarily succeed in another.

Customer behaviour, infrastructure, regulatory requirements, commercial arrangements and operational processes can differ significantly.

### Experience in practice: Multi-country platform management

While managing a multi-tenant agency banking platform serving Kenya, Ghana, the Democratic Republic of Congo and Tanzania, I had to balance common platform capabilities with country-specific business, regulatory, technical and operational requirements.

This experience highlighted the importance of distinguishing between requirements that should be supported by the core platform and those that need market-specific configuration or controlled customisation.

The discovery process for multi-market products should establish which customer needs are universal and which are dependent on the local operating environment.

### Requirement classification framework

| Requirement type | Recommended consideration |
|---|---|
| Common platform requirement | Evaluate for inclusion in the shared product capability |
| Market-specific requirement | Evaluate configurable behaviour or market-specific extensions |
| Regulatory requirement | Establish mandatory controls and local compliance needs |
| Customer-specific requirement | Assess commercial value, reusability and maintenance implications |
| Experimental requirement | Validate demand before committing to permanent implementation |

This approach helps protect platform scalability while accommodating legitimate differences between markets.

## 9. Translating business problems into API capabilities

Once a customer problem has been sufficiently validated, the Product Manager must work with technical stakeholders to determine how the platform should address it.

This requires translating business outcomes into functional and non-functional requirements.

### Experience in practice: Merchant acquiring API development

During my time managing a merchant acquiring product, I led the development of an API that expanded the platform's integration capabilities for card acceptance.

The initiative involved understanding merchant and partner integration requirements and translating those requirements into scalable API functionality.

The experience reinforced the importance of considering how customers intend to consume a platform's capabilities, rather than focusing exclusively on how those capabilities are implemented internally.

### Illustrative requirement translation

Consider a merchant that cannot reliably determine the final status of a payment.

| Requirement layer | Illustrative definition |
|---|---|
| Customer problem | The merchant cannot consistently confirm whether a payment has completed |
| Business outcome | Reduce transaction uncertainty and unnecessary manual investigations |
| Functional capability | Retrieve the current transaction status using a unique reference |
| API operation | GET /v1/transactions/{transactionReference} |
| Data requirement | Transaction reference, current status and relevant timestamps |
| Security requirement | Restrict access to authorised customers and their own transactions |
| Operational requirement | Provide traceability and appropriate exception-handling procedures |
| Success metric | Reduction in transaction-status enquiries and unresolved transactions |

The endpoint and requirements above are illustrative and do not represent an actual employer API.

The example demonstrates how a customer problem can be translated into a technical capability without losing sight of the original business outcome.

### Illustrative acceptance criteria

Given that an authenticated merchant requests the status of a transaction belonging to its account:

- The API should return the current authoritative transaction status when the reference is valid.
- The response should include the relevant transaction reference and status information.
- The API should distinguish pending transactions from completed or failed transactions.
- Requests for transactions outside the merchant's authorised scope should not disclose protected information.
- Temporary service failures should return documented error responses.
- The request should be traceable through appropriate operational logging.

Acceptance criteria should be refined collaboratively with Engineering, Security and Operations before implementation.

## 10. Discovering the complete enterprise business process

Enterprise integration requirements can appear straightforward until the underlying business processes are examined.

A request to enable bill payments, for example, may involve significantly more than submitting a payment request and returning a response.

The complete process may include customer funding, balance validation, transaction fulfilment, accounting, settlement, reconciliation and exception management.

### Experience in practice: White-label bill-payment solution

I led the customisation and delivery of a white-label bill-payment solution designed to accommodate a client's specific commercial and operational requirements.

The initiative involved API integrations, wallet funding flows, transaction controls, reconciliation and exception handling.

Implementation challenges required coordination between technical teams, operational stakeholders and the client before successful end-to-end user acceptance testing was achieved.

The experience reinforced the importance of understanding the complete business process behind an integration.

A technically successful API call does not necessarily mean that the customer's business process has been completed successfully.

### Illustrative enterprise discovery flow

```mermaid
flowchart TD
    A[Customer Initiates Transaction] --> B[Authentication and Validation]
    B --> C[Funding and Balance Checks]
    C --> D[Service Fulfilment]
    D --> E{Transaction Outcome}
    E -->|Successful| F[Record Transaction]
    E -->|Pending| G[Status Verification]
    E -->|Failed| H[Exception Handling]
    G --> E
    F --> I[Accounting and Reconciliation]
    H --> J[Refund or Resolution Where Applicable]
    I --> K[Reporting and Settlement]
    J --> K
```

This diagram is a conceptual educational example, not a representation of a proprietary implementation.

The discovery exercise should identify responsibilities, system dependencies, financial controls and possible failure scenarios across the complete transaction journey.

## 11. Customer reporting as a discovery opportunity

Customer reporting is sometimes treated as a secondary feature within API products.

However, transaction visibility can be central to the customer's ability to operate its business.

### Experience in practice: Merchant reporting portal

While managing a merchant acquiring product, I led the end-to-end development of a reporting portal designed to improve merchant transaction visibility.

My responsibilities included customer discovery, requirements gathering, feedback synthesis, feature definition and delivery.

The initiative demonstrated the importance of understanding what customers need to do after transactions have been processed.

A payment product does not end at the point of transaction authorisation. Customers may need to investigate exceptions, reconcile records, monitor performance and obtain information required for financial reporting.

These post-transaction activities can reveal opportunities for additional API capabilities, reporting services and operational improvements.

## 12. Defining and validating the MVP

An MVP should represent the smallest coherent product capability that can deliver meaningful customer value and test the most important assumptions.

For API products, defining an MVP requires particular care because some capabilities cannot be safely deferred.

A payment API may have a limited set of supported use cases, but it still requires appropriate authentication, transaction controls, error handling and operational safeguards.

### Illustrative MVP classification

| Capability | Classification | Rationale |
|---|---|---|
| Core transaction initiation | Essential | Enables the primary customer outcome |
| Transaction-status retrieval | Essential | Provides visibility into transaction outcomes |
| Authentication and authorisation | Essential | Protects the service and customer information |
| Duplicate-request protection | Essential where duplicate execution creates material risk | Prevents unintended repeated transactions |
| Basic operational monitoring | Essential | Supports safe service operation |
| Additional payment methods | Potential future enhancement | Expands functionality after initial validation |
| Advanced analytics dashboard | Potential future enhancement | May not be necessary for the initial use case |
| Additional market integrations | Potential future enhancement | Depends on validated demand and strategic priorities |

This classification is illustrative. Actual MVP scope should depend on the product's use case, customer requirements and risk profile.

The objective is to reduce unnecessary scope without compromising the integrity of the product.

## 13. Technical discovery and feasibility assessment

Product Managers do not need to replace software engineers or solution architects.

However, they should understand technical constraints sufficiently to participate in informed product decisions.

For API products, technical discovery should consider:

| Technical dimension | Discovery questions |
|---|---|
| Integration architecture | Which systems need to communicate, and through what interfaces? |
| Authentication | How will API consumers establish their identity and permissions? |
| Data contracts | What information must be exchanged, validated and protected? |
| Dependencies | Which internal and external services are required? |
| Transaction state | How will pending, successful and failed operations be represented? |
| Idempotency | How will duplicate requests be handled safely? |
| Performance | What latency, throughput and availability expectations apply? |
| Failure handling | What happens when a dependency is unavailable or returns an uncertain outcome? |
| Observability | How will requests, transactions and incidents be monitored? |
| Scalability | Can the solution support anticipated customer and transaction growth? |
| Compatibility | How will future changes affect existing API consumers? |

Technical discovery should identify uncertainties early enough to influence product scope and commercial commitments.

Where feasibility is uncertain, a technical investigation or proof of concept may be more appropriate than committing immediately to full development.

## 14. Prioritising discovery opportunities

Not every identified problem requires the same level of investigation.

Some opportunities have strong supporting evidence and relatively low uncertainty. Others require substantial validation before investment can be justified.

I recommend assessing opportunities using the following dimensions:

| Dimension | Evaluation question |
|---|---|
| Problem severity | How significantly does the problem affect customers? |
| Problem frequency | How often does the problem occur? |
| Customer reach | How many relevant customers experience it? |
| Commercial potential | What business value could solving the problem create? |
| Evidence confidence | How reliable is the available evidence? |
| Strategic relevance | Does the opportunity support the product's direction? |
| Risk exposure | What are the consequences of proceeding without further validation? |

### Illustrative discovery decision matrix

| Customer value | Evidence confidence | Recommended action |
|---|---|---|
| High | High | Progress to feasibility assessment and prioritisation |
| High | Low | Conduct focused discovery and validation |
| Low | High | Defer unless strategically or operationally necessary |
| Low | Low | Avoid significant investment until stronger evidence emerges |

Mandatory security, regulatory and operational requirements should be evaluated separately.

The purpose of the framework is to determine where further discovery is likely to create the greatest decision-making value.

## 15. Measuring discovery outcomes

Discovery should produce better decisions, not simply more research documentation.

Useful discovery measures may include:

| Metric | Purpose |
|---|---|
| Assumptions validated | Determines whether critical uncertainties have been addressed |
| Problem validation rate | Measures how frequently investigated problems are supported by evidence |
| Pilot conversion | Indicates whether interested customers progress to actual product usage |
| Integration completion rate | Evaluates whether proposed capabilities can be successfully adopted |
| Time to validated decision | Measures the efficiency of the discovery process |
| Post-launch adoption | Tests whether the validated opportunity translates into actual usage |
| Post-launch outcome achievement | Determines whether the product solves the intended problem |
| Requirements rework | Identifies gaps in initial discovery and technical understanding |

These measures should be interpreted carefully.

For example, a high assumption validation rate is not necessarily evidence of effective discovery if the team only investigates assumptions that are likely to be confirmed.

Rejecting an unsuitable opportunity can be just as valuable as validating a promising one.

The ultimate objective is to improve the quality of product investment decisions.

## 16. A practical API product discovery operating model

I recommend the following iterative discovery process.

```mermaid
flowchart TD
    A[Identify Opportunity] --> B[Define Customer Problem]
    B --> C[Identify Stakeholders and Assumptions]
    C --> D[Collect Qualitative and Quantitative Evidence]
    D --> E{Problem Validated?}
    E -->|No| F[Reframe Defer or Reject]
    F --> A
    E -->|Yes| G[Explore Solution Options]
    G --> H[Commercial and Technical Assessment]
    H --> I{Viable and Feasible?}
    I -->|No| G
    I -->|Yes| J[Define MVP and Success Criteria]
    J --> K[Pilot or Controlled Release]
    K --> L[Measure Customer and Business Outcomes]
    L --> M[Scale Iterate or Reconsider]
    M --> A
```

Discovery and delivery should inform each other continuously.

Customer feedback, technical findings and operational insights generated during implementation should be used to refine the original assumptions and requirements.

A validated product opportunity should remain open to reconsideration when new evidence becomes available.

## 17. Reusable API product discovery template

The following template can be used to investigate a new API opportunity or an improvement to an existing product.

### Opportunity definition

| Field | Required information |
|---|---|
| Opportunity title | Short description of the proposed opportunity |
| Problem statement | Customer problem expressed independently of a proposed solution |
| Target customers | Relevant customer segments and stakeholders |
| Current process | How customers currently complete the task |
| Problem evidence | Research, data and operational findings |
| Existing alternatives | Current solutions and workarounds |
| Business impact | Commercial, operational or strategic consequences |

### Validation and feasibility

| Field | Required information |
|---|---|
| Key assumptions | Uncertainties requiring validation |
| Discovery methods | Planned interviews, analysis or technical investigations |
| Solution alternatives | Potential approaches to addressing the problem |
| Technical dependencies | Required systems, integrations and platform capabilities |
| Commercial assessment | Revenue potential, costs and commercial constraints |
| Risk assessment | Security, regulatory and operational considerations |

### Product decision

| Field | Required information |
|---|---|
| Recommended approach | Proposed solution supported by available evidence |
| MVP scope | Essential capabilities and explicit exclusions |
| Success criteria | Measurable customer and business outcomes |
| Validation plan | Pilot, prototype or controlled release approach |
| Outstanding questions | Unresolved assumptions and dependencies |
| Decision | Proceed, investigate further, defer or reject |
| Ownership | Responsible stakeholders and decision-makers |

The template should support collaborative decision-making rather than becoming an administrative requirement disconnected from product outcomes.

## 18. Conclusion

Effective API product discovery requires more than collecting customer requirements and translating them into engineering tasks.

It requires understanding the problem behind the request, validating assumptions, analysing customer behaviour, investigating technical dependencies and assessing whether the proposed solution can create sustainable value.

My experience across merchant acquiring, agency banking, enterprise software and payment infrastructure has reinforced the importance of questioning assumptions, understanding complete business processes and connecting technical capabilities to measurable customer outcomes.

Sometimes, discovery leads to a new API capability. Sometimes, it reveals an opportunity to improve an existing platform. In other situations, it provides the evidence needed to challenge an agreed product direction or avoid unnecessary investment.

For me, successful product discovery is not measured by how many ideas progress into development.

It is measured by the quality of the decisions made before, during and after development.

---

**About the author**

Oluwasegun Bakare is a Senior Technical Product Manager with professional experience across IT infrastructure, telecommunications, enterprise software and financial services.

[Connect on LinkedIn](https://linkedin.com/in/oluwasegunbakare)

**Disclaimer:** Professional examples are anonymised and based on the author's career experience. Technical specifications, diagrams, discovery frameworks, decision models and templates are illustrative educational resources and do not represent proprietary employer systems or confidential business processes.

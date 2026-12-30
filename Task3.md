# Task 3 – Life Cycle Model Selection

## Objective

The objective of this task is to evaluate and compare different software development life cycle models for the SmartCycle project. The task examines Waterfall, Object-Oriented SDLC and Spiral models over a proposed 24-week development period to identify the approach that best handles changing requirements, reuse, testing and project risks.

## Work Completed

### 1. Waterfall Model – 24-Week Plan
- Prepared a 24-week development schedule divided into requirements analysis, system and object design, implementation, integration and testing, and deployment.
- Identified the expected deliverables for each phase, including the Software Requirements Specification (SRS), use cases, architecture, class diagrams, interface contracts and test reports.
- Considered the reuse of existing API specifications, design patterns, vendor documentation and common services.
- Explained the importance of formal reviews, approvals and documentation.
- Identified the major limitation: changes discovered in later phases may require previously completed documents, designs and code to be revisited.

### 2. Object-Oriented Systems Development Life Cycle
- Prepared an OO SDLC plan covering object-oriented analysis, object-oriented design, prototyping, incremental implementation and integration.
- Identified important deliverables such as domain models, class diagrams, sequence diagrams, state models and interface definitions.
- Included prototypes for the bike-unlock flow, station map, full-station return and hardware API.
- Planned incremental development of rider, trip, payment, station and operator capabilities.
- Highlighted how object-centred design, reuse and continuous testing help accommodate evolving requirements.

### 3. Spiral Model – 24-Week Plan
- Divided the project into five risk-focused development cycles.
- Identified stakeholder goals, risk registers and proof-of-concept work in the initial cycle.
- Considered rider and trip risks, hardware and station integration risks, fare and compliance risks, and final deployment readiness.
- Included prototypes, security reviews, vendor simulators, payment/KYC integration and reliability testing.
- Explained how repeated risk assessment helps manage uncertainty, while also recognising the additional planning and management effort required.

### 4. Rework Rule and Change Scenarios
- Established a common rework measurement rule: one person-week is charged for each completed phase or iteration that must be reopened.
- Identified five representative changes:
  - Change in KYC and payment rules after requirements are baselined.
  - Vendor changes to the dock API message format and lock acknowledgement behaviour.
  - Introduction of a cargo bike with a different lock and flat fare.
  - Combination of peak-hour pricing, student discounts and subscriptions.
  - Introduction of approved geofenced parking locations outside stations.
- Used the same change scenarios to evaluate how each life cycle model responds to changing requirements.

### 5. Change Replay and Rework Analysis
- Replayed all five changes against Waterfall, OO SDLC and Spiral.
- Examined how many completed phases or iterations would need to be reopened under each model.
- Compared the resulting rework totals to understand the impact of late changes.
- Recorded the following results:
  - Waterfall: 15 rework units.
  - Object-Oriented SDLC: 7 rework units.
  - Spiral: 5 rework units.
- Performed a sensitivity check by changing the rework measurement rule and examining whether the ranking of the models changed.

### 6. Selected Life Cycle Model and Justification
- Recommended an iterative Object-Oriented SDLC with targeted Spiral-style risk reviews.
- Selected this approach because it supports incremental development, prototyping, reuse and continuous testing.
- Identified payment, KYC and hardware integration as areas that require additional risk assessment.
- Retained formal approval stages for compliance and deployment.
- Explained when the recommendation could change:
  - Waterfall would become more suitable if requirements were stable, vendor interfaces were proven and formal baselines were mandatory.
  - Spiral would become more suitable if technical uncertainty or safety impact increased substantially.

## Key Design Decisions
- A change-tolerant development approach is preferred because SmartCycle requirements may evolve during the 24-week project.
- Continuous testing and prototyping should be included instead of postponing validation until the end.
- High-risk areas such as payment, KYC and hardware integration require focused risk reviews.
- Formal documentation and approval stages should be retained for compliance and deployment.
- The final approach combines the flexibility of OO SDLC with targeted risk-management practices from Spiral.

## Outcome

Task 3 establishes that an iterative Object-Oriented SDLC with targeted Spiral-style risk reviews is the most suitable approach for SmartCycle. Although Spiral produces the lowest rework total in the comparison, OO SDLC offers a practical balance between flexibility, continuous testing and manageable planning effort. This approach allows SmartCycle to respond to changing requirements while maintaining reliability, documentation and control over high-risk areas.
# Task 1 – Object Identification and Requirements Inquiry

## Objective
The objective of this task is to identify and classify the important objects involved in the SmartCycle bike-sharing system. It focuses on understanding the system boundary, identifying object responsibilities and determining the information and behaviours required for the proposed system.

## Work Completed

### 1. Object Identification and Classification
- Applied the four-part object identification test based on identity, state, behaviour and system relevance.
- Analysed 15 candidate elements from the SmartCycle scenario.
- Classified each candidate as a class, attribute, operation, external system component or an item requiring further information.
- Identified important classes such as Rider, Bike, DockStation, Trip, Payment, Report and SubscriptionPlan.
- Explained why certain elements, such as Price and Battery, are treated as attributes rather than independent classes.

### 2. Ambiguity and Assumption Analysis
- Identified eight unclear requirements in the corporation's initial system description.
- Prepared questions to clarify payment failures, damaged-bike handling, fleet rebalancing, KYC verification and full-station returns.
- Also considered student discounts, vendor API behaviour and data-retention requirements.
- Proposed temporary assumptions for each ambiguity to establish a starting point for system design.
- Highlighted the need to validate these assumptions with the corporation before production development.

### 3. Encapsulation of Core Classes
- Explained encapsulation using the Bike, Trip and DockStation classes.
- Identified private attributes and public operations for each class.
- Defined validation rules to prevent invalid operations, such as unlocking a damaged bike, starting duplicate trips or accepting bikes when a station has no available slots.
- Demonstrated how business rules should be enforced within the responsible domain classes rather than depending only on application-level validation.

## Key Design Decisions
- Core entities with independent identity, state and behaviour are represented as classes.
- External devices and physical components are kept outside the SmartCycle software boundary.
- Unclear requirements are documented instead of making unsupported assumptions.
- Critical business rules are enforced through encapsulated class operations.

## Outcome
Task 1 establishes the foundation of the SmartCycle object-oriented design by identifying the main classes, their responsibilities and the important system constraints. The ambiguity analysis also provides a clear set of requirements that must be confirmed before moving towards detailed design and implementation.
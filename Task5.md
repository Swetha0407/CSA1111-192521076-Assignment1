# Task 5 – Model-Driven Development (MDD)

## Objective

The objective of this task is to understand how Model-Driven Development can be applied to the SmartCycle system. It focuses on creating platform-independent models and transforming them into platform-specific outputs to improve consistency, reduce repetitive development work and support future system changes.

## Work Completed

### 1. Computation-Independent Model (CIM)
- Prepared a CIM describing SmartCycle's business requirements without depending on a particular programming language, database or device platform.
- Identified important business rules related to rider verification, bike availability, trip creation and fare calculation.
- Defined the relationship between completed trips and payment obligations.
- Included valid bike-return conditions involving station slots and approved geofenced parking areas.
- Considered access control and data-retention requirements for sensitive identity and payment information.

### 2. Platform-Independent Model (PIM)
- Developed a platform-independent object model for the SmartCycle system.
- Identified the main classes: Rider, Bike, Trip, FarePolicy and SubscriptionPlan.
- Defined important attributes, relationships and operations for each class.
- Established how riders are associated with trips and subscription plans.
- Described how FarePolicy is used by FareCalculator to determine trip charges.
- Kept the model independent of specific implementation technologies.

### 3. Platform-Specific Models (PSMs)
- Identified how the PIM can be transformed into platform-specific models.
- Prepared a mobile application PSM mapping domain concepts to Android and iOS screens, API request/response DTOs, validation states and view models.
- Prepared a relational database PSM mapping classes to tables, attributes to columns and associations to foreign keys.
- Identified the database tables RIDER, BIKE, TRIP, FARE_POLICY and SUBSCRIPTION_PLAN.
- Ensured that fare calculation remains authoritative in the backend rather than being independently implemented by each mobile client.

### 4. Transformation Rules
- Defined seven transformation rules for converting the PIM into platform-specific outputs.
- Covered class-to-table mapping, attribute-to-column mapping, primary-key generation and foreign-key creation.
- Explained how enumeration values become constrained database codes or enums.
- Identified how business operations map to service/API methods rather than database columns.
- Included client-contract generation to maintain consistent API definitions across Android, iOS and web applications.

### 5. Worked Transformation – Trip to Relational Table
- Selected the Trip class to demonstrate the transformation process.
- Applied the class, attribute, identifier and association transformation rules.
- Mapped Trip attributes to relational database columns.
- Defined `trip_id` as the primary key.
- Added `rider_id` and `bike_id` as foreign keys referencing the RIDER and BIKE tables.
- Specified appropriate data types and constraints for start time, end time, status and fare amount.
- Explained how the generated table maintains referential integrity and stores trip lifecycle information.

### 6. Rule Change Test – First 30 Minutes Free for Subscribers
- Evaluated how MDD handles a new business rule that makes the first 30 minutes free for subscribers.
- Added the new rule once to the central PIM FarePolicy/rule model.
- Explained how the relevant backend fare service and API/client contract outputs can be regenerated or updated.
- Compared this approach with separate hand-written fare implementations across Android, iOS and web.
- Identified the benefit of maintaining one authoritative fare rule and reducing inconsistencies between platforms.
- Highlighted that generated outputs still require review, compilation and regression testing.

### 7. Round-Trip Engineering Risk
- Identified model-code inconsistency as a major risk in round-trip engineering.
- Explained how directly editing generated code can cause changes to be lost during later regeneration.
- Recommended treating generated files as read-only and using designated extension points for custom logic.
- Suggested correcting the source model or transformation template when generated structures contain defects.
- Included version control, CI checks and generator/model version tracking to maintain consistency and reproducibility.

### 8. When MDD Is Not Worthwhile
- Identified situations where MDD may introduce more overhead than benefit.
- Considered small, short-lived features, rapidly changing requirements and systems with little repetitive structure.
- Explained that maintaining transformation rules may become unnecessary overhead for such features.
- Recommended using MDD selectively for stable domain schemas, shared API contracts and database mappings rather than forcing it onto highly interactive UI details or vendor-specific firmware.

## Key Design Decisions
- CIM captures business requirements independently of implementation technology.
- PIM provides a common representation of SmartCycle's domain objects and relationships.
- PSM maps the PIM into specific mobile and database platforms.
- Transformation rules should maintain consistency across generated outputs.
- Fare calculation should have one authoritative backend implementation.
- Generated code should not be modified directly without updating the corresponding model or transformation rules.
- MDD should be applied selectively where stable structures and repetitive mappings justify its use.

## Outcome

Task 5 demonstrates how Model-Driven Development can improve consistency and reduce repetitive work in the SmartCycle system. By transforming a common platform-independent model into platform-specific outputs, the system can maintain shared domain structures and business rules across multiple platforms. The analysis also highlights the importance of controlling generated-code changes and applying MDD only where its benefits justify the additional complexity.
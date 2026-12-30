# Task 2 – Modular Object Design: Evaluating Structural Alternatives

## Objective

The objective of this task is to evaluate different object-oriented design structures for the SmartCycle system. It focuses on comparing inheritance and composition to determine how bike-specific behaviour and frequently changing fare rules can be organised in a modular and maintainable manner.

## Work Completed

### 1. Alternative A – Inheritance with Fare Logic Inside Bike Types
- Designed an inheritance-based structure with an abstract `Bike` superclass.
- Identified `StandardBike`, `ElectricBike` and `CargoBike` as subclasses of the Bike class.
- Assigned fare calculation responsibilities to individual bike subclasses.
- Explained how abstraction, inheritance, polymorphism and encapsulation are applied in this design.
- Considered how different bike types could implement their own fare calculation methods.

### 2. Alternative B – Composition with Replaceable Fare Policies
- Designed a composition-based structure where bike classes handle physical bike behaviour separately from fare calculation.
- Introduced `FareCalculator` to coordinate fare calculation and `FarePolicy` as a common interface.
- Identified separate fare components such as `TimeBasedFarePolicy`, `PeakHourRule`, `StudentDiscountRule` and `SubscriptionRule`.
- Explained how fare policies can be replaced through configuration or dependency injection without modifying bike subclasses.
- Considered how the same fare rules can be reused across Android, iOS and the operator web dashboard through a shared backend service.

### 3. Comparison of Structural Alternatives
- Compared both alternatives based on coupling, cohesion, reusability, ease of modification and design risk.
- Identified that inheritance connects bike subclasses directly to pricing responsibilities, making fare changes more difficult.
- Observed that composition separates pricing logic from physical bike behaviour and supports better reuse.
- Also considered the additional configuration and testing complexity introduced by combining multiple fare rules.

### 4. Change Impact Analysis
- Evaluated both designs against three possible changes:
  - Introducing a cargo bike with a different lock and flat fare.
  - Implementing peak-hour pricing across all bike types.
  - Combining student discounts with subscription benefits.
- Compared the number of modified classes, added classes and additional decision branches required by each alternative.
- Identified that composition generally reduces changes to existing bike classes when new fare rules are introduced.

### 5. Selected Design and Justification
- Selected Alternative B, composition with replaceable `FarePolicy` objects, as the preferred design.
- Retained inheritance for stable differences in physical bike behaviour, such as cargo capacity and e-bike battery checks.
- Used polymorphism through the FarePolicy interface to support different fare calculation strategies.
- Identified the need for deterministic rule ordering, currency rounding rules, effective dates and automated tests when combining fare policies.

## Key Design Decisions
- Bike classes should focus on physical characteristics and bike-related operations rather than pricing.
- Fare calculation should be handled by independent and replaceable policy objects.
- Composition is preferred for frequently changing business rules.
- Inheritance remains useful for stable and specialised bike behaviour.
- Fare-policy configurations should be versioned and auditable to maintain consistency.

## Outcome

Task 2 establishes a modular object-oriented structure for SmartCycle by separating bike behaviour from fare calculation responsibilities. The selected composition-based design improves cohesion, reduces coupling and supports future changes in pricing without requiring modifications to every bike subclass. Combining composition for fare policies with inheritance for bike behaviour provides a flexible foundation for future system extensions.
# Task 4 – Object-Oriented Methodologies

## Objective

The objective of this task is to apply and compare two object-oriented development methodologies, Rumbaugh's Object Modelling Technique (OMT) and Jacobson's Object-Oriented Software Engineering (OOSE), to the SmartCycle bike-return scenario. The task focuses on understanding object relationships, system behaviour, user interactions and how each methodology handles changing requirements.

## Work Completed

### 1. Rumbaugh's OMT – Object Model First
- Applied OMT by identifying the important objects, their attributes, relationships and constraints involved in the bike-return process.
- Identified five important objects: Rider, Trip, Bike, DockStation and StationAvailability.
- Defined the responsibilities and attributes of each object.
- Established the constraint that a station can accept a bike only when it is operational and has at least one available slot.
- Explained that a full station must reject the docking request and the trip must remain active until a valid return is completed.

### 2. OMT Dynamic Model
- Analysed the sequence of events when a rider attempts to return a bike to a full station.
- Described how the system checks station capacity and rejects the return when no slots are available.
- Included the process of searching for nearby stations with available slots.
- Explained how the mobile application displays alternative stations and directions.
- Described how the trip is completed and the fare is calculated only after successful docking.
- Represented the process using a state transition flow from Active Trip to Return Requested, Full Station, Alternative Station Selected, Docking and Completed.

### 3. Jacobson's OOSE – Use-Case Driven
- Applied OOSE by identifying actors and use cases before defining the supporting objects.
- Identified the Rider as the primary actor and dock hardware/vendor service and station operator as supporting actors.
- Classified the system elements into boundary, controller and entity objects.
- Identified `ReturnBikeScreen` and `DockGateway` as boundary objects.
- Identified `ReturnBikeController` as the controller responsible for coordinating the return process.
- Identified Trip, Bike, DockStation and StationAvailability as entity objects.

### 4. OOSE Use-Case Description
- Prepared a detailed use-case description for the Return Bike functionality.
- Defined the primary actor, preconditions, trigger, main flow, alternative flow and postconditions.
- Described the normal return process when a station has an available slot.
- Included the alternative flow when the station is full, where the controller searches for nearby alternatives and the trip remains active.
- Established that the trip and station records are updated only after successful docking.

### 5. Comparison of OMT and OOSE
- Compared both methodologies based on clarity, completeness, non-technical understanding and suitability.
- Identified OMT as more effective for representing object structures, relationships, constraints and state changes.
- Identified OOSE as more effective for explaining user goals and step-by-step interactions.
- Observed that OMT provides a strong domain model, while OOSE provides clearer use-case-to-design traceability.

### 6. Geofenced Parking Change Test
- Evaluated how both methodologies would respond to a new requirement allowing riders to return bikes at approved geofenced parking locations outside stations.
- For OMT, identified changes to the object model, dynamic model and return constraints.
- For OOSE, identified changes to the Return Bike use case, ReturnBikeController and entity responsibilities.
- Compared the artefacts that would need modification under both approaches.

### 7. When to Choose Each Methodology
- Recommended OMT when the system has complex object relationships, multiple object states and substantial data constraints.
- Recommended OOSE when user goals and workflows are the main drivers of requirements.
- Explained that Booch's method places greater emphasis on iterative object-oriented design, architecture and detailed design notation.
- Noted that the Unified Approach combines use cases, object modelling and iterative development.

## Key Design Decisions
- OMT is useful for establishing the domain structure, object relationships and system constraints.
- OOSE is useful for capturing user requirements and translating them into clear interactions.
- A full station must not accept a docking command.
- A trip must remain active until a valid bike return is confirmed.
- Geofenced parking must be treated as an approved alternative return location with appropriate validation.

## Outcome

Task 4 demonstrates how OMT and OOSE can be applied to the same SmartCycle scenario from different perspectives. OMT provides a strong understanding of the system's object structure and state transitions, while OOSE explains the rider-facing workflow and responsibilities of the supporting objects. Combining use-case modelling with object and state models provides a clearer foundation for designing reliable bike-return functionality.
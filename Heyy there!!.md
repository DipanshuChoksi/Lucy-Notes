# System Design Approaches for Scalable Systems

## Executive Summary

* System design translates customer needs into product requirements, then into engineering solutions.
* A "system" can be an end-to-end application, a microservice, a library, or even embedded hardware.
* System design can involve high-level architecture, logical design (business logic, data structures), or physical design (storage, hardware, I/O).
* In interviews, it's often best to limit scope and excel at one aspect rather than superficially cover all three.
* Two primary approaches to system design are presented: Spiral and Incremental MVP.
* **Spiral Approach:** Start with a core component and iteratively build outwards, assuming high confidence in early decisions. Best for predictable problems or when experience dictates a clear optimal solution.
* **Incremental MVP Approach:** Begin with a minimal, day-zero architecture and gradually add features/scale to handle increasing user load or complexity. Represented by non-concentric ellipses, reflecting evolving system shape.
* The Incremental MVP approach is suitable when the solution is less clear or when starting from scratch with evolving requirements.
* **Key Pointer 1: Restrict Scope:** System design is infinitely buildable; scope must be defined based on constraints (time, resources) to deliver effectively.
* **Key Pointer 2: Seek Clarifications:** System design problems are inherently ambiguous; ask questions about requirements, evolution, and acceptable trade-offs (e.g., downtime).
* **Key Pointer 3: Ask Critical Questions:** Challenge design decisions (e.g., protocol choices, real-time vs. asynchronous needs) to demonstrate deep thinking and independent problem-solving.
* **Overarching Strategy: Divide and Conquer:** Break down complex problems into manageable sub-problems, solve them optimally, and integrate the solutions. This applies to both Spiral and Incremental approaches.
* A cohort-based system design course is mentioned, emphasizing collaborative learning, justification of trade-offs (e.g., why SQL over NoSQL, specific queues), and covering topics from basic indicators to distributed systems and advanced algorithms.
* The course outline includes designing online/offline indicators, Medium, databases (logging, scaling), load balancers (with code), social networks, storage engines, high-throughput systems, information retrieval, message brokers (SQS), distributed task schedulers, and algorithms.
* A specific example of designing and scaling Instagram notifications is cited as a deep dive.

## Detailed Notes

### Introduction to System Design

* System design is the process of translating customer requirements (e.g., live class solution, real-time interaction, data upload) into a technical solution.
* This involves a flow from customer need -> product/business requirements -> product team -> engineering team.
* The core of system design is solving a business or product problem statement.

### What Constitutes a "System"

A "system" can refer to various engineering constructs:

* **End-to-End Application:** A full-stack application with a front-end and back-end for end-users.
* **Microservice:** A service designed for other engineering teams, not necessarily for external users. This is a pure engineering solution.
* **Library:** A reusable piece of code that simplifies common tasks for other developers (e.g., a web framework for HTTP requests).
* **Physical Hardware/Embedded System:** A tangible product that is shipped to customers, with product requirements dictating hardware design.

### Aspects of System Design

When asked to "design a system," one or more of these aspects might be involved:

* **High-Level Architecture Diagram:** A macro, bird's-eye view showing how microservices interact, data flow, and persistence at a high level.
* **Logical Design:** Deeper dives into business logic, algorithms, core data structures, storage techniques, and persistent algorithms. This goes beyond the high-level view.
* **Physical Design:** Focus on the actual storage, I/O, hardware specifics (instance types, GPUs, processors), capacity planning, backup/restore strategies, and data pipeline structuring.
* **Context Matters:** The required depth depends on the scenario (work vs. interview). In interviews, limiting scope and executing well on one aspect is often advised.

### Two Approaches to System Design

The speaker outlines two personal approaches used over 10 years:

#### 1. Spiral Approach

* **Concept:** Start with the core of the system and iteratively build outwards, like a spiral.
* **Example Workflow:**
  1. Decide on storage (e.g., a particular database).
  2. Add API servers to support the database.
  3. Introduce another service (e.g., payment service with its own gateway).
  4. Add a retry mechanism for failed payments.
* **When to Use:**
  * When highly confident in the decisions being made.
  * When experienced enough or the problem is simple enough for crisp, optimal decisions.
  * For predictable system designs where evolution is straightforward.

#### 2. Incremental MVP Approach

* **Concept:** Start with an extremely simple, day-zero architecture and gradually add features or scale components to handle increasing load or complexity.
* **Analogy:** Represented by non-concentric circles or ellipses, signifying that the system's evolution may deviate from initial expectations due to scale or changing requirements.
* **Example Workflow:**
  1. **Day Zero:** Single user, single API server, single database.
  2. **Increased Users:** Add a load balancer to handle multiple API server requests.
  3. **Database Choking:** Add a read replica to the database.
  4. **Synchronous Bottlenecks:** Introduce a message broker to handle asynchronous tasks.
* **When to Use:**
  * When the solution is not immediately obvious or the problem is complex.
  * Start with a minimal viable product (MVP) and scale individual components.
  * Break down into services as needed during the scaling process.
* **Choosing Between Approaches:**
  * If the solution is well-understood, use Spiral.
  * If the solution is less certain, start with an MVP and scale incrementally.

### Three Key Pointers for System Design

1. **Restrict Scope:**
   * Systems are infinitely buildable; scope must be defined by constraints (time for delivery, interview limitations).
   * Focus on designing and implementing a specific, well-defined part exceptionally well within the given constraints.
2. **Seek Clarifications:**
   * System design problems are inherently ambiguous.
   * Ask clarifying questions about requirements, potential changes, acceptable downtime, and specific scenarios (e.g., "What happens if service A breaks?").
   * This helps design a more optimal and robust system.
3. **Ask Critical Questions:**
   * Challenge underlying design decisions.
   * Examples: "Why HTTP over gRPC?", "Does this truly need to be real-time? Can it be asynchronous?", "Why WebSockets?".
   * Such questions demonstrate critical thinking, independent thought, and a deep understanding beyond surface-level solutions. This impresses interviewers and seniors.

### Overarching Strategy: Divide and Conquer

* This fundamental strategy underlies both Spiral and Incremental approaches.
* Break down a large, complex system into smaller, manageable sub-problems.
* Solve each sub-problem optimally.
* Combine the solutions to the sub-problems to solve the overall system design.

### Collaborative System Design Course Mention

* A cohort-based course is described as a collaborative environment where participants pitch ideas and evolve solutions together.
* Emphasis on justifying design decisions (e.g., choice of queue, SQL vs. NoSQL, throughput, scalability).
* Covers topics:
  * Week 1: Online/offline indicator, designing Medium.
  * Week 2: Databases, logging, scaling through databases.
  * Week 3: Distributed systems, load balancers (with toy code example, TCP connection management).
  * Week 4: Social networks.
  * Week 5: Storage engines intuition.
  * Week 6: High-throughput systems.
  * Week 7: Information retrieval systems, message brokers (SQS), distributed task schedulers.
  * Week 8: Advanced algorithms powering systems.
* An example video of designing and scaling Instagram notifications is provided.

## Key Engineering Insights

* **Ambiguity is the Norm:** System design problems are rarely fully specified. Embrace ambiguity as an opportunity to demonstrate problem-solving and critical thinking through clarifying questions and challenging assumptions.
* **Trade-offs are Inherent:** Every design decision involves trade-offs. The value lies not just in selecting a technology but in understanding *why* it's chosen over alternatives, considering factors like performance, cost, complexity, and maintainability.
* **The "Why" is Crucial:** Simply stating "we'll use Kafka" or "we'll use a NoSQL database" is insufficient. The justification for these choices, especially in a collaborative or interview setting, reveals deeper understanding and engineering maturity.
* **Scope Management is a Core Skill:** The ability to define boundaries, prioritize features, and deliver within constraints is as critical as technical design prowess. Over-scoping leads to failure.
* **Iterative Evolution vs. Confident Construction:** Recognize that different problem types lend themselves to different design methodologies. The Spiral approach is for when you "know," and Incremental is for when you "discover" through building.
* **Thinking Beyond the Obvious:** Asking "why" and challenging defaults (e.g., protocol choice, synchronous vs. asynchronous) is a hallmark of experienced engineers who foresee potential issues and optimization opportunities.
* **"Divide and Conquer" is Foundational:** This classic algorithmic and problem-solving principle is universally applicable to system design. Decomposing complex systems into smaller, manageable, and individually optimizable components is key to success.
* **Customer Needs Drive Technology:** System design is ultimately about solving a business or user problem. The technical solution should always be anchored to these underlying requirements.

## Actionable Takeaways

* **Practice Scoping:** When working on a new feature or system, explicitly define its boundaries and list what is *out* of scope for the initial delivery.
* **Develop a Clarification Checklist:** Before diving into designing a new system, create a mental or written checklist of questions to ask stakeholders (e.g., What are the peak load expectations? What is the acceptable latency? What are the failure tolerance requirements? Will this system evolve significantly?).
* **Challenge Your Own Assumptions:** When making a technical decision (e.g., choosing a database, a messaging queue), actively try to argue against your choice. What are its weaknesses? What are the strengths of alternatives?
* **Experiment with Both Approaches:** On personal projects or small internal tools, consciously try both the Spiral and Incremental MVP approaches. Note which feels more natural or effective for different types of problems.
* **Deconstruct Existing Systems:** Take a system you use daily (e.g., a social media feed, a chat application) and try to sketch its high-level architecture. Then, try to apply the "Divide and Conquer" principle to break it down into logical components and consider how each might be scaled.
* **Justify Your Tech Choices:** In code reviews or design discussions, practice articulating *why* a particular library, framework, or architectural pattern was chosen, comparing it to at least one alternative.
* **Seek Deeper Understanding of Protocols:** Investigate the differences and use cases for common communication protocols like HTTP/2, gRPC, and WebSockets. Understand when one is significantly more advantageous than another.
* **Build a Toy Load Balancer:** As suggested by the course material, attempt to build a basic load balancer (even in a simulation) to understand TCP connection management and request distribution.

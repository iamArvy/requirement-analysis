# Requirement Analysis

## What is Requirement Analysis?

Requirement Analysis is the process of gathering, understanding, documenting, and validating the needs and expectations of stakeholders for a software system. It is a crucial step in the Software Development Life Cycle (SDLC) because it ensures that the final product aligns with the actual requirements of its users and business goals.

During this phase, project teams work closely with stakeholders such as clients, end-users, and domain experts to capture both **functional requirements** (what the system should do) and **non-functional requirements** (system performance, security, scalability, usability, etc.). These requirements are then analyzed, prioritized, and documented in a clear and structured format, often resulting in artifacts like Software Requirement Specification (SRS) documents, user stories, or use cases.

### Importance of Requirement Analysis in SDLC
1. **Prevents Misunderstanding**: By clearly defining requirements early, teams reduce the risk of building a product that does not meet user needs.
2. **Saves Time and Cost**: Errors discovered later in development are more expensive to fix. Requirement analysis helps catch potential issues early.
3. **Sets the Foundation**: It provides a solid base for design, development, and testing activities, ensuring alignment across all phases of the project.
4. **Improves Communication**: Acts as a bridge between stakeholders and developers, ensuring everyone has a shared understanding of the project scope.
5. **Facilitates Quality Assurance**: Well-defined requirements allow testers to create accurate test cases, ensuring the final product meets expectations.

In summary, Requirement Analysis is a critical step that directly impacts the success of software projects. Without it, projects are prone to scope creep, misaligned expectations, and higher chances of failure.

## Why is Requirement Analysis Important?

Requirement Analysis plays a vital role in the Software Development Life Cycle (SDLC) because it ensures that the system being developed truly aligns with business goals and user needs. Skipping or rushing through this phase often leads to costly mistakes and failed projects. Below are some key reasons why Requirement Analysis is critical:

1. **Prevents Miscommunication and Misalignment**  
   Clear and well-documented requirements act as a common reference point for all stakeholders (developers, testers, clients, and end-users). This helps reduce misunderstandings and ensures everyone is aligned on what the system should achieve.

2. **Reduces Cost and Time Overruns**  
   Detecting and fixing errors in later stages of development is significantly more expensive than addressing them during the requirement phase. Proper analysis minimizes rework, avoids scope creep, and keeps the project within budget and deadlines.

3. **Provides a Strong Foundation for Design and Testing**  
   Requirements serve as the blueprint for system design and the basis for writing test cases. Without well-defined requirements, creating a reliable design or conducting effective testing becomes nearly impossible, impacting the quality of the final product.

4. **Ensures User Satisfaction and Project Success**  
   By deeply understanding user needs, requirement analysis helps deliver software that solves real problems and meets expectations, leading to higher user satisfaction and project success.

## Key Activities in Requirement Analysis

Requirement Analysis involves several structured activities that help ensure software requirements are well-understood, documented, and validated before moving into design and development. The five key activities include:

- **Requirement Gathering**  
  Collecting information from stakeholders, users, and other relevant sources to understand their needs and expectations. This step lays the foundation for the entire analysis process.

- **Requirement Elicitation**  
  Engaging with stakeholders through interviews, surveys, workshops, brainstorming sessions, and observations to uncover explicit and hidden requirements. This goes beyond gathering to actively discovering what users truly need.

- **Requirement Documentation**  
  Recording the gathered and elicited requirements in a clear, structured format. Common outputs include Software Requirement Specification (SRS) documents, user stories, and use cases that serve as reference points throughout the project.

- **Requirement Analysis and Modeling**  
  Examining the documented requirements for feasibility, consistency, and completeness. This may involve creating models such as data flow diagrams, entity-relationship diagrams, or UML diagrams to visualize and better understand the system.

- **Requirement Validation**  
  Reviewing and confirming the requirements with stakeholders to ensure accuracy, clarity, and alignment with business objectives. This step ensures that the documented requirements truly reflect stakeholder needs and are ready for implementation.
## Types of Requirements

In software development, requirements are generally divided into two categories: **Functional Requirements** and **Non-functional Requirements**. Both play a critical role in ensuring that the system meets stakeholder expectations and performs reliably.

### Functional Requirements

Functional requirements describe **what the system should do**. They define the core operations, features, and interactions that allow users to accomplish specific tasks. For a booking management system, functional requirements ensure that both hotel managers and customers can effectively interact with the platform.

**Examples for the Booking Management Project:**
- Hotel managers can **list and update hotel details** (e.g., room availability, pricing, amenities).
- Customers can **search for hotels** by location, date, price, or rating using the search service powered by Elasticsearch.
- Customers can **book a hotel** and receive instant confirmation via the booking service.
- The system integrates with **payment services** to handle secure transactions.
- Customers and managers can **view booking history** (recent bookings fetched from Redis and archived ones from Cassandra).
- Notifications are sent to hotel managers when a new booking is made and to customers when bookings or offers are updated.

---

### Non-functional Requirements

Non-functional requirements define **how the system should perform** rather than what it should do. They focus on qualities like performance, scalability, security, and reliability, which are crucial for applications with high traffic like Airbnb, Booking.com, or OYO.

**Examples for the Booking Management Project:**
- **Performance:** The system must handle thousands of concurrent requests without significant delays. Redis caching and CDN ensure fast content delivery.
- **Scalability:** The platform should support millions of users by distributing services via microservice architecture and scaling horizontally with load balancers.
- **Reliability:** The database must use a **master-slave replication** model to ensure data consistency and availability even during failures.
- **Security:** All customer data and payment transactions must be encrypted and compliant with industry standards (e.g., PCI DSS for payments).
- **Availability:** The system should provide **24/7 uptime**, with failover mechanisms to minimize downtime.
- **Usability:** Both customers and hotel managers must have an intuitive and user-friendly interface for smooth interactions across web and mobile apps.

---

In summary, **Functional Requirements** ensure that the system provides the right features, while **Non-functional Requirements** guarantee that these features work effectively, securely, and at scale for a seamless booking experience.

## Use Case Diagrams

A **Use Case Diagram** is a visual representation of the interactions between users (called *actors*) and the system. It captures the functional requirements by showing what actions different types of users can perform. Use case diagrams are especially useful during Requirement Analysis because they provide a clear, high-level overview of the system’s functionality and help ensure alignment between stakeholders and developers.

### Benefits of Use Case Diagrams
- **Clarity:** Simplifies complex system interactions into easy-to-understand visuals.
- **Stakeholder Communication:** Bridges the gap between technical and non-technical stakeholders.
- **Scope Definition:** Clearly outlines what the system should and should not do.
- **Foundation for Design & Testing:** Serves as a basis for creating detailed use cases, workflows, and test cases.

### Use Case Diagram for the Booking Management System

The booking system has two main actors:
- **Customer**: Can search hotels, make bookings, view booking history, and make payments.
- **Hotel Manager**: Can list hotels, update hotel details, and view bookings.
- **Payment Service** (external system): Handles secure payment transactions.

#### Diagram:
![Booking Management Use Case Diagram](alx-booking-uc.png)

## Acceptance Criteria

**Acceptance Criteria** are predefined conditions or requirements that a software feature must meet in order to be accepted by stakeholders, testers, or end-users. They play an essential role in Requirement Analysis by making requirements testable, measurable, and unambiguous.

### Importance of Acceptance Criteria
- **Clarity of Scope:** Clearly defines what is “done” for a particular feature, avoiding misunderstandings between stakeholders and developers.  
- **Quality Assurance:** Provides a basis for creating test cases, ensuring the delivered feature behaves as expected.  
- **Stakeholder Alignment:** Ensures both business and technical teams agree on what success looks like.  
- **Reduced Rework:** Minimizes the risk of building the wrong functionality by setting measurable goals upfront.  

### Example: Checkout Feature in the Booking Management System

**Feature:** Checkout (Customer completes booking and payment for a hotel room)

**Acceptance Criteria:**
1. Customer must be able to view selected booking details (hotel name, room type, dates, and total cost) before confirming payment.  
2. The system must integrate with the Payment Service to securely process the transaction.  
3. If the payment is successful, the system must generate a booking confirmation and send a notification to both the customer and the hotel manager.  
4. If the payment fails, the customer should see an appropriate error message and be able to retry payment.  
5. Booking records must be stored in the booking database and reflected in the customer’s booking history.  
6. The system must not allow checkout if required fields (e.g., payment method, billing details) are missing.  

---

In summary, Acceptance Criteria act as a contract between stakeholders and developers, ensuring that features like **Checkout** in a booking system are implemented correctly, tested thoroughly, and meet the intended business objectives.

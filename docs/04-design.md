
# SmartIT – System Design

**Project:** SmartIT  
**Author:** Zoher Khamaisa  
**Version:** 1.0

## 1. Introduction

This document describes the proposed software architecture,
system components, design decisions, design patterns,
UML diagrams, and user interface design of SmartIT.

The design is based on the project scope and software
requirements defined in the previous documentation.

## 2. System Architecture

SmartIT will use a layered client-server architecture
implemented as a modular monolithic web application.

The architecture separates the presentation layer,
business logic layer, and data access layer.

An external AI service will provide optional incident
classification and troubleshooting recommendations.

### Architecture Layers

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation Layer | React | User interface and interaction. |
| Application Layer | Node.js and Express | Request handling and application workflows. |
| Business Logic Layer | JavaScript Services | Ticket management, authorization, and business rules. |
| Data Access Layer | Repository Classes | Database operations and persistence abstraction. |
| Database Layer | PostgreSQL | Persistent storage of system information. |
| External AI Service | AI API | Incident classification and troubleshooting suggestions. |

### Communication

- The frontend communicates with the backend through REST APIs.
- The backend validates authentication and authorization.
- Business services enforce application rules.
- Repository classes communicate with PostgreSQL.
- The backend communicates with the external AI service.
- The frontend does not directly access the database or AI API.

## 3. System Components and Responsibilities

### 3.1 User Interface

- Display role-specific dashboards.
- Provide ticket creation and management forms.
- Display ticket status and AI recommendations.
- Communicate with the backend API.

### 3.2 Authentication and Authorization Module

- Authenticate registered users.
- Enforce role-based access control.
- Prevent unauthorized access to protected resources.
- Reject login attempts by deactivated accounts.

### 3.3 Ticket Management Module

- Create and retrieve support tickets.
- Manage ticket assignments.
- Validate ticket status transitions.
- Store incident classifications and resolution notes.
- Enforce ticket ownership and access rules.

### 3.4 AI Assistant Module

- Prepare sanitized incident descriptions.
- Communicate with the external AI provider.
- Validate AI response structure.
- Generate category and priority suggestions.
- Provide initial troubleshooting recommendations.
- Handle AI service failures.
- Preserve manual support workflows.

AI outputs are advisory and require human review.
The module cannot execute administrative commands.

### 3.5 User Management Module

- Create and deactivate user accounts.
- Assign user roles.
- Manage user availability.

### 3.6 Dashboard Module

- Calculate ticket counts.
- Display tickets by status.
- Display assigned and unassigned tickets.

### 3.7 Audit and History Module

- Record ticket assignment changes.
- Record ticket status changes.
- Store timestamps and responsible users.
- Provide ticket history to authorized users.

### 3.8 Data Access Module

- Provide database access through repository classes.
- Store and retrieve application entities.
- Reduce dependencies between business logic and persistence.

## 4. Design Pattern

### Repository Pattern

The Repository Pattern separates business logic from
database access by introducing dedicated repository classes.

For example, TicketService communicates with
TicketRepository instead of executing SQL statements
directly.

Proposed repositories:

- UserRepository
- TicketRepository
- TicketHistoryRepository
- AIRecommendationRepository

### Justification

The Repository Pattern was selected because it:

- Improves separation of concerns.
- Reduces coupling between business logic and database operations.
- Supports unit testing with mock repositories.
- Centralizes persistence-related operations.
- Improves code maintainability.

The main disadvantage is additional abstraction and
implementation effort. However, the pattern is appropriate
for SmartIT because several system components share
persistent data and require consistent database access.

## 5. Alternative Design Comparison

The central system workflow is support ticket creation
with AI-assisted classification.

Two alternative designs were considered.

### Alternative A – Synchronous AI Classification

The backend sends the incident description to the
AI service and waits for classification before
completing the ticket creation request.

Advantages:

- Simple control flow.
- Immediate classification results.
- Limited background processing requirements.

Disadvantages:

- Ticket creation depends on AI availability.
- Increased request latency.
- External service failures may interrupt the workflow.

### Alternative B – Asynchronous AI Classification

The backend creates and stores the ticket first.
The AI classification request is processed separately
after successful ticket creation.

A persistent database-backed job records pending
classification requests.

If the AI service fails, the ticket remains accessible
and can be classified manually.

Advantages:

- Ticket creation remains independent of AI availability.
- Faster confirmation of ticket submission.
- Better fault isolation.
- Supports manual classification.

Disadvantages:

- Requires background job processing.
- Requires additional processing status management.
- AI suggestions may not be immediately available.

### Comparison

| Criterion | Synchronous | Asynchronous |
|---|---|---|
| Implementation Complexity | Low | Medium |
| Ticket Submission Speed | Dependent on AI | Independent of AI |
| AI Failure Handling | More difficult | Better isolation |
| Immediate Suggestions | Yes, when available | Not guaranteed |
| Core System Reliability | Lower | Higher |
| MVP Suitability | Moderate | High |

### Selected Alternative

Alternative B – Asynchronous AI Classification was selected.

This approach satisfies US-02, US-03, BR-08, and NFR-04
by ensuring that AI service failure does not prevent
employees from creating support tickets.

For the MVP, a lightweight background worker and a
database-backed job mechanism will be used instead
of introducing a separate distributed message broker.

Ticket creation and creation of the pending job will
occur within a single database transaction.

The worker will use bounded retries and record
processing failures. Authorized users will retain
the ability to classify tickets manually.

## 6. Data Model

The main proposed entities are:

| Entity | Responsibility |
|---|---|
| User | Represents an authenticated system user, including role and account status. |
| Ticket | Represents an IT support request. |
| TicketHistory | Records ticket assignment and status changes. |
| AIRecommendation | Stores AI-generated classification and troubleshooting suggestions. |
| AIJob | Tracks pending and completed AI processing requests. |

### Main Relationships

- One employee can create multiple tickets.
- Each ticket is created by one employee.
- A technician can be assigned multiple tickets.
- A ticket may be unassigned or assigned to one technician.
- A ticket can contain multiple history records.
- A ticket can contain multiple AI recommendations.
- A ticket can have multiple AI processing jobs.

User roles are represented by an enumeration:
Employee, Technician, and Administrator.

## 7. Security and Error Handling

The proposed system will implement:

- Secure password hashing.
- Authentication and role-based authorization.
- Server-side input validation.
- Ticket ownership validation.
- Environment-based secret management.
- Sanitization of data sent to external AI services.
- AI response validation and error handling.
- Manual classification when the AI service is unavailable.
- Logging of authorized ticket changes.

## 8. UML Diagrams

### 8.1 Use Case Diagram

The Use Case Diagram illustrates the system actors
and their interactions with SmartIT.

[View Use Case Diagram](diagrams/use-case.png)

### 8.2 Class Diagram

The Class Diagram illustrates the main system classes,
attributes, operations, and relationships.

[View Class Diagram](diagrams/class-diagram.png)

### 8.3 Sequence Diagram

The Sequence Diagram illustrates the central use case:
support ticket submission and asynchronous AI classification.

[View Sequence Diagram](diagrams/sequence-diagram.png)

## 9. User Interface Design

The main interface will be a role-based dashboard.

The employee dashboard will provide:

- A Create Ticket action.
- A list of submitted tickets.
- Ticket status and priority information.
- Navigation to ticket details.

Technicians and administrators will have additional
role-specific functionality.

[View Main Screen Sketch](ui-sketch.png)

## 10. Distribution of Decisions and Tasks

SmartIT is an approved individual academic project.

| Team Member | Responsibilities |
|---|---|
| Zoher Khamaisa | Project planning and scope definition. |
| Zoher Khamaisa | Requirements engineering and acceptance criteria. |
| Zoher Khamaisa | Product backlog management. |
| Zoher Khamaisa | Architecture and design decisions. |
| Zoher Khamaisa | UML diagrams and user interface design. |
| Zoher Khamaisa | AI output verification and documentation. |
| Zoher Khamaisa | Final review and submission. |

All project decisions and deliverables are the
responsibility of the project author.

## 11. Conclusion

The proposed SmartIT design provides a modular and
maintainable foundation for the planned MVP.

The layered architecture, Repository Pattern, and
asynchronous AI classification approach support
the system's requirements while keeping the essential
ticket management workflow independent of external
AI service availability.

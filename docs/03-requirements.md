
# SmartIT – Software Requirements

**Project:** SmartIT  
**Author:** Zoher Khamaisa  
**Version:** 1.0  

## 1. Introduction

This document defines the functional and non-functional requirements of SmartIT, an AI-assisted IT help desk system.

The requirements describe the expected system behavior, user interactions, acceptance criteria, and the central use case.

## 2. System Actors

| Actor | Description |
|---|---|
| Employee | Reports technical issues and tracks support requests. |
| IT Technician | Manages assigned tickets and resolves technical issues. |
| Administrator | Manages users, assignments, and support operations. |
| AI Service | Provides incident classification and troubleshooting suggestions. |

## 3. User Stories and Acceptance Criteria

### US-01 – User Authentication

**Priority:** High

As a registered user, I want to log in securely, so that I can access the features associated with my role.

**Acceptance Criteria:**

- Given valid credentials, when the user logs in, then the system grants access to the appropriate dashboard.
- Given invalid credentials, when the user attempts to log in, then the system rejects the request and displays an error.
- Users cannot access features outside their assigned permissions.

### US-02 – Create Support Ticket

**Priority:** High  
**Central User Story**

As an employee, I want to submit a support ticket, so that the IT department can assist me with a technical issue.

**Acceptance Criteria:**

- The employee can enter a ticket title and problem description.
- The system validates all required fields.
- A successfully submitted ticket receives a unique identifier.
- The ticket is stored with an initial status of Open.
- The system displays a submission confirmation.
- Ticket creation succeeds even if the AI service is unavailable.

### US-03 – AI-Assisted Ticket Classification

**Priority:** High

As an IT technician, I want the system to suggest a category and priority for incoming tickets, so that I can evaluate and organize incidents more efficiently.

**Acceptance Criteria:**

- The AI service receives only the relevant sanitized incident description.
- The system displays a suggested category and priority.
- An authorized user can accept or modify the suggestions.
- If the AI service fails, manual classification remains available.

### US-04 – AI Troubleshooting Recommendations

**Priority:** High

As an IT technician, I want to receive AI-generated troubleshooting suggestions, so that I can identify possible solutions more efficiently.

**Acceptance Criteria:**

- The system generates recommendations based on the incident description.
- Recommendations are clearly identified as AI-generated.
- The technician can review and evaluate the recommendations.
- The AI service does not execute commands or modify infrastructure.
- If recommendations are unavailable, manual troubleshooting remains possible.

### US-05 – Assign Support Ticket

**Priority:** High

As an administrator, I want to assign tickets to available IT technicians, so that each incident has a responsible person.

**Acceptance Criteria:**

- The administrator can select an active technician.
- The system stores the assigned technician.
- The assigned ticket appears on the technician's dashboard.
- Unauthorized users cannot assign tickets.

### US-06 – View Assigned Tickets

**Priority:** High

As an IT technician, I want to view my assigned tickets, so that I can manage my workload.

**Acceptance Criteria:**

- The system displays tickets assigned to the authenticated technician.
- Each ticket displays its identifier, title, priority, and status.
- The technician can open a ticket to view its details.

### US-07 – Update Ticket Status

**Priority:** High

As an IT technician, I want to update ticket statuses, so that users and administrators can monitor the progress of an incident.

**Acceptance Criteria:**

- The assigned technician can update the ticket status.
- Supported statuses are Open, In Progress, Resolved, and Closed.
- Every successful status change is saved.
- Invalid status transitions are rejected.
- The employee can view the updated status.

### US-08 – Track Ticket Progress

**Priority:** High

As an employee, I want to view my submitted tickets, so that I can monitor their progress.

**Acceptance Criteria:**

- Employees can view their own tickets.
- Each ticket displays its current status and relevant updates.
- Employees cannot access tickets submitted by other users.

### US-09 – Document Ticket Resolution

**Priority:** Medium

As an IT technician, I want to document the solution to a technical issue, so that the organization can maintain a record of resolved incidents.

**Acceptance Criteria:**

- The technician can enter resolution notes.
- Resolution notes are saved with the relevant ticket.
- A ticket cannot be marked as Resolved without resolution notes.
- The employee can view the resolution summary for their ticket.

### US-10 – Manage Users

**Priority:** Medium

As an administrator, I want to manage user accounts and roles, so that system access remains controlled.

**Acceptance Criteria:**

- The administrator can create and deactivate user accounts.
- The administrator can assign Employee, Technician, or Administrator roles.
- Deactivated users cannot log in.
- Non-administrators cannot manage user accounts.

### US-11 – View Administration Dashboard

**Priority:** Medium

As an administrator, I want to view a support operations dashboard, so that I can monitor the organization's technical support workload.

**Acceptance Criteria:**

- The dashboard displays the total number of tickets.
- The dashboard displays ticket counts by status.
- The dashboard displays assigned and unassigned tickets.
- Dashboard information reflects the persisted ticket data.
- The dashboard is accessible only to administrators.

### US-12 – View Ticket History

**Priority:** Medium

As an authorized support user, I want to view the history of a ticket, so that I can understand its previous assignments, updates, and resolution.

**Acceptance Criteria:**

- The system records assignment and status changes.
- Each history entry includes a timestamp and responsible user.
- Technicians can view the history of tickets assigned to them.
- Administrators can view the history of all tickets.
- Unauthorized users cannot access ticket history.

## 4. Central Use Case

### UC-01 – Submit Support Ticket

| Attribute | Description |
|---|---|
| Use Case ID | UC-01 |
| Name | Submit Support Ticket |
| Primary Actor | Employee |
| Supporting Actor | AI Service |
| Related User Stories | US-02 and US-03 |
| Trigger | The employee encounters a technical issue. |
| Precondition | The employee is authenticated. |
| Postcondition | A support ticket is stored and available for further handling. |

### Main Success Flow

1. The employee logs in to SmartIT.
2. The employee selects Create Ticket.
3. The system displays the ticket creation form.
4. The employee enters a title and problem description.
5. The employee submits the form.
6. The system validates the required fields.
7. The system creates and stores the ticket with a unique identifier and Open status.
8. The system confirms successful ticket creation.
9. The system submits a sanitized incident description to the AI service.
10. The AI service returns category and priority suggestions.
11. The system stores the AI suggestions separately from confirmed classifications.
12. An authorized support user reviews and confirms or modifies the suggestions.

### Alternative Flow – AI Service Unavailable

At step 9 or 10:

1. The AI service fails or does not return a valid response.
2. The system records the classification request as unsuccessful.
3. The ticket remains stored with Open status.
4. The system allows an authorized user to classify and prioritize the ticket manually.
5. The ticket continues through the normal support workflow.

## 5. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | The system shall enforce role-based authorization for protected operations. |
| NFR-02 | Security | Passwords shall be stored using secure password hashing. |
| NFR-03 | Performance | Standard non-AI requests shall respond within two seconds under a predefined test workload of 10 concurrent users. |
| NFR-04 | Availability | Core ticket management shall remain functional when the AI service is unavailable. |
| NFR-05 | Usability | At least 90% of test users shall complete ticket submission within two minutes. |
| NFR-06 | Privacy | Sensitive information shall be excluded from external AI requests. |
| NFR-07 | Maintainability | The system shall separate presentation, business logic, and data access responsibilities. |
| NFR-08 | Auditability | Ticket assignment and status changes shall be recorded with timestamps and responsible users. |

## 6. Business Rules

- BR-01: Employees can access only their own tickets.
- BR-02: Administrators can assign and reassign tickets.
- BR-03: Technicians can update tickets assigned to them.
- BR-04: New tickets must have an Open status.
- BR-05: Valid status transitions are:
  - Open to In Progress.
  - In Progress to Resolved.
  - Resolved to Closed.
  - Resolved to In Progress, if additional work is required.
- BR-06: AI suggestions require human review.
- BR-07: Closing a ticket requires a documented resolution.
- BR-08: AI service failure must not prevent ticket submission.

## 7. Product Backlog

The product backlog will be managed using GitHub Projects.

Each backlog item will include a descriptive title and priority.

Priority levels:

- High: Essential MVP functionality.
- Medium: Additional functionality included in the MVP.
- Low: Optional or deferred functionality.

**Backlog Link:** [SmartIT – Product Backlog](https://github.com/users/zoherkh6/projects/3/views/1)


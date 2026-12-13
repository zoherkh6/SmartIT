
# SmartIT – Project Proposal and Scope

**Project Name:** SmartIT  
**Full Name:** Intelligent IT Help Desk System  
**Author:** Zoher Khamaisa  
**Project Type:** Individual Project  
**Version:** 1.0  

## 1. Problem and Need

Organizations rely on IT infrastructure to perform their daily operations. Employees frequently encounter technical problems involving software, hardware, network connectivity, and user accounts.

Managing these requests through phone calls, emails, or informal communication can result in delayed responses, lost information, inconsistent prioritization, and increased workload for IT technicians.

There is a need for a centralized system that improves incident reporting, organizes technical support requests, and reduces the time required to identify and resolve common IT problems.

## 2. Proposed Solution

SmartIT is a web-based IT help desk system designed to centralize and simplify technical support operations.

The system enables employees to submit support tickets
and track their status, while IT technicians receive
AI-generated troubleshooting recommendations.


IT technicians can manage assigned tickets, update their progress, and document solutions.

Administrators can manage users, monitor tickets, and oversee support operations.

An integrated AI agent assists with initial incident classification and troubleshooting recommendations. Final technical decisions remain under human supervision.

## 3. Users and Stakeholders

| Stakeholder | Needs and Responsibilities |
|---|---|
| Employee | Report technical issues and track their resolution. |
| IT Technician | Manage tickets, diagnose incidents, and document solutions. |
| System Administrator | Manage users, permissions, and support operations. |
| Organization Management | Improve service efficiency and monitor support performance. |
| System Developer | Maintain functionality, reliability, security, and usability. |

## 4. Existing Solutions and Alternatives

Technical support requests are commonly managed through emails, phone calls, messaging applications, spreadsheets, or dedicated ticket management platforms.

Existing platforms include Jira Service Management, Zendesk, and Freshservice.

These platforms provide structured ticket management and support workflows. However, their complexity or cost may make them less suitable for some small organizations.

SmartIT aims to provide a simplified alternative focused on essential ticket management features and AI-assisted troubleshooting without unnecessary operational complexity.

## 5. Goals, Objectives, and Success Metrics

The main goal of SmartIT is to improve the efficiency and accessibility of IT support operations.

The following targets are defined before evaluation:

| Objective | Success Metric |
|---|---|
| Simplify incident reporting | At least 90% of test users successfully submit a ticket within two minutes. |
| Improve incident classification | At least 80% correct AI classifications across 30 predefined test incidents. |
| Improve ticket visibility | At least 90% of test users successfully locate the status of their tickets. |
| Provide useful AI recommendations | At least 80% of recommendations are rated relevant by a human reviewer. |
| Ensure access control | All predefined unauthorized-access test cases are rejected. |

These targets will be evaluated by the final project milestone using fictional test data and documented test scenarios.

## 6. Minimum Viable Product and Scope

### Included in the MVP

- User authentication and role-based permissions.
- Support ticket creation.
- Ticket categorization and prioritization.
- AI-assisted incident classification and recommendations.
- Ticket assignment to technicians.
- Ticket status management.
- Ticket history and resolution documentation.
- Basic administration dashboard.

### Main Hypothesis

A centralized ticket management system with AI assistance can simplify incident reporting and provide useful initial troubleshooting recommendations.

The hypothesis will be evaluated through predefined usability tasks, classification tests, and human review of AI recommendations.

### Deferred Features

- Mobile application.
- Email and SMS notifications.
- Advanced reporting and analytics.
- Integration with external IT management platforms.
- Extended knowledge base.

### Outside the Product Scope

- Autonomous execution of system administration commands.
- Remote access to employee computers.
- Automatic modification of organizational infrastructure.
- Replacement of human IT technicians.

## 7. Feasibility, Constraints, and Risks

SmartIT is designed as a small-scale web application suitable for individual development.

Proposed technologies:

- Frontend: React.
- Backend: Node.js and Express.
- Database: PostgreSQL.
- Version Control: GitHub.
- AI Integration: External AI API or equivalent service.

| Risk or Constraint | Mitigation |
|---|---|
| Limited development time | Prioritize essential MVP features. |
| Incorrect AI recommendations | Require human review and validation. |
| AI service costs and availability | Limit API usage and support manual workflows. |
| Unauthorized access | Implement authentication and role-based authorization. |
| Sensitive information exposure | Minimize collected data and avoid sending sensitive information to AI services. |
| Limited user adoption | Design a simple interface and conduct usability testing. |

## 8. Business Model and Use of AI

SmartIT is initially intended as an academic proof of concept.

A possible future business model is a subscription-based service for small and medium-sized organizations.

The AI agent assists with:

- Incident classification.
- Suggested ticket priority.
- Initial troubleshooting recommendations.

AI-generated outputs are advisory and require validation. The system will not automatically execute technical commands or modify infrastructure.

AI usage costs will be controlled through request limits. Only fictional or appropriately sanitized information will be used during development and testing.

## 9. Open Questions

- Which AI provider offers the most suitable balance between cost, accuracy, and privacy?
- Which ticket categories are most appropriate for the initial version?
- How should AI-generated recommendations be evaluated?
- Which deployment environment will best support the project?
- What level of reporting is necessary for the first release?
- How many test users will be available for usability evaluation?

# PRD Sections Template

The PRD subagent must generate these sections (in the user's language):

## Required Sections

1. **Product Overview and Objectives**
   - Value proposition, problem solved, target audience, stack with versions

2. **Personas and User Journeys**
   - At minimum: end-user, operator/admin, manager
   - Each with: profile, goals, pain points, journey steps

3. **Functional Requirements by Module**
   - Organized by development phase (MVP, post-validation, revenue phase)
   - Each requirement numbered (RF-X.X)
   - Include: description, acceptance criteria, priority

4. **Non-Functional Requirements**
   - Performance (response times, throughput, concurrent users)
   - Security (auth, encryption, data isolation, OWASP)
   - Scalability (horizontal/vertical, bottlenecks)
   - Availability (uptime target, failover, backup)
   - Observability (logging, metrics, alerting)

5. **State Machines**
   - One per core entity that has lifecycle states
   - All states, transitions, triggers, and guards
   - Include error/timeout transitions
   - Format: table or diagram

6. **REST API Endpoints**
   - Grouped by domain/module
   - Each endpoint: method, path, description, auth required, request body schema, response body schema, error responses
   - Schemas using the project's validation library (e.g., Pydantic v2 BaseModel)

7. **Database Schema**
   - All tables with columns, types, constraints, foreign keys
   - Indices (including composite and partial)
   - Use the project's ORM syntax (e.g., SQLAlchemy 2.0 mapped_column)
   - Multi-tenancy strategy

8. **Error Flows and Fallbacks**
   - Per module: error category, detection, fallback action, recovery
   - Include: network failures, timeout, invalid state, external service down

9. **Business Rules**
   - Numbered, explicit rules
   - Subsection resolving EVERY edge case from brainstorming document
   - Each edge case: scenario, solution, implementation notes

10. **Success Metrics and KPIs**
    - Product metrics, business metrics, infrastructure metrics
    - Targets per metric

11. **Dependencies and External Integrations**
    - All external services, APIs, libraries with versions
    - Configuration details for key integrations

12. **Constraints and Assumptions**
    - Technical constraints, business constraints
    - Assumptions about environment, users, scale

13. **Glossary**
    - Domain-specific terms defined

jobshield-ai/
│
├── docs/
│   ├── requirements.md
│   └── architecture.md
│
├── backend/
├── frontend/
└── README.md


# JobShield AI – System Architecture

## 1. Architecture Overview

JobShield AI follows a client-server architecture.

The frontend communicates with the backend through REST APIs. The backend handles business logic, AI integration, database operations, and security.

## 2. Technology Components

### 2.1 Frontend – React.js
Responsibilities:
- Display user interface.
- Collect job descriptions and URLs.
- Send requests to backend APIs.
- Display risk assessments.
- Display scan history and community reports.

### 2.2 Backend – Java Spring Boot
Responsibilities:
- Handle REST API requests.
- Validate user inputs.
- Apply business logic.
- Perform rule-based detection.
- Communicate with Groq API.
- Manage database operations.
- Handle authentication and authorization.

### 2.3 Database – PostgreSQL
Stores:
- User accounts.
- Job scan records.
- Risk assessment results.
- Community scam reports.

### 2.4 AI Integration – Groq API
Responsibilities:
- Analyze job description context.
- Identify suspicious language patterns.
- Generate understandable explanations.
- Return structured analysis for backend validation.

## 3. Database Connectivity

Spring Boot will communicate with PostgreSQL using:

- Spring Data JPA.
- Hibernate ORM.
- JDBC internally.

## 4. Request Processing Flow

1. User submits job information through React.
2. React sends an HTTP request to Spring Boot.
3. Spring Boot validates the request.
4. Rule-based detection checks known patterns.
5. AI service requests contextual analysis from Groq.
6. Risk engine combines validated evidence.
7. Backend optionally stores the scan.
8. Backend sends the result to React.
9. React displays the risk assessment.

## 5. Security Architecture

- Validate incoming requests.
- Protect API credentials.
- Implement authentication and authorization.
- Restrict access to private user data.
- Validate URLs before retrieving webpages.
- Protect against prompt injection.
- Handle errors securely.

## 6. Future Architecture Enhancements

- Semantic similarity search.
- Embedding-based report matching.
- Docker containerization.
- Cloud deployment.
- Browser extension integration.

---

**End of System Architecture Document**
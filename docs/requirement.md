# JobShield AI - Functional Requirements

1. Project Overview
2. User Authentication
3. Job Description Analysis
4. Job URL Analysis
5. AI Risk Assessment
6. Scan History
7. Community Scam Intelligence
8. Privacy and Security Requirements
9. Technology Stack






# JobShield AI – Functional Requirements Document (FRD)

**Project Name:** JobShield AI  
**Project Type:** AI-Powered Job Scam Detection Platform  
**Document Version:** 1.0  
**Status:** Initial Requirements

---

## 1. Project Overview

JobShield AI is an AI-powered platform designed to help users identify potentially fraudulent job opportunities.

The platform analyzes job descriptions, job URLs, and recruitment messages to identify suspicious patterns and provide an evidence-based risk assessment.

It combines rule-based detection, Large Language Model (LLM) analysis, and a risk-scoring engine to provide understandable results.

### 1.1 Problem Statement

Many job seekers encounter suspicious job offers through websites, social media, messaging platforms, and online recruitment channels.

These offers may contain misleading salary promises, unclear company information, suspicious application links, or requests for money.

Users may struggle to distinguish legitimate opportunities from potentially fraudulent ones.

JobShield AI aims to help users recognize warning signs before engaging with suspicious recruitment opportunities.

### 1.2 Project Objectives

- Analyze suspicious job descriptions.
- Identify potentially unsafe job URLs.
- Detect common recruitment scam indicators.
- Provide AI-generated explanations.
- Calculate an evidence-based risk score.
- Maintain users' scan history.
- Build a community-driven scam intelligence system.

---

## 2. User Roles and Authentication

JobShield AI will support two types of users.

### 2.1 Guest Users

Guest users can:

- Analyze job descriptions.
- Analyze job URLs.
- View risk assessments.
- Read AI-generated explanations.
- Access basic community report searches.

### 2.2 Registered Users

Registered users can:

- Access all guest features.
- Save scan history.
- View previous scans.
- Delete individual scans.
- Delete their complete scan history.
- Submit suspicious job reports.
- Manage their submitted reports.

### 2.3 Authentication Requirements

- Registration using basic account information.
- Secure login and logout.
- Password protection.
- Authorization for private user data.
- Guest access to basic analysis features.

---

## 3. Job Description Analysis

### 3.1 Input

- Company Name – Optional.
- Job Title – Optional.
- Job Description – Mandatory.

### 3.2 Processing

The system will:

- Accept job descriptions from users.
- Identify suspicious keywords and patterns.
- Analyze salary-related claims.
- Examine recruitment requirements.
- Identify missing or unclear company information.
- Perform contextual AI analysis.

### 3.3 Output

- Risk score.
- Risk category.
- Identified warning signs.
- Supporting evidence.
- AI-generated explanation.
- Safety recommendations.

---

## 4. Job URL Analysis

### 4.1 Input

- Job Application URL – Mandatory.

### 4.2 Processing

The system will:

- Validate the submitted URL.
- Identify suspicious URL characteristics.
- Check domain-related indicators.
- Safely retrieve publicly accessible job-page content when possible.
- Extract relevant job information.
- Analyze extracted content using the rule engine and AI.

### 4.3 Output

- URL-related warning signs.
- Extracted job information, when available.
- Risk score.
- Risk category.
- AI explanation.
- Safety recommendations.

### 4.4 Security Requirements

- Validate URLs before processing.
- Prevent access to private networks and internal services.
- Restrict unsafe redirects.
- Apply request timeouts and content-size limits.
- Handle unavailable webpages safely.

---

## 5. AI Risk Assessment

### 5.1 Detection Architecture

The system will use three major components.

**A. Rule-Based Detection**

Identifies known suspicious patterns using predefined conditions.

**B. LLM-Based Analysis**

Uses a Large Language Model to understand context, language, and suspicious claims.

**C. Risk Scoring Engine**

Combines validated findings from rule-based detection and AI analysis to calculate a risk score.

### 5.2 Risk Categories

- Low Risk
- Medium Risk
- High Risk

### 5.3 Output

- Risk score (0–100).
- Risk category.
- Detected warning signs.
- Evidence supporting each warning sign.
- AI-generated explanation.
- Safety recommendations.

### 5.4 Important Requirements

- AI must not independently determine whether a job is fraudulent.
- Risk assessments must be evidence-based.
- Missing information must not automatically mean fraud.
- Low risk does not guarantee that a job is legitimate.
- High risk indicates serious warning signs, not necessarily confirmed fraud.

---

## 6. Scan History

### 6.1 Access

Login required.

### 6.2 Features

Registered users can:

- View previous scans.
- Open individual scan details.
- Delete individual scan records.
- Delete complete scan history.

### 6.3 Stored Information

- Job title, if provided.
- Company name, if provided.
- Analysis date.
- Risk score.
- Risk category.
- Analysis findings.

### 6.4 Privacy Requirements

- Each user can access only their own scan history.
- Unauthorized access must be prevented.
- Users must be able to delete their saved records.

---

## 7. Community Scam Intelligence

This feature allows users to discover whether similar suspicious recruitment messages have previously been reported.

### 7.1 Search Existing Reports

Users can:

- Search using suspicious job messages.
- Search using company names.
- Search using job URLs.
- View matching community reports.

### 7.2 Submit New Reports

Registered users can:

- Submit suspicious job messages.
- Provide company information, if available.
- Provide related URLs.
- Add a description of their experience.

### 7.3 Duplicate Detection

The system will:

- Identify exact duplicate reports.
- Detect potentially similar reports.
- Compare message content.
- Identify repeated suspicious patterns.

### 7.4 AI-Powered Semantic Similarity

The system will use semantic similarity techniques to identify messages with similar meanings even when their wording differs.

Example:

Message A: "Pay a registration fee to receive your job offer."

Message B: "Complete the payment before starting your employment."

The system may identify these as semantically related messages.

Similarity does not independently establish fraud.

### 7.5 Report Information

- Reported company name.
- Reported job URL, if available.
- Submitted message.
- Report date.
- Similar reports.
- Verification status.

### 7.6 Privacy Requirements

- Remove personal phone numbers and email addresses before public sharing.
- Protect user account information.
- Avoid publishing private conversations without appropriate permission.
- Clearly distinguish unverified reports from verified findings.

---

## 8. Privacy and Security Requirements

The system must:

- Protect user information.
- Validate incoming requests.
- Handle untrusted job descriptions safely.
- Protect against prompt injection in submitted content.
- Secure API endpoints.
- Enforce user-specific authorization.
- Prevent unsafe URL retrieval.
- Avoid exposing API keys.
- Handle errors without revealing sensitive information.

---

## 9. Technology Stack

### Frontend
- React.js
- Vite
- Tailwind CSS

### Backend
- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security

### Database
- PostgreSQL

### AI Integration
- Groq API
- Configurable supported Llama-family model

### Development and Testing
- Visual Studio Code
- IntelliJ IDEA (optional)
- Git
- GitHub
- Postman
- Maven

### Future Deployment
- Docker
- Cloud hosting

---

## 10. Future Enhancements

The following features may be introduced after the core platform is stable:

- Advanced community scam intelligence.
- Embedding-based semantic search.
- Improved report verification.
- Browser extension.
- Real-time suspicious job alerts.
- Advanced analytics dashboard.
- Model evaluation and accuracy improvements.

---

## 11. Expected Outcome

JobShield AI will provide an accessible platform that helps users evaluate suspicious recruitment opportunities through rule-based detection, AI-powered contextual analysis, and community intelligence.

The system will prioritize transparency, explainability, privacy, and user awareness rather than making unsupported claims about whether a job is fraudulent.

---

**End of Functional Requirements Document**

## 1. Job Description Analysis

### Input
- Company Name: Optional
- Job Title: Optional
- Job Description: Mandatory

### Processing
- Rule-based suspicious pattern detection
- AI-based contextual analysis
- Evidence-based risk assessment

### Output
- Risk score
- Risk category
- Identified warning signs
- AI explanation
- Safety recommendations

## 2. Job URL Analysis

### Input
- Job URL: Mandatory

### Processing
- URL validation
- Suspicious URL characteristic checks
- Safe public webpage content extraction
- Rule-based analysis
- AI-based contextual analysis

### Output
- URL risk indicators
- Extracted job information (when available)
- Risk score
- Risk category
- Explanation
- Safety recommendations

## 3. AI Risk Assessment

### Input
- Job description analysis results
- URL analysis results
- Rule engine findings
- AI analysis findings

### Processing
- Combine evidence from rule-based and AI analysis
- Calculate risk score
- Assign risk category
- Generate an understandable explanation

### Output
- Risk score (0–100)
- Risk category (Low / Medium / High)
- Detected warning signs
- Evidence supporting each warning sign
- AI-generated explanation
- Safety recommendations

## 4. Scan History

### Access
- Login required

### Features
- View previous scans
- Open individual scan details
- Delete individual scan records
- Delete complete scan history

### Stored Information
- Job title (if provided)
- Company name (if provided)
- Analysis date
- Risk score
- Risk category
- Analysis findings
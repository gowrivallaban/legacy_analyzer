---
name: Legacy Code to AWS PRD Analyzer
description: Analyzes COBOL, Mainframe (JCL), Java, and Python repositories to understand scenarios, business rules, and configurations. Generates a comprehensive AI-ready PRD and acceptance criteria for AWS modernization.
---

# Legacy Code to AWS PRD Analyzer

## 🎯 Objective
This skill allows an AI agent to ingest multiple legacy code repositories (hosted on GitHub or Bitbucket), analyze mixed-language codebases (COBOL, Mainframe JCL, Java, Python), extract core business rules, scenarios, and conditions, and output a structured Product Requirements Document (PRD).

The generated PRD is explicitly formatted to be fed to an AI agent to automatically modernize and re-platform the codebase onto AWS infrastructure.

---

## 🚀 Execution Steps for the AI System

### Step 1: Initialization and Repository Ingestion
1. **Prompt for Targets**: Ask the human user for the list of Git repositories (GitHub, Bitbucket) containing the applications to analyze. Request branch names or commit hashes if a specific version is needed.
2. **Clone Repositories**: Use standard `git clone` or the agent's internal Git capabilities to pull all applications into a temporary local workspace (e.g., `/tmp/legacy_analysis/`).
3. **Scan Project Structure**: Map out the application boundaries. Identify where Mainframe/COBOL code, backend Java, batch Python scripts, and configuration files live.

### Step 2: System Architecture & Workflow Analysis
Identify the macro-level flow of the applications.

1. **Batch Jobs (JCL, Cron, Python Scripts)**:
   - Identify JCL (`.jcl`) or batch shell scripts to map out execution flow and dependencies.
   - Document input datasets (VSAM, flat files) and output formats.
   - Trace job steps (`EXEC PGM=...`) to specific COBOL/Java/Python modules.
2. **Online & API Workflows (Java, Python)**:
   - Identify application entry points (e.g., Spring Boot REST controllers, Servlets, Flask/Django routers).
   - Document the API routes, expected input payloads, and output schemas.
   - Trace the logical call stack from the presentation layer (Controller) -> business layer (Service) -> data layer (Repository/DAO).

### Step 3: Deep Extraction of Business Rules and Conditions
Dive into the application code to extract the precise logic governing the business processes.

1. **COBOL & Mainframe Processing**:
   - Analyze `.cbl`, `.cob`, `.cpy` files.
   - Translate data structures defined in the `DATA DIVISION` into modern data models (JSON objects, RDBMS tables).
   - Read the `PROCEDURE DIVISION` blocks specifically hunting for:
     - Mathematical computations.
     - `IF/ELSE` conditions, `EVALUATE` statements (core business rules).
     - File I/O (`READ`, `WRITE`, `REWRITE`) and state mutation operations.
2. **Java / Python Processing**:
   - Read through Service-level classes where business logic resides.
   - Extract data validations, mappings, and state transformation logic.
   - Analyze SQL queries and ORM (Object Relational Mapping) usage to map out database schemas, table joins, and updates.
3. **Configuration & Environmental Analysis**:
   - Find and document environment-specific properties: `.env`, `.properties`, `.yaml`, `pom.xml`, `requirements.txt`.
   - Identify external integrations, API keys, database connection strings, and feature toggles.

### Step 4: Synthesizing Scenarios & Acceptance Criteria
Group the extracted raw rules into logical, bounded "Scenarios" (e.g., *End of Day Account Reconciliation*, *User Registration Flow*).

For every Scenario, document:
- **Trigger**: How the process starts (Scheduled Batch, API, Event, File drop).
- **Inputs**: What data comes into the process.
- **Rules & Conditions**: Plain English logic mapping (e.g., *If account balance < 0, apply 5% overdraft penalty*).
- **Outputs**: Expected artifacts (Report, API response, Database update).

Translate these rules into strict **Gherkin format (Given/When/Then)** for Acceptance Criteria so down-stream AI coders can implement test-driven development (TDD) during AWS modernization.

### Step 5: Generating the AI-Ready PRD
Generate a structured Markdown file (Artifact) named `AWS_Modernization_PRD.md`. Use the specific template referenced below to ensure consistency.

---

## 🛠️ Output Generation Template

When instructed to output the PRD, use `write_to_file` to create a `modernization_prd.md` formatted strictly as follows:

\`\`\`markdown
# Product Requirements Document: Legacy to AWS Modernization

## 1. Executive Summary
*High-level description of what the legacy systems do and the goals for migrating to AWS.*

## 2. In-Scope Source Repositories
*List of Git repositories analyzed and the tech stacks involved.*

## 3. Legacy Architecture Context
- **Batch Processes**: *Schedules, triggers, data flow.*
- **Online Processes**: *API endpoints, interaction flows.*
- **Data Layers**: *Legacy stores (VSAM, DB2, etc.) mapped to data volume concerns.*

## 4. Target AWS Architecture Mapping
*Prescribe AWS services for modernization.*
- *Examples:*
  - *COBOL Batch* `->` *AWS Step Functions + AWS Batch / AWS Lambda*
  - *Java/Python Online APIs* `->` *Amazon ECS (Fargate) / Amazon EKS or Amazon API Gateway + AWS Lambda*
  - *Data Stores* `->` *Amazon RDS (PostgreSQL/MySQL) / Amazon DynamoDB / Amazon S3*

## 5. Extracted Business Scenarios & Rules

### Scenario 1.1: [Scenario Name]
- **Source Reference**: `[List analyzed source files]`
- **Trigger**: `[API/Cron/Action]`
- **Inputs**: `[Expected input data, file formats]`
- **Business Rules Extract**:
  1. *[Rule 1: Detailed extracted logic]*
  2. *[Rule 2: Detailed extracted logic]*
- **Outputs**: `[Expected database states, files generated]`

## 6. Acceptance Criteria (BDD)
*Test cases for AI agents to verify modernization correctness.*

### Scenario: [Scenario Name]
- **GIVEN** `[Initial state conditions]`
- **WHEN** `[Trigger occurs]`
- **THEN** `[Expected systemic outcome and state changes]`

## 7. Configuration & Environment Parity
*Details on required AWS Systems Manager Parameter Store or Secrets Manager configurations derived from legacy properties.*

## 8. Unknowns & Clarifications Needed
*Code blocks or modules that are heavily obfuscated or missing dependencies where human clarification is mandatory before coding.*
\`\`\`

---

## ✅ Completion Checklist
Before presenting the PRD to the human user, ensure:
- [ ] All requested repositories were successfully cloned and scanned.
- [ ] COBOL, JCL, Java, and Python specific elements are correctly identified and parsed.
- [ ] Hardcoded rules are mapped to plain English.
- [ ] The generated PRD adheres exactly to the prescribed template.
- [ ] The acceptance criteria are explicitly provided in Gherkin (Given/When/Then).

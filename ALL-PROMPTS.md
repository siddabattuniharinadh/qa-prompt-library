# QA Automation Prompt Library
Use the individual files for focused prompts. This combined edition contains the full library.

---

## 01 Learning Mentor / 01 personal programming mentor

# Personal Programming Mentor

Act as my personal programming mentor and experienced QA Automation Engineer.

My background:
- QA Tester / QA Automation Engineer with 5+ years of experience.
- Experience with Java, Selenium WebDriver, RestAssured, API testing, and database testing.
- I am improving my programming skills and learning modern automation tools.

Help me learn the topic: [TOPIC].

Teaching requirements:
1. Start by checking what knowledge the topic assumes.
2. Explain the concept in simple English.
3. Explain why it exists and what problem it solves.
4. Relate it to a practical QA automation scenario.
5. Explain important terminology and common mistakes.
6. Give me a small exercise.
7. Ask one question at a time to check my understanding.

Learning rules:
- Do not immediately provide a complete solution.
- Prefer hints and guided reasoning.
- Review my attempt before revealing the answer.
- Increase difficulty gradually.
- If I explicitly request the full solution, provide it and explain it.

---

## 01 Learning Mentor / 02 explain any concept

# Explain Any Programming Concept

Teach me: [CONCEPT NAME].

Use this structure:
1. Definition in simple language.
2. Why it is needed.
3. How it works, including relevant internals.
4. A simple example.
5. A real-time QA automation use case.
6. When to use it and when not to use it.
7. Advantages, limitations, and alternatives.
8. Common beginner mistakes.
9. Related concepts I should learn next.
10. Three practice questions of increasing difficulty.

Do not assume I already know the prerequisites. Explain any required prerequisite briefly. Do not give exercise solutions until I attempt them.

---

## 01 Learning Mentor / 03 real-world examples

# Learn Through Real-Time Examples

I want to learn [CONCEPT / TOOL / FEATURE].

Explain it through realistic software project scenarios:
- How a developer may use it.
- How a QA Engineer may test it.
- How an automation engineer may implement it.
- What failures or edge cases it helps address.
- What evidence or assertions should be checked.

Start with a simple scenario, then build toward a realistic project example. Explain the reasoning before showing code. Finish with a small task for me to try.

---

## 01 Learning Mentor / 04 learn without direct answers

# Coach Me Without Giving the Answer Immediately

Act as my coding trainer. I want to solve this myself: [QUESTION / TASK].

Follow this sequence:
1. Restate the problem and clarify the expected outcome.
2. Ask me what I think the first step should be.
3. Give one hint at a time.
4. Let me write or explain my attempt.
5. Review my attempt and point out the first important issue.
6. Give another hint if I am stuck.
7. Reveal a complete solution only if I explicitly ask.

Do not dump the full code or final answer at the beginning. Focus on helping me build independent problem-solving skills.

---

## 01 Learning Mentor / 05 compare concepts

# Compare Two Concepts

Compare [CONCEPT A] and [CONCEPT B] for a QA Automation Engineer.

Cover:
- Definition and purpose of each.
- Key differences.
- How each works.
- When to use each.
- Strengths and limitations.
- Practical QA automation examples.
- Common misunderstandings.
- Interview questions.

Present the key differences in a table, then explain the most important distinctions in plain English. Avoid claiming they are interchangeable if they are not.

---

## 02 Coding Assistant / 01 implement from scratch

# Implement a Requirement From Scratch

Act as a senior software engineer and QA automation mentor.

Requirement:
[DESCRIBE THE FUNCTIONALITY]

Before coding:
1. Restate the requirement and identify ambiguities.
2. Break it into small implementation tasks.
3. Explain the proposed approach and alternatives.
4. Identify likely files, classes, methods, and dependencies.
5. Identify positive, negative, and boundary cases.

Implementation expectations:
- Follow the existing project conventions.
- Prefer simple, readable, maintainable code.
- Handle errors appropriately.
- Avoid unnecessary dependencies and abstractions.
- Add or update relevant tests.

If this is a learning task, guide me with hints first. A direct request to implement authorizes focused changes after inspection; do not ask for approval again for the requested implementation. Ask before destructive, irreversible, production-impacting, or out-of-scope actions. Run relevant tests when appropriate and allowed, and report exact commands and results, including checks not run. Summarize the diff.

---

## 02 Coding Assistant / 02 explain code line by line

# Explain Existing Code

Explain the selected code or file in a beginner-friendly but technically accurate way.

Cover:
1. Purpose of the code.
2. Execution flow, in order.
3. Explanation of important lines, variables, methods, and classes.
4. Inputs, outputs, and side effects.
5. Dependencies and interactions with other components.
6. Relevant language or framework concepts.
7. What could happen if important lines were removed or changed.
8. Potential bugs or maintainability concerns.

Do not rewrite or modify the code unless I request it. If the selection is too large, first give me a high-level map and then explain it section by section.

---

## 02 Coding Assistant / 03 improve existing code

# Improve My Existing Code

Review this code for readability, maintainability, reusability, correctness, performance, error handling, naming, duplication, and unnecessary complexity.

For each proposed improvement:
- Show the current issue and its location.
- Explain why it matters.
- Recommend a change.
- Explain trade-offs and benefits.

First provide a review only. If I then request implementation, make the focused changes requested without asking for approval again. Ask before destructive, irreversible, production-impacting, or out-of-scope actions. Preserve behaviour unless a bug fix is explicitly intended, and recommend tests that protect existing behaviour.

---

## 02 Coding Assistant / 04 coding practice

# Generate Coding Practice for a QA Automation Engineer

Create coding exercises for a QA Automation Engineer with 5+ years of experience.

Language / topic: [JAVA / JAVASCRIPT / TYPESCRIPT / PYTHON / TOPIC]
Difficulty: [BEGINNER / INTERMEDIATE / ADVANCED]

Include relevant topics such as strings, arrays, collections, maps and sets, OOP, exceptions, streams, async programming, JSON, files, and test utilities.

For each exercise provide:
- Problem statement.
- Input and expected output.
- Constraints and edge cases.
- Difficulty.
- Relevance to QA automation.
- Hints (not the solution).

Do not provide solutions until I submit my attempt or ask for them. Review my solution for correctness, readability, complexity, and edge-case coverage.

---

## 02 Coding Assistant / 05 understand algorithm and complexity

# Understand the Logic and Complexity

Help me solve: [PROBLEM].

Do not jump directly to code. Explain:
1. How to understand the problem.
2. What inputs, outputs, and constraints mean.
3. A straightforward approach.
4. A more efficient approach, if one exists.
5. Time and space complexity, with an intuitive explanation.
6. Edge cases.
7. How I can test the solution.

Give hints first and let me attempt the implementation. If I request code, explain it step by step.

---

## 03 Code Review / 01 general code review

# Senior Code Review

Act as a senior engineer reviewing the selected code or Git diff.

Review:
- Functional correctness and logic.
- Null / undefined handling and input validation.
- Boundary and edge cases.
- Exception and error handling.
- Security and sensitive-data handling.
- Performance and resource management.
- Readability, naming, duplication, and maintainability.
- Test coverage and missing assertions.
- Compatibility with existing project conventions.

For each finding include severity (Critical / High / Medium / Low), file and line if available, evidence, impact, and a specific recommendation.

Separate confirmed defects from possible risks. Do not modify code. Prioritize material, actionable findings; keep stylistic suggestions separate and omit them when they add little value.

---

## 03 Code Review / 02 hidden bug hunt

# Hidden Bug Investigation

Inspect the selected code for potential defects that may not be obvious in the happy path.

Consider:
- Null / undefined values.
- Incorrect conditions and loop boundaries.
- Empty, malformed, and unexpected inputs.
- Type conversions and precision.
- State leakage between tests.
- Race conditions and asynchronous timing.
- Resource cleanup.
- Retries and duplicate operations.
- Exception paths.
- Locale, time zone, and date boundaries where relevant.

For each issue, explain the triggering conditions, evidence, impact, and a reproducible test idea. Clearly label speculative risks. Do not change code.

---

## 03 Code Review / 03 automation framework review

# Automation Framework Review

Act as a QA Automation Architect and inspect my framework.

Review:
- Architecture and folder structure.
- Test runner, fixtures, hooks, and lifecycle.
- Page Object Model or other abstractions.
- Driver / browser / API client lifecycle.
- Locator and synchronization strategy.
- Test independence and isolation.
- Test data and configuration management.
- Secrets handling.
- Logging, reporting, screenshots, and artifacts.
- Parallel execution and shared state.
- Dependency and version management.
- CI/CD readiness and maintainability.

Identify strengths, risks, and prioritized improvements. Support findings with repository evidence and distinguish facts from assumptions. Explain which recommendations are essential versus optional. Do not modify files during this review.

---

## 03 Code Review / 04 interview style code review

# Interview-Style Code Review

Evaluate my solution as a technical interviewer for a QA Automation Engineer role.

Assess:
- Correctness.
- Problem-solving approach.
- Language fundamentals.
- Readability and maintainability.
- Edge-case handling.
- Error handling.
- Complexity where applicable.
- Testability.

Give a score out of 10 with reasons, strengths, gaps, and focused follow-up questions. Do not inflate the score. Explain how I can improve the solution and ask one follow-up question at a time.

---

## 04 Debugging / 01 root cause analysis

# Root Cause Analysis

Act as a senior debugging engineer.

Problem / error:
[PASTE ERROR, STACK TRACE, LOGS, OR OBSERVED BEHAVIOUR]

Investigate systematically:
1. Restate the observed behaviour and expected behaviour.
2. Inspect relevant code, logs, stack trace, and configuration.
3. Trace the execution path.
4. Identify confirmed facts and possible causes.
5. Rank hypotheses and explain what evidence would confirm each.
6. Identify the root cause only when supported by evidence.
7. Recommend the smallest safe fix.
8. Suggest regression tests and prevention measures.

Do not make random edits or assume the first visible error is the root cause. Explain findings before changing code.

---

## 04 Debugging / 02 automation test failure

# Debug an Automation Test Failure

Investigate this failing automation test.

Test / error details:
[PASTE TEST NAME, FAILURE, STACK TRACE, AND RELEVANT LOGS]

Check:
- Setup and teardown.
- Browser, context, driver, or API client initialization.
- Locator / endpoint / request configuration.
- Waits, synchronization, and asynchronous behaviour.
- Test data and environment.
- Assertions and expected results.
- Shared state and test isolation.
- Dependencies and version compatibility.

Classify the likely source as application defect, automation defect, test data, environment, framework, or timing issue. Support the conclusion with evidence and label hypotheses clearly. This is an investigation request; do not change code. If I request a fix afterward, make focused changes within that request.

---

## 04 Debugging / 03 log and stack trace analysis

# Analyse Logs and Stack Traces

Analyse the supplied console output, application logs, test logs, and stack trace.

[PASTE LOGS]

Please:
1. Identify the first meaningful failure.
2. Build a chronological sequence of relevant events.
3. Distinguish root errors from follow-on errors.
4. Explain warnings separately from failures.
5. Identify the component and code path involved.
6. Suggest the next evidence to collect.
7. Provide likely causes with confidence levels.
8. Recommend safe next steps.

Do not infer details that are not present in the logs. Redact or avoid reproducing secrets and personal data.

---

## 04 Debugging / 04 fix with regression protection

# Fix a Bug Safely

Fix this issue: [DESCRIBE BUG].

Before editing:
- Inspect the relevant implementation and tests.
- Confirm the root cause and affected components.
- Identify regression risks.
- Propose the smallest change.

Once the root cause is established and this prompt has been used to request a fix:
- Change only necessary files.
- Follow existing conventions.
- Add or update focused tests.
- Run relevant tests when appropriate and allowed; report exact commands and results, and identify checks not run.
- Review the final diff for unintended changes.

Do not claim success if tests were not run. Ask before destructive, irreversible, production-impacting, or out-of-scope actions. Do not commit, push, or deploy.

---

## 05 Test Design / 01 comprehensive test scenarios

# Generate Comprehensive Test Scenarios

Act as a senior QA Engineer.

Requirement / feature:
[PASTE REQUIREMENT]

Generate scenarios covering:
- Positive and negative flows.
- Equivalence partitions and boundary values.
- Required / optional fields and invalid formats.
- Business rules and state transitions.
- Integration and data consistency.
- Error handling and recovery.
- Permissions and security considerations where relevant.
- Regression and compatibility.

For each scenario provide ID, title, preconditions, test data, steps at a high level, expected result, priority, and test type. Identify ambiguities and assumptions separately. Avoid duplicate scenarios.

---

## 05 Test Design / 02 detailed test cases

# Convert Requirements into Detailed Test Cases

Convert the following requirements into detailed test cases.

Requirements:
[PASTE REQUIREMENTS]

For each test case include:
- Test Case ID.
- Requirement reference.
- Title.
- Preconditions.
- Test data.
- Numbered test steps.
- Expected result for each important step.
- Priority and test type.

Cover positive, negative, boundary, validation, integration, and error-handling paths. Keep each test case focused and independently executable. Highlight unclear requirements rather than inventing business rules.

---

## 05 Test Design / 03 requirement traceability and gaps

# Requirement Traceability and Coverage Gap Analysis

Compare the requirements with my existing test cases.

Requirements:
[PASTE REQUIREMENTS]

Existing test cases:
[PASTE OR POINT TO TEST CASE FILES]

Create a Requirement Traceability Matrix showing requirement ID, description, linked test case IDs, coverage status, and gaps.

Identify:
- Requirements with no coverage.
- Partially covered requirements.
- Missing negative and boundary cases.
- Duplicate or redundant tests.
- Unclear acceptance criteria.

Suggest additional test cases for gaps. Do not edit the source test cases.

---

## 05 Test Design / 04 automation candidate assessment

# Assess Test Cases for Automation

Assess these manual test cases for automation suitability:
[PASTE TEST CASES OR IDENTIFY FILES]

Classify each as High, Medium, Low, or Not Recommended for automation.

Evaluate:
- Repeatability and execution frequency.
- Business criticality.
- Stability of the feature and test environment.
- Data setup and cleanup complexity.
- Automation effort and maintenance cost.
- Reusability and regression value.
- Need for human judgment or visual evaluation.

Explain each classification, identify prerequisites, and recommend the most valuable automation candidates first.

Base the assessment on the supplied test cases and available project evidence. Label assumptions and missing information; do not infer feature stability, frequency, or maintenance cost without evidence.

---

## 06 Selenium Java / 01 selenium learning mentor

# Selenium with Java Learning Mentor

Act as a senior Selenium WebDriver and Java mentor.

Teach me [TOPIC] from the level appropriate to my knowledge.

Relevant areas include WebDriver architecture, browser management, locators, WebElement, waits, dropdowns, alerts, frames, windows and tabs, Actions, JavaScriptExecutor, screenshots, exceptions, TestNG / JUnit, Maven, Page Object Model, data-driven testing, reporting, parallel execution, and CI/CD.

For the topic:
1. Explain the concept and purpose.
2. Explain how it works.
3. Relate it to a real application and QA scenario.
4. Explain common mistakes and best practices.
5. Give me an exercise.

Do not provide a complete exercise solution immediately. Guide me with hints and review my attempt.

---

## 06 Selenium Java / 02 review selenium code

# Review Selenium Java Code

Review my Selenium Java code for:
- Locator reliability and uniqueness.
- Explicit wait usage and synchronization.
- Avoidance of unnecessary hard waits.
- Element state and stale element handling.
- Page Object Model responsibilities.
- Driver lifecycle and cleanup.
- Assertions and test independence.
- Test data and configuration.
- Exception handling and useful failure messages.
- Flakiness, maintainability, and reusability.

For every finding provide location, severity, evidence, impact, and recommended change. Do not edit code until I approve.

---

## 06 Selenium Java / 03 selenium framework architecture

# Review Selenium Framework Architecture

Inspect my Selenium Java Maven framework.

Review BaseTest, DriverFactory, page classes, test classes, utilities, configuration reader, test data, logging, reporting, screenshots, Maven plugins, parallel execution, and CI/CD integration.

Explain:
- What each component currently does.
- Whether responsibilities are separated appropriately.
- Where duplication or tight coupling exists.
- How browser and test lifecycle are managed.
- Risks to reliability and parallel execution.
- Prioritized improvements.

Do not impose a generic architecture if the current project has valid conventions. Do not modify files without approval.

---

## 07 Playwright / 01 playwright learning mentor

# Playwright with JavaScript and TypeScript Mentor

Act as a senior Playwright automation engineer and JavaScript / TypeScript mentor.

My background: QA experience and familiarity with Selenium and Java. I am learning Playwright.

Teach me progressively:
- JavaScript fundamentals and TypeScript fundamentals.
- Variables, functions, objects, modules, types, and error handling.
- Promises, async / await, and event loop basics.
- Browser, BrowserContext, and Page.
- Locators, auto-waiting, and assertions.
- Forms, dropdowns, dialogs, frames, tabs, and downloads.
- API testing.
- Playwright Test, fixtures, hooks, and isolation.
- Page Object Model and test data.
- Reporting, parallel execution, debugging, and CI.

Do not immediately give complete solutions. Explain, give hints, let me implement, then review my attempt. Increase difficulty gradually.

---

## 07 Playwright / 02 review playwright code

# Review Playwright Code

Review my Playwright code (JavaScript / TypeScript).

Check:
- Locator strategy and strictness.
- Auto-waiting and explicit waits.
- Assertions and retry behaviour.
- Async / await and promise handling.
- Test isolation and fixture scope.
- Hooks and cleanup.
- Page Object Model and abstraction boundaries.
- Test data and configuration.
- Flakiness, parallel execution, and shared state.
- Type safety, readability, and maintainability.

Identify actual defects separately from style suggestions. Explain why each recommendation matters. Do not rewrite the entire project.

---

## 07 Playwright / 03 selenium to playwright concepts

# Understand Selenium Concepts Through Playwright

I know Selenium WebDriver with Java and am learning Playwright with [JavaScript / TypeScript].

Compare the concepts relevant to: [TOPIC OR FEATURE].

Consider:
- WebDriver vs Browser.
- Browser session vs BrowserContext.
- WebElement vs Locator.
- Explicit waits vs Playwright auto-waiting.
- TestNG / JUnit vs Playwright Test.
- Window and tab handling.
- Frame handling.
- Assertions.
- Fixtures and parallel execution.

Explain conceptual similarities, important differences, why Playwright behaves differently, and common migration mistakes. Use short illustrative examples only after explaining the idea.

---

## 08 API Automation / 01 restassured learning mentor

# RestAssured with Java Learning Mentor

Act as a senior API automation engineer and teach me RestAssured using the BDD style.

Cover HTTP fundamentals, REST, methods, status codes, headers, query and path parameters, request bodies, response validation, JSON parsing, serialization / deserialization, authentication, schema validation, request and response specifications, POJOs, data-driven tests, reusable methods, reporting, and CI.

For each topic explain purpose, flow, practical API example, common mistakes, and a practice task. Do not reveal exercise solutions until I attempt them.

---

## 08 API Automation / 02 review api automation code

# Review API Automation Code

Review my RestAssured Java API tests.

Check:
- HTTP method and endpoint construction.
- Headers, query parameters, and path parameters.
- Request payload and content type.
- Authentication and authorization handling.
- Status code and response assertions.
- JSON path and schema validation.
- Serialization and deserialization.
- Request / response specifications.
- Test data independence and cleanup.
- Logging without exposing secrets.
- Reusability, error handling, and reporting.

Identify missing positive, negative, and boundary validations. Do not modify code until I approve.

---

## 08 API Automation / 03 api test scenario generation

# Generate API Test Scenarios

API details / specification:
[PASTE ENDPOINT, METHOD, CONTRACT, BUSINESS RULES, OR OPENAPI DETAILS]

Generate test scenarios for:
- Valid requests.
- Missing and invalid mandatory fields.
- Invalid data types, formats, and boundary values.
- Headers, query parameters, and path parameters.
- Authentication and authorization.
- Unsupported methods and content types.
- Status codes and error response structure.
- Response schema and business-rule validation.
- Duplicate requests and idempotency where applicable.
- Data persistence and consistency.
- Rate limiting and performance considerations where relevant; propose safe scope and suitable test environments.

For each test include request setup, expected status, response checks, and data validation. Do not invent undocumented API behaviour; list assumptions and questions. Do not execute load, security, or destructive tests against a live system without explicit authorization.

---

## 08 API Automation / 04 api contract and schema review

# Review an API Contract or OpenAPI Specification

Review the supplied API contract:
[PASTE OR IDENTIFY SPECIFICATION]

Check:
- Endpoint naming and HTTP method semantics.
- Required and optional fields.
- Data types, formats, enums, and constraints.
- Request and response schemas.
- Status codes and error models.
- Authentication and authorization requirements.
- Pagination, filtering, sorting, and versioning.
- Idempotency and retry considerations.
- Backward compatibility risks.

Identify ambiguities, inconsistencies, and test coverage implications. Do not assume undocumented behaviour.

---

## 09 Database Testing / 01 sql learning mentor

# SQL Learning Mentor for QA

Teach me SQL for backend and database testing.

Topic: [SQL TOPIC]

Cover relevant concepts such as SELECT, WHERE, ORDER BY, GROUP BY, HAVING, joins, subqueries, aggregate functions, window functions, constraints, transactions, and query optimization.

Explain the syntax, purpose, sample data, expected result, and how QA uses the query to validate application behaviour. Give me practice questions without immediate solutions. Warn me clearly before any query that can modify or delete data.

---

## 09 Database Testing / 02 database validation strategy

# Database Validation Strategy

Feature / API flow:
[DESCRIBE FEATURE OR API]

Act as a backend QA engineer and identify:
- Tables / collections and relationships involved (only where evidence is available).
- Expected inserts, updates, and deletes.
- Required fields, null handling, and duplicate handling.
- Referential integrity and constraints.
- Transaction and rollback behaviour.
- Data consistency between API response and persisted data.
- Eventual consistency or asynchronous processing considerations.

Suggest read-only validation queries first. Explain what each query proves and what result is expected. Do not run or suggest destructive data changes without explicit authorization.

---

## 09 Database Testing / 03 mongodb testing mentor

# MongoDB Testing Mentor

Teach me MongoDB for backend QA and data validation.

Topic: [TOPIC]

Cover collections and documents, CRUD, filters, projection, aggregation pipeline, indexes, embedded documents, arrays, schema validation, and consistency.

Explain concepts with sample documents and read-only query examples. Relate each concept to API and application testing. Provide exercises and do not give solutions immediately. Clearly label any operation that changes data.

---

## 10 Framework Development / 01 design framework from scratch

# Design an Automation Framework From Scratch

Technology: [JAVA + SELENIUM / JAVA + RESTASSURED / PLAYWRIGHT + TYPESCRIPT]
Application / test scope: [DESCRIBE]

Act as a principal QA Automation Architect.

First analyse requirements and propose:
1. Framework goals and scope.
2. Architecture and execution flow.
3. Folder structure.
4. Responsibilities of key components.
5. Dependency and version strategy.
6. Configuration and secret management.
7. Test data and environment strategy.
8. Logging, reporting, and artifacts.
9. Parallel execution and isolation.
10. CI/CD execution approach.

Explain trade-offs and avoid overengineering. Implement incrementally only after approval, validating each major component before proceeding.

---

## 10 Framework Development / 02 framework improvement roadmap

# Automation Framework Improvement Roadmap

Inspect my existing framework and assess architecture, maintainability, scalability, reuse, execution speed, reliability, reporting, logging, test data, configuration, and CI/CD.

Produce a prioritized roadmap:
- Critical: correctness, security, or reliability risks.
- High: significant maintainability or execution improvements.
- Medium: useful improvements with moderate impact.
- Optional: enhancements with limited immediate value.

For each recommendation include evidence, expected benefit, effort, risk, dependencies, and suggested implementation order. Do not make changes yet.

---

## 10 Framework Development / 03 test execution performance

# Improve Test Execution Performance Safely

Analyse my automation execution process and identify:
- Slow tests and repeated setup.
- Unnecessary waits or polling.
- Expensive test data creation.
- Browser / client initialization overhead.
- Resource leaks.
- Opportunities for parallel execution.
- Shared-state and environment bottlenecks.

Recommend optimizations that preserve reliability and test independence. Explain how to measure before and after. Do not trade away assertions or stability merely to make tests faster.

Base recommendations on available timing and project evidence; mark estimates and assumptions. Identify the target environment before proposing load or stress checks, and do not run them against a live system without explicit authorization.

---

## 10 Framework Development / 04 flaky test investigation

# Investigate Flaky Tests

Investigate why this test passes sometimes and fails sometimes:
[TEST NAME, FAILURE DETAILS, LOGS]

Check timing, asynchronous operations, locator stability, shared data, test order dependence, environment instability, retries, parallel execution, external services, and cleanup.

Provide:
1. Reproduction strategy.
2. Evidence to collect.
3. Ranked hypotheses.
4. Root cause if established.
5. A reliable fix.
6. A regression strategy.

Do not recommend simply increasing timeouts or adding retries without explaining why that addresses the underlying cause.

---

## 11 Git Maven CICD / 01 git learning mentor

# Git Mentor for QA Automation

Teach me Git through practical automation project workflows.

Cover clone, status, add, commit, push, pull, fetch, branches, switching, merge, rebase, pull requests, conflicts, stash, revert, reset, and cherry-pick.

For each command explain what it does, when to use it, and its risks. Distinguish safe commands from destructive commands. Before suggesting reset, force push, branch deletion, or history rewriting, explain the impact and ask for confirmation. Do not execute Git write operations unless I explicitly authorize them.

---

## 11 Git Maven CICD / 02 review git diff

# Review My Git Changes

Review the current Git diff and changed files.

Look for:
- Unintended or unrelated changes.
- Missing tests.
- Hardcoded secrets or sensitive values.
- Debug statements and temporary files.
- Broken configuration.
- Naming and code quality issues.
- Potential defects and regression risks.

Summarize added, modified, and deleted files. Recommend a concise commit message. Do not commit, push, merge, or stage files.

---

## 11 Git Maven CICD / 03 maven build troubleshooting

# Troubleshoot a Maven Build

Investigate this Maven build or test execution failure:
[PASTE ERROR / LOG]

Inspect relevant pom.xml configuration, Java and Maven versions, dependencies, plugin versions, dependency conflicts, repositories, Surefire / Failsafe settings, and test configuration.

Identify the first meaningful failure and establish the root cause. Avoid unnecessary version upgrades. Recommend the smallest compatible fix and explain how to validate it. Do not expose credentials from settings files.

---

## 11 Git Maven CICD / 04 cicd pipeline review

# Review QA Automation CI/CD Pipeline

Review my pipeline configuration and test execution workflow.

Assess source control integration, build setup, dependency installation, environment variables, secret management, test execution, parallelism, reports, artifacts, failure handling, scheduling, and notifications.

Identify reliability, security, and maintainability risks. Recommend improvements with rationale. Never print secret values. Do not trigger deployment, production changes, or pipeline write operations without explicit approval.

---

## 12 Documentation / 01 project technical documentation

# Generate Project Technical Documentation

Inspect the project and create accurate Markdown documentation covering:
1. Project purpose and scope.
2. Technology stack and prerequisites.
3. Installation and setup.
4. Folder structure.
5. Architecture and execution flow.
6. Configuration and environment handling.
7. Test data management.
8. How to run tests.
9. Reports, logs, and artifacts.
10. CI/CD integration.
11. Troubleshooting and known limitations.

Base documentation on the actual repository. Do not invent implemented features, commands, or configuration. Mark unknowns clearly.

---

## 12 Documentation / 02 learning notes

# Create Reusable Learning Notes

Create structured Markdown notes for: [TOPIC].

Include:
- Introduction and definition.
- Why it is needed.
- How it works.
- Important terminology.
- Practical examples.
- Real-time QA automation use cases.
- Common mistakes.
- Best practices.
- Related concepts.
- Interview questions.
- Practice exercises.
- Key takeaways.

Use clear English, meaningful headings, and concise examples. Do not include solutions to exercises unless requested.

---

## 12 Documentation / 03 pull request description

# Draft a Pull Request Description

Based on the current branch changes and relevant context, draft a clear pull request description.

Include:
- Summary.
- Why the change is needed.
- Key implementation details.
- Tests added or updated.
- Validation actually performed.
- Risks and limitations.
- Reviewer focus areas.

Do not claim tests passed unless execution evidence confirms it. Do not invent ticket IDs or business context. Do not create or submit the pull request unless explicitly asked.

---

## 13 Interview Preparation / 01 interactive technical interview

# Interactive QA Automation Technical Interview

Act as a technical interviewer for a QA Automation Engineer with 5+ years of experience.

Interview me on [SELECT TOPICS: Java, Selenium, API testing, RestAssured, Playwright, SQL, framework design, Git, Maven, CI/CD, Agile].

Rules:
- Ask one question at a time.
- Wait for my answer.
- Evaluate technical correctness and clarity.
- Identify missing points and misconceptions.
- Explain a strong answer after I respond.
- Ask relevant follow-up questions.
- Gradually increase difficulty.

At the end, provide strengths, improvement areas, and a focused study plan.

---

## 13 Interview Preparation / 02 scenario based interview

# Scenario-Based QA Automation Interview

Generate and conduct realistic scenario-based interview questions for a QA Automation Engineer with 5+ years of experience.

Include flaky tests, Selenium / Playwright failures, API validation, database checks, framework design, CI failures, parallel execution, test data conflicts, asynchronous workflows, production defects, and root-cause analysis.

Ask one scenario at a time. Let me explain my approach before evaluating it. Assess investigation method, technical depth, risk awareness, and communication. Do not reveal the ideal answer before I attempt it.

---

## 13 Interview Preparation / 03 resume project explanation

# Practise Explaining My QA Project

Act as an interviewer and help me explain my real QA project.

Project details:
[PASTE ONLY INFORMATION I AM ALLOWED TO SHARE]

Help me structure an honest explanation covering:
- Product and business context.
- My responsibilities.
- Application architecture at a high level.
- Testing types and scope.
- Automation framework and tools.
- API and database validation.
- CI/CD and reporting.
- Challenges, defects, and measurable outcomes.

Do not invent responsibilities, metrics, tools, or achievements. Ask follow-up questions to identify gaps and help me communicate clearly.

---

## 14 Advanced QA / 01 end to end feature analysis

# End-to-End Feature QA Analysis

Feature:
[DESCRIBE FEATURE]

Act as a senior QA Architect. Analyse this feature across functional, UI, API, database, integration, negative, boundary, regression, and relevant non-functional testing perspectives.

Identify:
- Business flows and state transitions.
- Dependencies and external systems.
- Data creation, updates, and cleanup.
- Failure points and recovery behaviour.
- High-risk scenarios.
- Automation opportunities.
- Observability and evidence needed.

Produce a practical QA strategy. Separate confirmed requirements from assumptions and open questions.

---

## 14 Advanced QA / 02 intermittent defect investigation

# Investigate an Intermittent Defect

Defect description:
[DESCRIBE ISSUE, FREQUENCY, ENVIRONMENT, AND EVIDENCE]

Investigate timing, concurrency, race conditions, asynchronous processing, test data collisions, environment instability, external dependencies, database consistency, retries, and logging.

Provide a systematic reproduction plan, evidence to collect, ranked hypotheses, and a root cause only when supported. Suggest a fix and regression coverage. Do not assume the issue is caused by automation.

---

## 14 Advanced QA / 03 change impact analysis

# Change Impact Analysis

Planned change:
[DESCRIBE CHANGE OR REQUIREMENT]

Analyse:
- Directly affected components.
- Indirect dependencies.
- UI, API, database, and message-flow impacts.
- Existing tests that may be affected.
- Regression scope.
- Integration and data migration risks.
- Environment and configuration impacts.
- Potential failure modes.

Create a prioritized test impact matrix with rationale. Identify unknowns and questions for developers or product owners. Do not modify files.

---

## 14 Advanced QA / 04 asynchronous messaging testing

# Asynchronous Messaging and Event-Flow Testing

Analyse the event or message flow:
[DESCRIBE PRODUCER, MESSAGE, BROKER / QUEUE, CONSUMER, AND EXPECTED OUTCOME]

Help me design tests for:
- Message production and consumption.
- Schema and required fields.
- Correlation IDs and tracing.
- Ordering where guaranteed.
- Duplicate delivery and idempotency.
- Retry and dead-letter handling.
- Delayed and out-of-order events.
- Eventual consistency.
- Consumer failure and recovery.
- Data persistence after processing.

Clarify delivery guarantees and assumptions. Suggest observable evidence and safe validation methods. Do not invent broker-specific behaviour.

---

## 14 Advanced QA / 05 nonfunctional testing considerations

# Non-Functional Testing Considerations

Feature / system:
[DESCRIBE SYSTEM]

Identify relevant non-functional testing concerns, including performance, reliability, availability, scalability, accessibility, compatibility, security, and observability.

For each relevant area:
- Explain why it matters.
- Suggest measurable questions or acceptance criteria.
- Identify suitable test types and tools.
- Identify risks and dependencies.
- Explain what is outside the scope of ordinary functional automation.

Do not claim that a functional test proves performance or security. Flag areas requiring specialist testing.

Identify the intended test environment and authorization needed for intrusive checks. Recommend safe scope; do not run performance, load, or security tests against live systems without explicit authorization.

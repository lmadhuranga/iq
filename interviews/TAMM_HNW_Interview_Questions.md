# TAMM Developer Interview Questions — HNW Consultancy

**Preparation focus:** Senior TAMM OS / full-stack development (Node.js, React, Camunda, integrations, SQL and MongoDB).

## Evidence and scope

A public HNW-linked recruitment post identifies TAMM Workbench, backend services, DLS, service-level AI (One Shot Prompt), and the complete TAMM release lifecycle as requirements. The public post is a reference for preparation, not a confirmed interview script. The questions below are **practice questions inferred from the job requirements and our discussion**, not a verified HNW interview script. Exact internal TAMM release approvals and One Shot Prompt implementation details were not available in public documentation.

## 1. Highest priority: TAMM experience and release lifecycle

1. Tell us about your previous TAMM experience, your responsibilities, and a government service you personally delivered.
2. Explain TAMM OS architecture and how a government entity builds and operates a service on the platform.
3. What is TAMM Workbench? How does it differ from custom or non-Workbench service development?
4. Walk through the complete lifecycle of a TAMM service, from onboarding and requirements to production support.
5. How do you translate eligibility rules, required documents, fees, and business approvals into a digital service journey?
6. How do you decide whether to use Workbench configuration, custom React components, or a backend integration?
7. How do you adhere to the TAMM Design Language System (DLS) and design standards?
8. How do you implement Arabic/English localization, right-to-left layouts, and accessible components?
9. What testing and approvals did you personally complete before releasing a TAMM service?
10. How do you move code/configuration through development, testing, UAT and production environments?
11. How do you handle release configuration, secrets, dependencies, feature flags, and version compatibility?
12. How would you roll back a faulty release while preserving ongoing applications and workflow state?
13. How do you verify a successful release and monitor service completion rates, errors, and latency?
14. What do you know about TAMM Nexus, service-level AI, and One Shot Prompt? Which features have you actually used, and which would you need to learn?
15. How do you handle changes to a live government service when its eligibility rules, fees, or external APIs change?

## 2. TAMM architecture, authentication and integrations

16. Walk through a citizen signing in with UAE PASS, accessing a service, submitting a request and tracking the outcome.
17. What are the responsibilities of React, Node.js (BFF), the API gateway or reverse proxy, Camunda and entity backend services?
18. How do you implement an authorization-code-based login flow and secure server-side session management?
19. How do you manage token expiration, session expiration, logout, authorization and access to another user's application?
20. What is the difference between an access token, correlation ID, process instance ID, application reference and idempotency key?
21. How do you integrate with government APIs whose response formats, latency and availability vary?
22. How would you handle sensitive documents, personal data, redacted logs and audit trails?
23. How do you protect an API against unauthorized access, CSRF, XSS, injection and abusive traffic?
24. How do you keep multiple BFF instances scalable while maintaining sessions and application state?

## 3. Camunda, workflow and failures

25. Explain BPMN and the roles of user tasks, service tasks, gateways, timers and events.
26. How do you start a process, persist its identifier, pass business variables, and query application status?
27. An external government API goes down after submission. How can Camunda resume the failed step without a duplicate application?
28. How do you distinguish a retryable technical failure from a business rejection?
29. What happens when workflow job retries are exhausted? How does an incident differ from a broker's dead-letter queue?
30. How do you resume a workflow after a payment request times out? What if the customer was already charged?
31. How would you implement draft saving and resume for a driving licence renewal interrupted halfway through?
32. How do you revalidate expired eligibility checks and prevent stale data when a citizen resumes a saved application?
33. What is the Saga pattern? How do compensation, orchestration and choreography differ?
34. How would you handle a payment that succeeds but a government application confirmation fails?
35. How would you deploy a new BPMN version while existing process instances remain in progress?

## 4. Node.js and distributed systems

36. How does single-threaded JavaScript handle thousands of concurrent asynchronous I/O operations?
37. Explain the event loop phases, libuv, Promise microtasks, process.nextTick, setImmediate and timers.
38. When should you use Worker Threads, clustering, separate processes or message queues?
39. How do you detect and fix event-loop lag, CPU bottlenecks and memory leaks?
40. How do you implement Express middleware, centralized error handling, validation and API versioning?
41. How do you prevent a large volume of concurrent API calls from overwhelming a database or an external dependency?
42. Compare Kafka and RabbitMQ. How do acknowledgments, delivery guarantees, ordering and consumer scaling work?
43. Explain retry limits, exponential backoff with jitter, timeouts, circuit breakers and bulkheads.
44. What is backpressure, and how would you apply it to streams and job consumers?
45. Explain graceful shutdown and safe handling of in-flight requests and messages during deployment.
46. How do you gradually resume traffic after an outage, and when should you scale up or down?
47. How does the Transactional Outbox pattern prevent losing an event after a database commit?
48. What are CQRS and Event Sourcing, and when is their extra complexity justified?

## 5. SQL Server and MongoDB

49. When would you choose a relational database rather than MongoDB for a government application?
50. How do you use connection pools, indexes, projections and query analysis to improve read performance?
51. Compare horizontal partitioning, vertical partitioning, sharding, indexing, WHERE and pagination.
52. Explain ACID properties, transaction isolation, locks, deadlocks and optimistic versus pessimistic concurrency.
53. Two requests simultaneously try to reserve the last available item. How do you prevent overselling using an atomic conditional update?
54. How would you implement uniqueness and idempotency to avoid duplicate applications or payments?
55. How do you design MongoDB documents using embedding versus referencing?
56. Explain MongoDB aggregation pipelines, compound indexes, replica sets and sharding.
57. How would you diagnose a slow SQL query or MongoDB query in production?

## 6. React, DLS, quality and DevOps

58. How do you design a multi-step government service using reusable DLS components?
59. How do you manage form state, server state and workflow status using Redux or other appropriate tools?
60. How do you prevent unnecessary React re-rendering and measure frontend performance?
61. How do you implement loading, errors, retries, pending status and accessible validation feedback?
62. How do you test React components, Node APIs and external integrations with Jest, mocks and integration tests?
63. Describe your Git branching, pull request, code review and CI/CD experience (including Jenkins or Azure DevOps if applicable).
64. How do you use structured logging, metrics, tracing and tools such as Kibana to investigate a production incident?
65. How do you work with Scrum teams, service owners, business analysts, QA, UX designers and DevOps engineers?
66. Describe a challenging service issue you resolved. What measurable outcome or lesson resulted?

## Suggested 30-minute mock interview

- 3 min: introduction and a specific TAMM service you delivered (Q1).
- 7 min: Workbench, DLS and release lifecycle (Q3–10).
- 6 min: architecture, authentication and integration (Q16–21).
- 6 min: workflow recovery and draft persistence (Q27–34).
- 5 min: Node.js or database concurrency (Q36–53).
- 3 min: AI scope and your questions for the panel (Q14).

## Questions to ask HNW

- What government entity and service journeys would this role support?
- Is the project mainly Workbench, custom React/Node.js services, or a combination?
- What release environments, sign-offs, deployment tools, and production support responsibilities does the team use?
- How is One Shot Prompt used at service level, and what experience is expected from the developer?
- What is the engagement duration, working schedule, and employment arrangement for this specific role?

## Public sources

- [HNW-linked Senior TAMM OS Developer recruitment post](https://www.linkedin.com/posts/leen-el-ashkar-8330461a5_hiring-jobs-tamm-activity-7484935916520849408-8uwK) — Workbench, backend services, DLS, One Shot Prompt and release lifecycle.
- [HNW official website — Who We Are](https://hnwconsultancy.com/who-we-are/) — government consulting and service transformation context.
- [TAMM Developer — Cloud Technologies](https://ae.linkedin.com/jobs/view/tamm-developer-at-cloud-technologies-l-l-c-4006056093) — Workbench and non-Workbench services, Camunda, React, Node, approvals and releases.
- [Senior TAMM OS Developer — Birbal AI](https://ae.linkedin.com/jobs/view/senior-tamm-os-developer-at-birbal-ai-4440129550) — development-to-production lifecycle, DLS, integrations and standards.
- [Birbal AI — Building services on TAMM](https://birbalai.com/guides/build-services-on-tamm) — third-party service delivery overview; not an official internal checklist.
- [WAM — TAMM 3.0 and TAMM Nexus](https://www.wam.ae/en/article/b5p211g-department-government-enablement-abu-dhabi) — officially reported delivery lifecycle phases.
- [DGE — TAMM OS and GovIQ announcement](https://dge.gov.ae/en/news/govq-12-dec-2026/) — official description of TAMM OS and AI-enabled workflows.
- [TAMM OS portal](https://os.tamm.abudhabi/) — platform entry point.
- [Glassdoor TAMM software developer interview report](https://www.glassdoor.com/Interview/have-you-worked-in-a-scrum-setting-QTN_6858649.htm) — candidate-reported Scrum question; not confirmed as HNW's question.
- [Public GitHub profile of former TAMM developer](https://github.com/amaljosea) — mentions React, Node, MariaDB, Camunda and Jest.
- [Node.js official event loop guide on GitHub](https://github.com/nodejs/learn/blob/main/pages/asynchronous-work/event-loop-timers-and-nexttick.md) — technical review.
- [GitHub Node.js interview preparation](https://github.com/surajvsk/nodejs-interview-prep) — general practice, not TAMM-specific.

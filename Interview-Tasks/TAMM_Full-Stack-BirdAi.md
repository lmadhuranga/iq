# TAMM – Technical Interview Questions & Answers

**Date:** 12 March 2026  
**Company / project:** TAMM (archive label; employer not independently confirmed)  
**Platform:** Birbal AI  
**JD title:** Not captured; full-stack / MERN government services is an inferred topic label.

> 27 captured question summaries (the first visible screen is Q2 of 28). Questions are paraphrased from archive response records; answers are concise study suggestions, not a transcript. Setup and unrelated records excluded. Additional practical caveats are study guidance.

## 1. How do TAMM services interact with backend government systems? What layers exist between UI and external systems?

🎤 **Interview answer:** Use APIs to connect the presentation, business logic and data access layers to government systems.

🧠 **Memory rule:** `UI → business logic → integration → backend`

---

## 2. How do you design a multi-approval workflow in Camunda?

🎤 **Interview answer:** Citizen submits a request; municipality reviews it; an approval gateway routes approved requests to a supervisor for final approval and rejected requests to an appropriate outcome.

🧠 **Memory rule:** `Start → review → gateway → final approval → end`

---

## 3. What environments and configuration steps are needed before deploying a TAMM service?

🎤 **Interview answer:** Use development, testing, staging and production. Configure integrations, run performance and security checks, and obtain approvals.

🧠 **Memory rule:** `Dev → test → staging → production`

---

## 4. How would you handle 100k+ requests during a public campaign?

🎤 **Interview answer:** Use load balancing, autoscaling, Redis caching, message queues and a CDN for static content. Load-test against the actual request rate.

🧠 **Memory rule:** `Distribute → scale → cache → queue`

---

## 5. How do microservices communicate? When do you use synchronous vs asynchronous communication?

🎤 **Interview answer:** Use synchronous APIs when an immediate response is required; use asynchronous messaging for work that can complete later.

🧠 **Memory rule:** `Sync → immediate | async → decoupled`

---

## 6. What happens when a government backend is unavailable during a citizen request?

🎤 **Interview answer:** Inform the citizen, provide alternatives when available, and follow up when service returns. Give an estimated resolution time only if known.

🧠 **Memory rule:** `Notify → fallback → recover`

---

## 7. How do you secure government APIs?

🎤 **Interview answer:** Apply authentication, authorization, encryption, input validation, rate limiting and monitoring.

🧠 **Memory rule:** `Identity → permissions → validation → protection`

---

## 8. How do you version an API without breaking existing consumers?

🎤 **Interview answer:** Maintain existing contracts and introduce breaking changes through URI, query or header versioning. Communicate deprecation clearly.

🧠 **Memory rule:** `Version → coexist → deprecate`

---

## 9. How do you investigate API latency increasing from 200 ms to 3 seconds?

🎤 **Interview answer:** Check logs, latency and resource metrics, then trace database and external dependencies. Reproduce the issue, optimize the bottleneck or roll back a bad release.

🧠 **Memory rule:** `Measure → trace → isolate → fix`

---

## 10. How does the Node.js event loop support scalable APIs?

🎤 **Interview answer:** JavaScript executes on one main thread. Non-blocking I/O allows other requests to progress while database or network operations are pending.

🧠 **Memory rule:** `Event loop → schedule | I/O → non-blocking`

---

## 11. How do you call five APIs efficiently in Node.js?

🎤 **Interview answer:** Start independent requests concurrently using Promise.all. It rejects if any request rejects; use Promise.allSettled if partial results are acceptable.

```js
const results = await Promise.all(urls.map(url => axios.get(url)));
```

🧠 **Memory rule:** `Independent calls → Promise.all`

---

## 12. How do you detect and fix increasing Node.js memory usage?

🎤 **Interview answer:** Monitor process.memoryUsage(), inspect heap snapshots with DevTools, and identify retained objects or unintended references.

🧠 **Memory rule:** `Monitor → snapshot → find retention → fix`

---

## 13. How do you structure state in a large React government application?

🎤 **Interview answer:** Keep component state local. Use Context or Redux for shared state across modules.

🧠 **Memory rule:** `Local first → shared when needed`

---

## 14. How do you optimize a React page with frequent re-renders?

🎤 **Interview answer:** Identify expensive renders, split components and use React.memo, useMemo or useCallback where they provide measurable benefit.

🧠 **Memory rule:** `Profile → isolate → memoize when useful`

---

## 15. How do you preserve multi-step form progress after refresh?

🎤 **Interview answer:** Persist drafts in localStorage or sessionStorage and restore them on reload. Avoid storing sensitive citizen data in browser storage without appropriate safeguards.

🧠 **Memory rule:** `Save → refresh → restore`

---

## 16. Describe a CI/CD pipeline for government services.

🎤 **Interview answer:** A Jenkins and Docker pipeline can integrate code, run automated tests, check security and deploy to cloud environments.

🧠 **Memory rule:** `Commit → test → build → deploy`

---

## 17. What immediate actions do you take when a TAMM service fails?

🎤 **Interview answer:** Check logs, coordinate with the technical team, roll back if necessary and communicate the incident to users.

🧠 **Memory rule:** `Investigate → mitigate → communicate`

---

## 18. How do you trace issues across microservices?

🎤 **Interview answer:** Centralize structured logs using tools such as ELK or Splunk. Include correlation IDs to follow requests across services.

🧠 **Memory rule:** `Structured logs + correlation ID`

---

## 19. What do you look for during code reviews?

🎤 **Interview answer:** Readability, coding standards, bugs, performance, test coverage and useful documentation.

🧠 **Memory rule:** `Correctness → clarity → tests`

---

## 20. What is the TAMM service lifecycle from requirements to production?

🎤 **Interview answer:** Gather requirements, design, develop, test, deploy and maintain the service.

🧠 **Memory rule:** `Requirements → design → build → test → release → maintain`

---

## 21. How should a workflow handle a citizen request when a backend is down?

🎤 **Interview answer:** Notify the citizen and use a durable queue for requests that can safely be processed later.

🧠 **Memory rule:** `Fallback → queue → resume`

---

## 22. How do you design a high-traffic Node.js and Express API?

🎤 **Interview answer:** Use load balancing, caching, optimized database queries and error-handling middleware. Monitor performance and stress-test the system.

🧠 **Memory rule:** `Scale → cache → optimize → monitor`

---

## 23. How do you avoid prop drilling in a large React application?

🎤 **Interview answer:** Use Context or Redux for shared state rather than passing props through unrelated intermediate components.

🧠 **Memory rule:** `Local state → Context/Redux for shared state`

---

## 24. Explain the MERN flow from form submission to MongoDB storage.

🎤 **Interview answer:** React submits JSON via POST; Express validates and processes the request, stores data in MongoDB and returns the result to React.

🧠 **Memory rule:** `React → Express → MongoDB → response`

---

## 25. How do you organize components and folders in a large React application?

🎤 **Interview answer:** Group related functionality, separate reusable components and hooks, use consistent naming and document shared interfaces.

🧠 **Memory rule:** `Features → components → hooks → utilities`

---

## 26. How do you manage API calls and loading, success and error states in React?

🎤 **Interview answer:** Use useEffect for effect-driven requests and useState for request status, with try/catch for failures. Axios is an optional HTTP client.

🧠 **Memory rule:** `Loading → success/error`

---

## 27. What BPMN elements do you use in a Camunda TAMM workflow?

🎤 **Interview answer:** Start events begin the process, tasks represent work, exclusive gateways route decisions and end events terminate the process.

🧠 **Memory rule:** `Event → task → gateway → end`

---


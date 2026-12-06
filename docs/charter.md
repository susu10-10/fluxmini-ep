# Project Charter

A high-level planning and alignment document. In DevOps, and platform projects, it prevents scope creep by establishing clear boundaries and measurable goals before or during development.

- Problem: if I gave you a production environment on Monday, could you design it, secure it, operate it, detect failures, recover it, explain your decisions and lead other engineers without a senior supervising every decision?
- Users: who uses it? (The security team reading CVE feeds, and you as the operator.)
- In scope / out of scope: Plan section 2 has a "What we will not build" table. Pick the 5 items that matter most.
- Success: the 3 mandatory gates, plus the 61-item tracker (Plan section 7).
- Constraints: the budgets, the dates (5 Dec to 10 Jan), one laptop with 8GB for WSL, working alone.
- Timeline: the project will run from 5 Dec to 10 Jan.
- Top 5 risks, each with one mitigation. Think about what could actually derail you: 
    - laptop memory; Deploy a staging environment to test the application.
    - cloud cost overrun: Track Budget and set limits.
    - a tool that won't run on WSL: Falco (Test it out in the staging environment).
    - the AWS deadline: Set a buffer of at least one week to account for any unexpected delays.
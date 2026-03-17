# AI Agent Buyer's Technical Checklist

> Use this checklist to evaluate whether a vendor's "AI agent" is genuinely agentic or a rebranded chatbot. Designed for CTOs, VPs Engineering, and enterprise AI leaders.
>
> By [Namish Saxena](https://namishsaxena.com) | [Enterprise AI Resources](https://github.com/namishsaxena/enterprise-ai-resources)

---

## Part 1: The Agent Litmus Test

Five technical criteria that separate real agents from everything else. Score each criterion during the vendor demo.

### Criterion 1: Autonomy and Proactive Action

Does the system act independently toward goals, or does it only respond to prompts?

| # | Verification Step | Yes | No | Notes |
|---|-------------------|-----|----|-------|
| 1.1 | The system initiates tasks based on goals without requiring a human prompt for each step | [ ] | [ ] | |
| 1.2 | It can monitor conditions and act proactively (e.g., detect anomalies, trigger workflows) | [ ] | [ ] | |
| 1.3 | It operates continuously on long-running tasks without human babysitting | [ ] | [ ] | |
| 1.4 | It decides when to act vs. when to escalate to a human (not hard-coded rules) | [ ] | [ ] | |

**Score: ___ / 4**

**What to watch for:** If the vendor only shows the system responding to direct prompts ("Ask it to do X"), you're looking at a chatbot. A real agent should demonstrate unsolicited action based on observed conditions.

---

### Criterion 2: Planning and Multi-Step Reasoning

Does the system break down complex goals into sub-tasks, sequence them, and adapt when plans fail?

| # | Verification Step | Yes | No | Notes |
|---|-------------------|-----|----|-------|
| 2.1 | Given a complex goal, it decomposes it into ordered sub-tasks without human guidance | [ ] | [ ] | |
| 2.2 | It reasons about dependencies between steps (what must happen before what) | [ ] | [ ] | |
| 2.3 | When a step fails, it replans rather than stopping or alerting a human | [ ] | [ ] | |
| 2.4 | It can explain its plan and reasoning when asked (not a black box) | [ ] | [ ] | |

**Score: ___ / 4**

**What to watch for:** Ask "If step 3 of 5 fails, what does the system do?" If the answer is "it stops and alerts a human," that's a workflow tool, not an agent. Real agents replan.

---

### Criterion 3: Persistent Memory and State

Does the system retain context across sessions and build knowledge over time?

| # | Verification Step | Yes | No | Notes |
|---|-------------------|-----|----|-------|
| 3.1 | It retains context from previous sessions (not starting fresh every conversation) | [ ] | [ ] | |
| 3.2 | It can reference information from interactions days or weeks ago | [ ] | [ ] | |
| 3.3 | It builds and updates a knowledge base from its interactions over time | [ ] | [ ] | |
| 3.4 | Memory is secured, auditable, and compliant with your data governance requirements | [ ] | [ ] | |

**Score: ___ / 4**

**What to watch for:** Ask the vendor to show the system referencing something it learned in a previous session. If they can't, every interaction starts from zero. That's a chatbot with a fresh context window, not an agent.

---

### Criterion 4: Tool Orchestration and System Integration

Does the system call APIs, connect systems, and use multiple tools in sequence to achieve objectives?

| # | Verification Step | Yes | No | Notes |
|---|-------------------|-----|----|-------|
| 4.1 | It calls external APIs and systems during task execution (not just text generation) | [ ] | [ ] | |
| 4.2 | It orchestrates multiple tools in sequence to complete a single objective | [ ] | [ ] | |
| 4.3 | It decides which tool to use and when (not following a hard-coded sequence) | [ ] | [ ] | |
| 4.4 | It handles unexpected responses from external systems gracefully | [ ] | [ ] | |

**Score: ___ / 4**

**What to watch for:** If the entire demo stays inside a chat interface and never touches an external system, the product generates text. It doesn't take action. Text generation is valuable, but it is not agentic.

---

### Criterion 5: Error Recovery and Self-Correction

Does the system recover from failures without human intervention?

| # | Verification Step | Yes | No | Notes |
|---|-------------------|-----|----|-------|
| 5.1 | When an API call or tool fails, it tries alternative approaches automatically | [ ] | [ ] | |
| 5.2 | When data is missing or unexpected, it finds workarounds or asks targeted clarifying questions | [ ] | [ ] | |
| 5.3 | It logs errors with enough detail for debugging and audit | [ ] | [ ] | |
| 5.4 | It can detect when it's stuck in a loop and break out with a different strategy | [ ] | [ ] | |

**Score: ___ / 4**

**What to watch for:** Ask the vendor to kill an API connection mid-demo. A real agent recovers. A scripted demo collapses. Their reaction to this request tells you more than their product ever could.

---

### Agent Litmus Test Total

| Criterion | Score |
|-----------|-------|
| 1. Autonomy and Proactive Action | ___ / 4 |
| 2. Planning and Multi-Step Reasoning | ___ / 4 |
| 3. Persistent Memory and State | ___ / 4 |
| 4. Tool Orchestration and System Integration | ___ / 4 |
| 5. Error Recovery and Self-Correction | ___ / 4 |
| **Total** | **___ / 20** |

**Scoring thresholds:**

| Score | Assessment |
|-------|------------|
| 16-20 | Genuinely agentic. Proceed to production readiness evaluation. |
| 11-15 | Partially agentic. Has real capabilities but significant gaps. Clarify roadmap and timelines for missing criteria. |
| 6-10 | Agent-adjacent. This is automation or a copilot, not an agent. Price accordingly. |
| 0-5 | Agent washing. This is a chatbot or basic automation with an "agent" label. Walk away. |

---

## Part 2: Vendor Demo Questions

Bring these to your next vendor meeting. They force specifics that agent washers cannot fake.

### On Autonomy

- "Show me the system completing a multi-step task end-to-end without human intervention."
- "What's the longest sequence of actions it can perform independently?"
- "What percentage of tasks in a typical deployment run without human input?"
- "How does it decide when to act independently vs. when to escalate?"

### On Planning

- "Give it a goal it hasn't seen before. How does it decompose the task?"
- "Introduce an unexpected obstacle mid-task. How does it replan?"
- "Show me the reasoning trace for a complex decision it made."
- "Can it explain why it chose approach A over approach B?"

### On Memory

- "How does the system retain context between sessions?"
- "Show me it referencing information from a previous interaction, not this demo."
- "Where is state stored? How is it secured? Who has access?"
- "How does it handle contradictions between new information and what it previously learned?"

### On Tool Integration

- "List every external system this agent can interact with in production today."
- "Show me the agent orchestrating three or more tools in sequence to complete one objective."
- "How do I add a new tool or system integration? What's the effort involved?"
- "What happens when a tool returns unexpected or malformed data?"

### On Error Recovery

- "Kill this API connection mid-task. What happens?"
- "Show me failure logs from a real enterprise deployment."
- "What's the most common failure mode your customers encounter? How does the system handle it?"
- "How does the system detect and recover from infinite loops or repeated failures?"

### On Deployment Reality

- "How many enterprise customers have this running in production, not pilots?"
- "What percentage of deployed use cases run autonomously vs. human-in-the-loop?"
- "What's the average time from contract signature to production deployment?"
- "What's the most common reason enterprise deployments fail or get scaled back?"
- "Can you provide a reference customer in our industry that we can speak with?"

---

## Part 3: Red Flag Detection

Six patterns that expose agent washing during vendor evaluations.

### Red Flag 1: Vague "Agentic" Language

**What it looks like:** Marketing materials and sales pitches use "agentic," "autonomous," and "intelligent" repeatedly without defining what the system actually does without human input.

**The test:** Ask "What specific decisions does this agent make without human intervention?" If the answer is vague or circular, the product is not agentic.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag 2: Scripted Demos Only

**What it looks like:** The demo follows a perfect, rehearsed path. The presenter avoids going off-script. Edge cases are dismissed or deferred.

**The test:** Ask to change the input data mid-demo. Ask to introduce an error condition. Ask to see a scenario that wasn't pre-prepared. Real agents handle variability. Scripted demos handle one scenario.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag 3: Cannot Explain Decision-Making

**What it looks like:** The system produces outputs but the vendor cannot show reasoning traces, decision logs, or explain why the system chose a particular approach.

**The test:** Ask "Why did it choose this approach over the alternatives?" If the answer is "the AI figured it out" with no transparency, you cannot audit, debug, or trust this system in production.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag 4: No Tool Use

**What it looks like:** The entire demo is text generation. The system produces reports, summaries, and recommendations, but never calls an API, writes to a database, or triggers a workflow.

**The test:** Ask "Show me the agent taking an action in an external system during this task." If the demo never leaves the chat interface, this product generates text. It does not act.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag 5: Deflection on Hard Questions

**What it looks like:** When asked direct technical questions, the vendor responds with: "That's on our roadmap," "Most customers don't need that level of autonomy," "We're working on it for Q3," or pivots to a different topic.

**The test:** Count how many of your technical questions get deflected vs. answered with live demonstrations. If more than 30% are deflected, the product is not where the marketing claims it is.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag 6: Marketing Level 1 as Level 3-4

**What it looks like:** The vendor claims advanced agentic capabilities (autonomous planning, multi-system orchestration) but the demo shows basic chatbot interactions with minor automation layered on top.

**The test:** Map what you saw in the demo to the Agent Litmus Test criteria. If the demo demonstrated 0-1 of the 5 criteria but the marketing claims all 5, the gap between positioning and product is too large.

- [ ] Spotted this red flag? **Y / N**

---

### Red Flag Summary

| Red Flag | Spotted? | Severity |
|----------|----------|----------|
| 1. Vague "agentic" language | Y / N | |
| 2. Scripted demos only | Y / N | |
| 3. Cannot explain decision-making | Y / N | |
| 4. No tool use | Y / N | |
| 5. Deflection on hard questions | Y / N | |
| 6. Marketing Level 1 as Level 3-4 | Y / N | |

**Guidance:** 0-1 red flags is normal (no vendor is perfect). 2-3 red flags warrants serious scrutiny and follow-up demos with technical staff, not sales. 4+ red flags: this is agent washing. Walk away.

---

## Part 4: Scoring Rubric

Combine the Agent Litmus Test score with demo quality and red flags for a final vendor assessment.

| Category | Max Points | Vendor Score |
|----------|-----------|-------------|
| Agent Litmus Test (Part 1) | 20 | ___ |
| Demo Questions Answered with Evidence (Part 2) | 20 | ___ |
| Red Flags Absent (Part 3): 0 flags = 10, 1 = 8, 2 = 5, 3 = 3, 4+ = 0 | 10 | ___ |
| **Total** | **50** | **___** |

### How to score Demo Questions (Part 2)

Award points based on how the vendor answered across the 6 question categories:

| Response Quality | Points per Category (6 categories) |
|-----------------|-----------------------------------|
| Answered with live demo evidence | 3 |
| Answered with specific examples/data | 2 |
| Answered vaguely or theoretically | 1 |
| Deflected or could not answer | 0 |

**Max: 6 categories x 3 points = 18, rounded to 20 for weighting. Scale: (raw score / 18) x 20**

### Decision Thresholds

| Total Score | Decision |
|-------------|----------|
| 40-50 | **Strong candidate.** Proceed to proof-of-concept with confidence. |
| 30-39 | **Promising but gaps exist.** Run a targeted POC focused on the weak areas before committing. |
| 20-29 | **Significant concerns.** The product may work for limited use cases but is not the agentic platform it claims to be. Negotiate pricing accordingly. |
| 10-19 | **Agent washing likely.** The gap between marketing and capability is too large. Evaluate alternatives. |
| 0-9 | **Clear agent washing.** Do not proceed. |

---

## Part 5: Post-Demo Debrief Template

Complete this with your evaluation team within 24 hours of the demo.

**Vendor:** _______________
**Demo Date:** _______________
**Evaluators:** _______________
**Use Case Evaluated:** _______________

### Quick Assessment

| Question | Answer |
|----------|--------|
| Did the system complete any task fully autonomously during the demo? | Y / N |
| Did the vendor go off-script when asked? | Y / N |
| Could the vendor explain the system's decision-making? | Y / N |
| Did the system interact with external systems (APIs, databases)? | Y / N |
| Did the vendor show real production deployment data? | Y / N |

### Scores

| Category | Score |
|----------|-------|
| Agent Litmus Test | ___ / 20 |
| Demo Questions | ___ / 20 |
| Red Flags Absent | ___ / 10 |
| **Total** | **___ / 50** |

### Key Strengths

1. _______________
2. _______________
3. _______________

### Key Concerns

1. _______________
2. _______________
3. _______________

### Open Questions for Follow-Up

1. _______________
2. _______________
3. _______________

### Recommendation

- [ ] Proceed to POC
- [ ] Request follow-up demo (specify focus areas: _______________)
- [ ] Evaluate alternatives
- [ ] Do not proceed

### Notes

_______________

---

*Created by [Namish Saxena](https://namishsaxena.com) | [Enterprise AI Resources](https://github.com/namishsaxena/enterprise-ai-resources)*

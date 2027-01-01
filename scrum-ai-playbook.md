🤖 AI-Augmented Scrum Master Prompt Playbook

A standardized library of structured prompts built using Microsoft's 4-Part Prompt Framework (Goal + Context + Source + Expectations) to streamline backlog refinement, sprint retrospectives, risk mitigation, and executive reporting.
Governance & Data Privacy Note: All prompts are designed to use anonymized, non-proprietary project data to comply with enterprise AI security and responsible AI guidelines.

1. Backlog Refinement: Raw Notes to INVEST User Stories

Use Case: Convert unstructured stakeholder notes or meeting transcripts into sprint-ready User Stories with testable Gherkin Acceptance Criteria.
text
Act as a Senior Agile Product Owner and Scrum Master. Convert the following raw stakeholder notes into 3 well-formed User Stories following the INVEST criteria (Independent, Negotiable, Valuable, Estimable, Small, Testable).

For each story, include:
1. Story Title
2. User Story ("As a [role], I want [capability], so that [business value]")
3. 3–4 testable Gherkin Acceptance Criteria (Given / When / Then)
4. Potential edge cases, technical dependencies, or open questions for refinement

Raw Notes:
[Paste meeting notes or feature request here]
Use code with caution.

2. Sprint Planning: Dependency & Capacity Risk Analyzer

Use Case: Identify hidden cross-squad dependencies, single points of failure, or over-commitment before locking in the Sprint Goal.
text
Act as an Enterprise Agile Delivery Lead. Review the proposed Sprint Backlog and team capacity below. Identify:
1. Top 3 delivery risks or bottlenecks (e.g., skill silos, external dependencies, late QA handoffs)
2. Recommendations for re-sequencing work to protect the Sprint Goal
3. 3 targeted questions the Scrum Master should ask the squad before finalizing commitment

Proposed Sprint Scope & Capacity:
[Paste list of stories, story points, team availability, and known dependencies here]
Use code with caution.

3. Sprint Retrospective: Root-Cause & Experiment Synthesizer

Use Case: Group raw, anonymous team feedback into systemic themes and design measurable improvement experiments rather than generic action items.
text
Act as an Enterprise Agile Coach. Analyze the raw Sprint Retrospective feedback below:
1. Group the items into 3 systemic root-cause themes
2. Identify the single highest-leverage bottleneck impacting flow efficiency
3. Propose 2 concrete, time-boxed team experiments for the next sprint, each with a clear owner and measurable success metric

Raw Retrospective Notes:
[Paste anonymized Start/Stop/Continue or Mad/Sad/Glad notes here]
Use code with caution.

4. Sprint Review: Executive Stakeholder Digest

Use Case: Translate technical sprint metrics and completed tickets into a crisp, outcome-focused update for senior leadership.
text
Act as a Senior Scrum Master writing a Sprint Review summary for VPs and Product Leadership. 
Constraints:
- Keep it under 200 words
- Use scannable bullet points
- Focus on business outcomes and customer value rather than technical jargon
- Include a "Key Takeaways & Risk Mitigation" section for any carryover work

Sprint Data:
- Sprint Goal: [Insert Sprint Goal]
- Planned vs. Completed Points: [e.g., 28/34 pts]
- Key Features Delivered: [Insert completed stories]
- Carryover / Blockers & Mitigation: [Insert carryover items and unblock plan]
Use code with caution.

5. Impediment Resolution: Blocker Escalation Brief

Use Case: Structure a concise, high-urgency escalation message when an external dependency threatens the Sprint Goal.
text
Act as a Senior Scrum Master escalating a critical sprint blocker to an external engineering manager. Write a crisp, collaborative message (under 120 words) that states:
1. What is blocked and the business/sprint impact if unresolved
2. What troubleshooting the squad has already completed
3. The exact decision or action needed and target turnaround time

Blocker Details:
[Insert blocker summary, impacted story, and needed action]
Use code with caution.

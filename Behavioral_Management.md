# Behavioral and Management Interview Questions

These answers reflect my experience as an **SRE/DevOps engineer**, coordinating with senior engineers and guiding an **L2 support team**.

---

## 1. What do you do when things are not going in the right direction?

> “First, I remain calm and assess the situation using facts. I check the business impact, technical risks, logs, monitoring alerts and any recent changes. If the current approach is not working, I communicate the issue clearly, propose alternative options and involve the appropriate senior engineers or application owners.
>
> For production issues, my priority is to stabilize the service safely. After recovery, I conduct an RCA and identify preventive actions such as better monitoring, automation, documentation or configuration changes.”

### Key approach

**Assess → Stabilize → Communicate → Escalate → Resolve → RCA**

---

## 2. What if senior engineers do not approve your proposed direction?

> “I would not treat it as a personal disagreement. I would try to understand their concerns and present my proposal with technical evidence, including the expected benefits, risks, cost, rollback plan and test results.
>
> If another approach is selected, I support the team’s decision unless it creates a serious security, compliance or production risk. In that case, I document my concerns and escalate them through the correct channel. My objective is to achieve the best outcome for the platform, not simply to prove that my idea is correct.”

### Example

> “For an AKS infrastructure change, I would first validate it in a lower environment, collect monitoring results, document the rollback steps and then present the evidence to the senior engineers before requesting production approval.”

---

## 3. Have you managed or mentored junior team members?

> “Yes. I have coordinated and supported an L2 operations team. I helped them with incident troubleshooting, Kubernetes checks, application health validation, standard operating procedures and escalation criteria.
>
> I also encouraged the team to resolve known issues using runbooks, while complex infrastructure or production problems were escalated to the L3 or SRE team.”

> **Interview note:** Use **guided**, **mentored** or **coordinated** instead of saying you formally managed them, unless they directly reported to you.

---

## 4. What if junior team members do not listen to your instructions?

> “First, I speak with the person privately and try to understand the reason. The issue could be unclear instructions, lack of technical knowledge, workload pressure or disagreement with the proposed approach. I explain the expected outcome, priority and impact, and I give them an opportunity to share their view.
>
> After that, I clearly assign the task, timeline and acceptance criteria. If the same behavior continues and affects delivery or production support, I document the situation and involve the relevant manager. I prefer coaching first, followed by accountability.”

### Key approach

**Understand → Explain → Support → Set expectations → Follow up → Escalate if repeated**

---

## 5. How do you prioritize important and urgent tasks?

> “I prioritize tasks based on business impact, urgency, risk and dependencies. Production outages, security incidents and customer-impacting issues receive immediate attention. Time-sensitive releases or certificate expirations come next, followed by planned improvements, automation and routine operational work.”

### My prioritization model

| Category | Example | Action |
|---|---|---|
| Urgent and important | Production outage, security incident, failed critical deployment | Handle immediately |
| Important but not urgent | Platform upgrade, automation, capacity planning | Schedule and track |
| Urgent but lower impact | Routine request with a short deadline | Delegate or time-box |
| Neither urgent nor important | Low-value or duplicate request | Defer or remove |

### Short answer

> “I use an impact-and-urgency model. A production incident affecting users takes priority over planned work. I communicate the change in priorities to stakeholders, assign owners where possible and return to the planned tasks after stabilizing the service.”

---

## 6. How would you rate yourself from 1 to 10?

> “I would rate myself **8 out of 10**. I have strong hands-on experience in Azure, AKS, Kubernetes, Terraform, CI/CD, GitOps and production troubleshooting. I can independently handle complex incidents and automation work. I leave room for improvement because cloud and platform engineering continue to evolve, and I am currently strengthening my knowledge in AWS architecture, governance and EKS.”

> **Interview note:** Avoid answering **10 out of 10**, because it can suggest that you do not see any development areas.

---

## 7. One team member is willing to learn, while another has strong knowledge but does not perform. Whom would you remove?

> “I would not immediately remove either person. I would first identify why the knowledgeable employee is not performing. The reason could be unclear responsibilities, lack of motivation, workload, personal challenges or a mismatch between skills and assigned tasks. I would set clear and measurable expectations, provide support and review progress within an agreed period.
>
> At the same time, I would support the employee who is willing to learn through mentoring and structured tasks. If the knowledgeable employee repeatedly fails to deliver after receiving clear expectations, support and fair opportunities to improve, I would follow the organization’s performance-management process. The decision should be based on consistent evidence, not only technical knowledge or personal opinion.”

### Short answer

> “Knowledge is valuable, but consistent delivery, accountability and teamwork are equally important. I would coach both employees and establish clear expectations. Any final decision would be based on documented performance over time and the company’s process.”

---

# Additional Behavioral Questions

## 8. How do you handle conflict within a team?

> “I speak to the individuals separately first to understand the facts, and then bring them together to focus on the technical issue rather than personalities. I encourage evidence-based discussion using logs, test results, architecture standards or proof-of-concept outcomes. Once a decision is made, I document the owner and next steps.”

---

## 9. How do you handle pressure during a production incident?

> “I remain calm and follow a structured incident process. I confirm the impact, review alerts and recent changes, assign investigation areas, and keep stakeholders updated. The first target is safe service recovery. Detailed root-cause analysis and permanent corrective actions follow after stabilization.”

---

## 10. Tell me about a time you made a mistake.

> “If I make a mistake, I communicate it early rather than hiding it. I assess the impact, roll back or correct the change, and involve the required teams. After recovery, I document what happened and introduce preventive controls such as peer reviews, automated validation, lower-environment testing or deployment approvals.”

---

## 11. How do you delegate work?

> “I delegate based on task complexity, priority and the team member’s current capability. I clearly explain the expected output, deadline, dependencies and escalation path. For junior engineers, I provide checkpoints and guidance, but I avoid doing the entire task for them because they also need ownership and learning opportunities.”

---

## 12. How do you give feedback to a junior engineer?

> “I provide feedback privately, respectfully and with specific examples. I explain the impact of the behavior or technical issue and agree on a clear improvement action. I also recognize what the person did well, because feedback should support improvement rather than create fear.”

---

## 13. How do you handle a team member’s repeated mistake?

> “First, I verify whether the process and documentation are clear. I explain the issue, provide training and update the runbook if required. If the mistake happens again, I establish stronger checkpoints or peer review. If it continues despite sufficient support, I document it and involve the manager.”

---

## 14. How do you manage multiple stakeholders?

> “I align them based on business impact, risk and agreed priorities. I provide concise updates covering the current status, impact, actions, owner and expected next update. If stakeholders have conflicting priorities, I ask the responsible product or service owner to confirm the final business priority.”

---

## 15. What is your management style?

> “My style is collaborative and outcome-focused. I provide clear expectations and support, but I also encourage team members to take ownership. During normal work, I focus on mentoring and continuous improvement. During critical incidents, I become more structured and direct because responsibilities, communication and decisions need to be clear.”

---

## 16. How do you motivate your team?

> “I connect tasks to their real impact, give people ownership and recognize good contributions. I also provide learning opportunities through troubleshooting sessions, runbooks, automation work and knowledge sharing. People are usually more motivated when expectations are clear and they can see their progress.”

---

## 17. How do you handle an underperforming employee?

> “I first identify whether the problem is related to skills, clarity, resources, workload or motivation. Then I agree on measurable expectations, provide coaching and review progress regularly. If there is no improvement after reasonable support, I document the facts and follow the formal management process.”

---

## 18. How do you communicate bad news or a delay?

> “I communicate it early and transparently. I explain what happened, the business impact, what has already been completed, the recovery plan and the revised timeline. I avoid blaming individuals and focus on facts, ownership and the next action.”

---

## 19. What if you disagree with your manager?

> “I respectfully explain my concern using technical evidence and describe the risks and alternatives. Once the manager makes an informed decision, I support it professionally. However, if the decision creates a serious security, compliance or production risk, I document the concern and use the appropriate escalation process.”

---

## 20. Why should we consider you for a leadership role?

> “Along with my technical experience in cloud, Kubernetes, Terraform, CI/CD and production support, I have experience guiding an L2 team and coordinating incidents across different teams. I remain hands-on, communicate clearly and focus on automation, reliability and team development. I can connect technical actions with business impact and help the team deliver consistently.”

---

# Final Combined Answer

> “My management style is collaborative, structured and outcome-focused. I have experience guiding an L2 support team, helping them troubleshoot incidents, follow runbooks and understand when escalation is required. When I face disagreement, underperformance or resistance, I first understand the reason, communicate expectations clearly and provide support. If the issue continues, I document it and follow the appropriate escalation process. During production incidents, I remain calm, prioritize business impact and service restoration, and complete an RCA with preventive actions after recovery.”

---

## Positioning Note

The answers position my L2 experience as **guiding, mentoring and coordinating**, which is credible without overstating formal people-management authority. They also reflect practical SRE methods including incident prioritization, rollback planning, runbooks, measurable expectations, escalation and RCA.

# SOC L1 Alert Triage — From Events to Real Threat Detection 🛡️

In any modern Security Operations Center (**SOC**), alerts are the heartbeat of security monitoring. Every suspicious login, phishing email, malware execution, or data exfiltration attempt eventually becomes an alert for analysts to investigate.

This room focuses on how **SOC L1 analysts** perform alert triage, prioritise incidents, and distinguish between legitimate threats and harmless noise using a SIEM dashboard. 🚨

Lab Link: [https://tryhackme.com/room/socl1alerttriage/](https://tryhackme.com/room/socl1alerttriage/) 

---

# Task 1 — Introduction

A SOC analyst may deal with hundreds of alerts daily. Without proper triage and prioritisation, critical attacks could easily go unnoticed.

This room introduces:

* Alert lifecycle
* Alert properties
* Prioritisation logic
* Triage workflow
* SOC analyst responsibilities

The dashboard provided in the room simulates a real-world SIEM environment where analysts investigate incoming alerts.

---

# Task 2 — Events and Alerts

Before an alert exists, an event must first occur.

Examples:

* User login
* File download
* PowerShell execution
* VPN connection
* Malware execution

These events are logged by systems like:

* Operating Systems
* Firewalls
* Cloud providers
* EDR solutions

The logs are then forwarded into platforms like:

* SIEM
* SOAR
* EDR/NDR dashboards

The SOC does not manually review millions of raw logs. Instead, detection rules convert suspicious activity into alerts that analysts can investigate efficiently.

---

## Common Alert Management Platforms

| Solution | Examples                        |
| -------- | ------------------------------- |
| SIEM     | Splunk ES, Elastic              |
| EDR/NDR  | Microsoft Defender, CrowdStrike |
| SOAR     | Cortex SOAR, Splunk SOAR        |
| ITSM     | Jira, TheHive                   |

---

## SOC L1 Responsibilities

SOC L1 analysts:

* Review alerts
* Validate suspicious activity
* Separate false positives from real threats
* Escalate confirmed attacks to L2 teams

L2 analysts:

* Perform deeper investigation
* Contain and remediate attacks

SOC engineers:

* Improve detection logic
* Ensure alerts contain useful context

SOC managers:

* Track analyst efficiency and response quality

---

## Enumerating the Dashboard Alerts

We first accessed the SIEM dashboard and reviewed the active alerts present in the queue. This helps analysts understand incoming threats and current workload distribution.

The dashboard showed 5 active alerts waiting for triage.

![1](SOCJr5/1.png)

---

# Task 3 — Alert Properties

Every alert contains important metadata required for investigation.

---

## Important Alert Fields

| Property    | Purpose                           |
| ----------- | --------------------------------- |
| Alert Time  | When the alert triggered          |
| Alert Name  | Summary of suspicious activity    |
| Severity    | Threat criticality                |
| Status      | Investigation progress            |
| Verdict     | True Positive or False Positive   |
| Assignee    | Responsible analyst               |
| Description | Explanation of detection logic    |
| Fields      | Technical evidence and indicators |

---

## Example Investigation

The room included an alert named:

> Unusual VPN Login Location

While this initially looked suspicious, the investigation confirmed it was a legitimate login, making it a **False Positive**.

The user involved was:

```text
M.Clark
```

This demonstrates why analysts must validate context before escalating incidents. Many legitimate activities can resemble malicious behaviour.

---

# Task 4 — Alert Prioritisation

SOC analysts cannot randomly pick alerts.

Proper prioritisation ensures dangerous threats are investigated first.

---

## Standard Prioritisation Workflow

### 1. Filter Existing Assignments

Avoid duplicate investigations by checking whether another analyst already owns the alert.

### 2. Sort by Severity

Critical alerts receive immediate attention because they often indicate active compromise or major impact.

Priority order:

```text
Critical → High → Medium → Low
```

### 3. Sort by Time

Older alerts are investigated before newer ones because attackers may already be progressing deeper into the environment.

---

## Assigning the Highest Priority Alert

We selected the highest priority alert and changed its status to:

```text
In Progress
```

The selected alert was:

```text
Potential Data Exfiltration
```

Data exfiltration alerts are highly dangerous because they may indicate attackers stealing sensitive corporate information from the network.

---

# Task 5 — Alert Triage

This is the core SOC workflow where analysts validate whether suspicious activity is malicious or benign.

---

# Initial Actions

Before investigation begins, analysts should:

* Assign the alert to themselves
* Change status to `In Progress`
* Review alert description
* Identify key indicators

This prevents confusion and ensures accountability during investigations.

---

# Investigation Methodology

During triage, analysts should:

1. Identify affected systems/users
2. Understand the suspicious activity
3. Review surrounding logs/events
4. Validate indicators using threat intelligence

Some SOCs provide:

* Playbooks
* Runbooks
* Investigation guides

These standardise investigations and reduce analyst errors.

---

# First Priority Alert Investigation

The first high-priority alert involved suspicious data transfer activity that resembled potential exfiltration.

During investigation, surrounding activity indicated the behaviour was linked to heavy Zoom usage rather than malicious data theft.

The final flag received:

```text
THM{looks_like_lots_of_zoom_meetings}
```

This highlights an important SOC lesson:
Large network traffic does not always equal malicious exfiltration. Context matters. 📊

![2](SOCJr5/2.png)

---

# Second Priority Alert Investigation

The second alert involved suspicious phishing-related behaviour.

The investigation confirmed the user interacted with a malicious phishing attempt, making this a legitimate security concern.

Final flag:

```text
THM{how_could_this_user_fall_for_it?}
```

Phishing remains one of the most successful attack vectors because users can still fall victim even with security awareness training.

![3](SOCJr5/3.png)

---

# Third Priority Alert Investigation

The third alert involved suspicious GitHub-related activity.

At first glance, downloads or connections to GitHub may appear risky because attackers often host payloads there. However, developers legitimately use GitHub daily.

The investigation concluded the activity was legitimate developer behaviour.

Final flag:

```text
THM{should_we_allow_github_for_devs?}
```

This demonstrates another key SOC challenge:
Developer activity frequently overlaps with attacker tradecraft, increasing false positives. 💻

![4](SOCJr5/4.png)

---

# Final Thoughts

This room provides an excellent introduction to real-world SOC alert handling workflows.

Key takeaways:

* Alerts originate from suspicious log events
* Prioritisation is critical in busy SOC environments
* Not every suspicious event is malicious
* Contextual investigation is essential
* Proper triage prevents escalation fatigue

For beginners entering blue teaming or SOC operations, understanding alert triage is foundational knowledge before moving into:

* Incident response
* Threat hunting
* Detection engineering
* Malware analysis
* DFIR

---

# Conclusion

SOC alert triage is not just clicking buttons inside a SIEM dashboard. It is a process of analytical thinking, contextual validation, and risk assessment.

A good L1 analyst learns how to:

* Stay methodical
* Investigate carefully
* Avoid assumptions
* Escalate only verified threats

Even simple-looking alerts can uncover major compromises — or turn out to be harmless business activity.

That balance is what makes SOC operations both challenging and essential. 🔍🔥

---

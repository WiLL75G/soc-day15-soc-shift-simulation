# Mock SOC Shift Simulation, Capstone

A tabletop Tier 1 SOC shift simulation focused on alert triage, cross alert correlation, containment, escalation, and end of shift handover.

![SOC Shift Simulation Flow](./screenshots/00_architecture.png)

## At a Glance

| Field | Detail |
| --- | --- |
| Exercise Type | Tabletop SOC shift simulation, capstone |
| Shift Window | 08:00 to 16:00 |
| Alerts Handled | 3, one critical and two high |
| Disposition | 1 contained at Tier 1, 1 escalated to Tier 2, 1 escalated to IR |
| Compromised Host | 192.168.1.10 |
| Threat Infrastructure | 185.220.101.45, identified in the scenario as a Tor exit node |
| Key Finding | Shared indicators connected three alerts into one correlated incident scenario |

## What This Is

This is a scenario based shift exercise, not a live incident.

The alerts, hosts, timings, and incident details are constructed. The goal is to exercise Tier 1 SOC reasoning across an entire shift rather than investigate one isolated alert.

The workflow focuses on:

1. Triaging each alert independently.
2. Recording useful indicators.
3. Containing confirmed threats where appropriate.
4. Comparing new alerts with earlier activity.
5. Updating incident scope when evidence overlaps.
6. Escalating with clear investigation notes.
7. Producing an end of shift handover that separates completed actions from unresolved questions.

The central lesson is simple:

**An alert can be handled correctly on its own and still be misunderstood if earlier evidence is forgotten.**

## Shift Start

![Reports Folder](./screenshots/01_reports_folder.png)

The shift begins at 08:00 with the alert queue reviewed and investigation resources prepared.

Four reports support the exercise:

```text
alert1_ssh_brute_force.md
alert2_phishing_email.md
alert3_suspicious_ip.md
end_of_shift_report.md
```

These reports preserve the individual alert findings and the final handover so evidence from earlier investigations remains available when later alerts arrive.

## Alert 1: SSH Brute Force, 08:14

**Alert ID:** SOC-2026-001  
**Severity:** High

Scenario evidence:

```text
47 failed SSH attempts
Source IP: 185.220.101.45
1 successful SSH login
Affected host: 192.168.1.10
```

The failed attempts establish repeated password guessing activity.

The successful authentication changes the investigation. The scenario defines the login as successful access to `192.168.1.10`, so the host is treated as compromised rather than treating the activity as an unsuccessful brute force attempt.

### Action

```text
Source IP blocked
Host isolated
Escalated to Tier 2
Triage findings documented
```

The source IP is also recorded for later correlation rather than disappearing when the alert is closed or escalated.

Threat intelligence enrichment identifies `185.220.101.45` as a Tor exit node in the scenario. That information provides infrastructure context, but Tor usage alone does not identify a specific attacker.

## Alert 2: Phishing Email, 10:32

**Alert ID:** SOC-2026-002  
**Severity:** High

Scenario evidence:

```text
Spoofed sender: security@paypal.com
Sending IP: 185.220.101.45
Credential harvesting link: secure-login-verify.com
```

### Action

```text
Email quarantined
Domain blocked
Contained at Tier 1
```

The important finding is not simply that the email is suspicious.

The sending IP matches the source IP recorded during Alert 1.

```text
Alert 1: 185.220.101.45
Alert 2: 185.220.101.45
```

That shared infrastructure gives the analyst a reason to correlate the two alerts and widen the investigation.

It does not independently prove that the same human operator generated both events. It establishes an overlap that should not be ignored.

## Alert 3: Command and Control and Data Exfiltration, 14:47

**Alert ID:** SOC-2026-003  
**Severity:** Critical

Scenario evidence:

```text
Host: 192.168.1.10
External command and control over HTTPS
2.3 MB outbound transfer
```

The scenario defines the outbound transfer as data exfiltration over the command and control channel.

### Action

```text
Escalated to Incident Response
Incident treated as active
```

The correlation point is now the internal host.

`192.168.1.10` is the same host defined as compromised during Alert 1.

```text
08:14
192.168.1.10 compromised

14:47
192.168.1.10 communicating with C2
2.3 MB exfiltrated
```

Alert 3 therefore changes the scope of the earlier investigation.

The morning authentication compromise can no longer be viewed only as an isolated credential attack. Within the constructed scenario, later activity shows the same compromised host participating in command and control and exfiltration.

The activity between those timestamps becomes an important unanswered investigation window for the receiving IR team.

## Cross Alert Correlation

![End of Shift Report](./screenshots/02_shift_summary.png)

![Handover Notes](./screenshots/03_handover_notes.png)

Two primary relationships connect the scenario.

### Infrastructure Correlation

```text
Alert 1
185.220.101.45
        |
        v
Alert 2
185.220.101.45
```

The same source infrastructure appears in the SSH and phishing scenarios.

### Host Correlation

```text
Alert 1
192.168.1.10 compromised
        |
        v
Alert 3
192.168.1.10 contacts C2
and transfers 2.3 MB
```

The same internal host appears in the initial compromise and later post compromise activity.

Together, these overlaps justify treating the alerts as a correlated incident scenario rather than three completely independent tickets.

```text
185.220.101.45
        |
        +---- 08:14 ---- SSH password guessing
        |                 successful authentication
        |                 192.168.1.10 compromised
        |
        +---- 10:32 ---- Phishing email
        |                 secure-login-verify.com
        |
192.168.1.10
        |
        +---- 14:47 ---- HTTPS C2
                          2.3 MB exfiltrated
```

The value of the exercise is not simply finding another malicious indicator.

It is retaining earlier evidence long enough to recognize when a later alert changes the meaning of an earlier one.

## Alert Summary

| Alert ID | Time | Severity | Description | Disposition |
| --- | --- | --- | --- | --- |
| SOC-2026-001 | 08:14 | High | SSH password guessing with successful authentication | Escalated to Tier 2 |
| SOC-2026-002 | 10:32 | High | Phishing email with credential harvesting link | Contained at Tier 1 |
| SOC-2026-003 | 14:47 | Critical | HTTPS C2 and scenario defined data exfiltration | Escalated to IR |

## Campaign Timeline

| Time | Event | Action |
| --- | --- | --- |
| 08:14 | 47 failed SSH attempts from 185.220.101.45 | Source IP blocked |
| 08:14 | Successful SSH login to 192.168.1.10 | Host isolated and escalated to Tier 2 |
| 10:32 | Phishing email associated with the same source IP | Email quarantined and domain blocked |
| 14:47 | 192.168.1.10 communicates with C2 and transfers 2.3 MB | IR team activated |

## Master IOC Table

| Type | Value | Appears In | Investigation Context |
| --- | --- | --- | --- |
| IP address | 185.220.101.45 | Alerts 1 and 2 | Shared infrastructure, identified as Tor exit node |
| Domain | secure-login-verify.com | Alert 2 | Credential harvesting domain in the scenario |
| Email | attacker@secure-login-verify.com | Alert 2 | Associated with phishing scenario |
| Internal host | 192.168.1.10 | Alerts 1 and 3 | Compromised host with later C2 activity |
| Data volume | 2.3 MB outbound | Alert 3 | Scenario defined exfiltration over C2 |

The most important entries are not necessarily the ones with the strongest reputation.

They are the indicators that connect one investigation to another.

## MITRE ATT&CK Mapping

Because this is a constructed tabletop scenario, the mappings below describe behaviors explicitly defined in the exercise.

| Tactic | Technique | ID | Alert |
| --- | --- | --- | --- |
| Credential Access | Brute Force: Password Guessing | T1110.001 | 1 |
| Initial Access | Valid Accounts | T1078 | 1 |
| Initial Access | Phishing: Spearphishing Link | T1566.002 | 2 |
| Command and Control | Application Layer Protocol: Web Protocols | T1071.001 | 3 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 | 3 |

### Mapping Rationale

**T1110.001 Password Guessing**

Alert 1 explicitly defines repeated SSH password attempts.

**T1078 Valid Accounts**

Alert 1 defines a successful SSH authentication following the password guessing activity.

**T1566.002 Spearphishing Link**

Alert 2 explicitly includes a credential harvesting link to `secure-login-verify.com`.

**T1071.001 Web Protocols**

Alert 3 explicitly defines command and control communication over HTTPS.

**T1041 Exfiltration Over C2 Channel**

Alert 3 defines the 2.3 MB outbound transfer as exfiltration over the established command and control channel.

The mapping is intentionally limited to behavior actually defined by the scenario.

## Analyst Findings

Three alerts were triaged during the simulated shift.

The investigation identified two important correlations:

```text
185.220.101.45
Shared between Alerts 1 and 2

192.168.1.10
Shared between Alerts 1 and 3
```

The scenario defines `192.168.1.10` as compromised after successful SSH authentication at 08:14.

Later activity from the same host includes HTTPS command and control and 2.3 MB of scenario defined data exfiltration.

The phishing alert introduces another access method associated with infrastructure already observed during the SSH investigation.

These overlaps support treating the three alerts as one correlated incident scenario and escalating the later critical activity to Incident Response.

The incident remains active at handoff.

## Actions Taken During the Shift

```text
Source IP 185.220.101.45 blocked
Host 192.168.1.10 isolated
Phishing email quarantined
secure-login-verify.com blocked
Tier 2 escalation completed
Incident Response escalation completed
End of shift handover prepared
```

These are actions defined and documented as part of the tabletop exercise.

## What Was Handed Off

The Tier 2 escalation contains the SSH compromise findings and records that host isolation was already applied in the scenario.

The IR escalation contains the later command and control and exfiltration activity.

The end of shift report preserves the cross alert relationships and clearly marks the incident as active rather than resolved.

### Priority Questions for the Next Analyst

```text
1. Perform deeper forensic investigation of 192.168.1.10.

2. Determine what data was included in the 2.3 MB transfer.

3. Review other internal hosts for communication with related infrastructure.

4. Review SSH authentication activity across the environment.

5. Investigate activity between the 08:14 compromise and 14:47 exfiltration event.
```

A useful handover should communicate both what is known and what remains unresolved.

## What This Capstone Demonstrates

### Full Shift Workflow

The project moves beyond a single alert and follows activity from shift start through final handover.

### Independent Alert Triage

Each alert is investigated on its own evidence before correlation changes the wider incident scope.

### Cross Alert Correlation

Indicators recorded during earlier investigations are compared with later alerts rather than being forgotten after disposition.

### Containment and Escalation

The exercise distinguishes Tier 1 containment from cases requiring Tier 2 or Incident Response involvement.

### Scope Reassessment

Later evidence changes how earlier alerts are understood.

### Documentation

Individual reports and the final shift report preserve findings, actions, indicators, and unanswered questions for the next analyst.

## Lessons Learned

The strongest lesson from this capstone is that **correctly closing individual alerts is not the same as understanding the incident**.

Alert 1 introduces infrastructure and a compromised host.

Alert 2 repeats the infrastructure.

Alert 3 repeats the host.

Those relationships only become visible when evidence from earlier alerts remains available for comparison.

The ATT&CK review also reinforced another lesson: a technique should map to something explicitly demonstrated or defined in the scenario. An alert category alone is not enough evidence for a specific subtechnique.

The same discipline applies to correlation.

A shared indicator is a reason to investigate a relationship. It is not automatically proof of the same human operator.

## What I Would Improve

I would add a screenshot showing the individual alert triage notes so the reasoning behind each disposition is visible alongside the consolidated shift report.

I would also introduce an unrelated fourth alert into a future version of the exercise. That would make correlation harder because the analyst would need to distinguish genuinely connected activity from an alert that only happened during the same shift.

Finally, I would add more telemetry between the initial compromise and the later C2 activity. Process creation, authentication, network, and file activity would make it possible to investigate what happened during the six hour evidence gap rather than leaving that period entirely to the handoff.

## Repository Structure

```text
.
├── README.md
├── reports/
│   ├── alert1_ssh_brute_force.md
│   ├── alert2_phishing_email.md
│   ├── alert3_suspicious_ip.md
│   └── end_of_shift_report.md
└── screenshots/
    ├── 00_architecture.png
    ├── 01_reports_folder.png
    ├── 02_shift_summary.png
    └── 03_handover_notes.png
```

## Analyst Conclusion

This tabletop capstone demonstrates how a Tier 1 analyst can move from individual alert triage to cross alert incident reasoning.

The important finding is not that one shared IP proves one attacker.

It is that evidence from separate alerts begins to overlap.

The source infrastructure connects the SSH and phishing investigations. The compromised host connects the SSH compromise with later command and control and exfiltration activity.

That overlap changes the scope of the shift and provides a defensible reason to correlate the alerts, preserve the incident as active, and hand the investigation to the appropriate teams with clear evidence and unanswered questions.

---

## Author

William Gokah

SOC Analyst Portfolio

[![LinkedIn](https://img.shields.io/badge/LinkedIn-WilliamInCyber-blue?style=flat&logo=linkedin)](https://linkedin.com/in/WilliamInCyber) [![X](https://img.shields.io/badge/X-WilliamInCyber-black?style=flat&logo=x)](https://x.com/WilliamInCyber)

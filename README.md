# Riverside Health: HIPAA Security Risk Assessment

![Type](https://img.shields.io/badge/Type-GRC%20Portfolio%20Project-blue)
![Framework](https://img.shields.io/badge/Framework-HIPAA%20Security%20Rule-green)
![Industry](https://img.shields.io/badge/Industry-Healthcare-red)
![Duration](https://img.shields.io/badge/Duration-3%20Days-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A simulated Governance, Risk, and Compliance (GRC) risk assessment for a fictional regional healthcare provider, built as a portfolio project for entry-level GRC, IT risk, and cybersecurity compliance roles.

> **Disclaimer:** Riverside Health is a fictional organization created for educational and portfolio purposes. All interview responses, weaknesses, ratings, and findings are simulated. This is **not** a real security assessment, HIPAA audit, legal determination, or certification of compliance.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Organization Background](#organization-background)
3. [Methodology](#methodology)
4. [Day 1: Assets](#day-1--understanding-the-organization-and-its-assets)
5. [Day 2: Interview and Weaknesses](#day-2--it-manager-interview-and-weakness-identification)
6. [Day 3: Risk Scoring](#day-3--risk-assessment-and-risk-scoring)
7. [Top Three Risks](#top-three-risks)
8. [Risk Treatment Recommendations](#risk-treatment-recommendations)
9. [Senior Analyst Feedback](#senior-analyst-feedback)
10. [HIPAA Considerations](#hipaa-considerations)
11. [Limitations and Next Steps](#limitations-and-next-steps)
12. [Skills Demonstrated](#skills-demonstrated)
13. [What I Learned](#what-i-learned)
14. [Interview Talking Points](#how-i-would-explain-this-project-in-an-interview)
15. [Repository Structure](#repository-structure)

---

## Project Overview

| | |
|---|---|
| **Project type** | Governance, Risk & Compliance (GRC) |
| **My role** | Junior GRC Analyst |
| **Industry** | Healthcare |
| **Framework** | HIPAA Security Rule |
| **Duration** | 3 days |

**Objective:** Identify cybersecurity weaknesses, understand which business assets could be affected, evaluate the resulting risks, and recommend security improvements.

**What I did:** Worked through a simulated IT manager interview, documented security findings, wrote risk statements, assigned likelihood and impact ratings, and prioritized risks by score.

---

## Organization Background

Riverside Health is a fictional regional healthcare provider operating several outpatient clinics. It must follow HIPAA requirements to protect electronic Protected Health Information (ePHI). The assessment focuses on the **confidentiality, integrity, and availability** of sensitive information and healthcare systems.

| Asset | Business Purpose |
|---|---|
| Staff laptops | Used by employees for daily work |
| Email system | Internal and external communication |
| Electronic Health Record (EHR) | Stores and manages patient records |
| Patient portal | Allows patients to access healthcare information |
| Billing vendor | Third-party provider handling billing information |

---

## Methodology

Risks were scored with a simple 1 to 3 scale for likelihood and impact.

**Risk Score = Likelihood × Impact** (range 1 to 9; higher means more urgent)

| Likelihood | Description |
|:-:|---|
| 1 | Unlikely |
| 2 | Possible |
| 3 | Likely |

| Impact | Description |
|:-:|---|
| 1 | **Minor**: small disruption, easy to fix |
| 2 | **Serious**: real cost or disruption |
| 3 | **Severe**: patient care stops, HIPAA-related exposure, or significant financial loss |

> The ratings are preliminary and illustrative, based on a simulated interview. They are not verified incident data or measured probabilities.

---

## Day 1: Understanding the Organization and Its Assets

**Objective:** Understand the technology environment and identify the systems that matter most to daily operations.

- **EHR system:** critical for doctors accessing patient records and supporting patient care. An outage could prevent clinicians from reaching patient information.
- **Email system:** used for staff communication and business operations.
- **Staff laptops:** used to access company systems and potentially store sensitive information.
- **Patient portal:** lets patients access their healthcare information.
- **Third-party billing vendor:** processes patient and billing information, so it was flagged as an area to investigate.

**Deliverable:** Initial asset inventory and understanding of the technology environment. See [`docs/01-asset-inventory.md`](docs/01-asset-inventory.md).

---

## Day 2: IT Manager Interview and Weakness Identification

I interviewed the IT Manager (Marcus) in a simulated session to understand current security practices.

### Weaknesses Identified

| # | Security Weakness | Asset Affected |
|:-:|---|---|
| 1 | Some employees reuse passwords | Staff accounts, email, and EHR |
| 2 | Multifactor authentication (MFA) is not enabled consistently | EHR and email |
| 3 | Former employees' accounts are not always disabled quickly | Company systems and user accounts |
| 4 | The billing vendor's security has not been reviewed recently | Patient and billing information |
| 5 | Some staff laptops are not encrypted | Staff laptops and patient information |
| 6 | Backups have not been tested recently | EHR and patient records |

### Risk Statements

1. **Password reuse:** If employees reuse passwords, attackers could gain access to their accounts and potentially steal sensitive patient information.
2. **Inconsistent MFA:** If MFA is not enabled consistently, attackers could access the EHR or email using stolen passwords, putting patient information at risk.
3. **Former employee access:** If former employees' accounts are not disabled quickly, they could still access company systems and view or steal confidential patient information.
4. **Third-party vendor security:** If the billing vendor's security has not been reviewed recently, weaknesses in its systems could expose patient and billing information.
5. **Unencrypted laptops:** If laptops are not encrypted, someone who steals or finds a lost laptop could access sensitive patient information stored on it.
6. **Untested backups:** If ransomware locks our systems and backups have not been tested, we may not be able to restore patient records, stopping or delaying patient care.

**Deliverable:** Interview notes, six weaknesses, affected assets, and six risk statements. See [`docs/02-interview-and-risk-statements.md`](docs/02-interview-and-risk-statements.md).

---

## Day 3: Risk Assessment and Risk Scoring

### Completed Risk Register

| ID | Weakness / Risk | Asset Affected | Likelihood | Impact | Score |
|---|---|---|:-:|:-:|:-:|
| R-01 | Employees reuse passwords | Staff accounts, EHR, email | 3 | 3 | **9** |
| R-02 | MFA is not enabled consistently | EHR and email | 3 | 3 | **9** |
| R-03 | Former employee accounts are not disabled quickly | User accounts and company systems | 2 | 3 | **6** |
| R-04 | Billing vendor security has not been reviewed | Patient and billing data | 2 | 3 | **6** |
| R-05 | Some laptops are not encrypted | Staff laptops and patient information | 2 | 3 | **6** |
| R-06 | Backups have not been tested recently | EHR and patient records | 2 | 3 | **6** |

The register is also available as a spreadsheet-friendly file: [`risk-register/risk-register.csv`](risk-register/risk-register.csv).

### Heat Map

| Likelihood \ Impact | 1 Minor | 2 Serious | 3 Severe |
|---|:-:|:-:|:-:|
| **3 Likely** | | | R-01, R-02 (9) |
| **2 Possible** | | | R-03, R-04, R-05, R-06 (6) |
| **1 Unlikely** | | | |

---

## Top Three Risks

### 🔴 1. Password Reuse (Score 9/9)
Reused passwords let attackers use one compromised credential to reach multiple accounts.

**Recommended actions:** enforce unique passwords, strengthen password policy, provide security awareness training, monitor for compromised credentials.

### 🔴 2. Inconsistent Multifactor Authentication (Score 9/9)
Without consistent MFA, stolen passwords could allow unauthorized access to sensitive systems.

**Recommended actions:** require MFA for staff accounts, prioritize EHR and email, protect remote and privileged access, review MFA coverage regularly.

### 🟠 3. Former Employee Account Access (Score 6/9)
Former employees may retain access to company systems if accounts are not disabled promptly.

**Recommended actions:** create a formal offboarding procedure, require HR to notify IT immediately when employees leave, disable accounts promptly, conduct regular user access reviews.

> **Note:** Four risks scored 6, so the third position is a preliminary prioritization choice. Vendor security, laptop encryption, and backup testing also require attention.

---

## Risk Treatment Recommendations

| Risk | Recommended Security Control |
|---|---|
| Password reuse | Strong password policy and unique passwords |
| Missing MFA | Consistent MFA enforcement |
| Former employee access | Formal account deprovisioning process |
| Vendor security | Vendor risk assessment and Business Associate Agreement (BAA) review |
| Unencrypted laptops | Full-disk encryption |
| Untested backups | Regular backup restoration testing |

---

## Senior Analyst Feedback

A simulated senior GRC analyst reviewed the risk register.

**Strengths**
- Identified important healthcare security weaknesses
- Connected weaknesses to business assets
- Wrote understandable risk statements
- Applied a consistent likelihood and impact scoring method
- Prioritized risks for management attention
- Recommended practical remediation actions

**Areas for improvement: additional risks to investigate**
- Phishing attacks targeting employees
- Patient portal authentication weaknesses
- Privileged account management
- Security monitoring and incident detection
- Vulnerability and patch management
- Disaster recovery and clinical downtime procedures

---

## HIPAA Considerations

The project considers the HIPAA Security Rule and its focus on protecting ePHI. Relevant areas include:

- Access control
- Person or entity authentication
- Audit controls
- Security awareness and training
- Security incident procedures
- Contingency planning
- Evaluation of security measures
- Business associate oversight

Official reference: [HHS: HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html)

This is an introductory risk assessment exercise, not a formal HIPAA compliance audit or legal determination.

---

## Limitations and Next Steps

The senior analyst's recommended next steps, which would be needed for a real engagement:

1. Validate findings with evidence (configuration reviews, logs, policy documents) rather than interview statements alone
2. Identify a risk owner for each risk
3. Establish remediation deadlines
4. Reassess residual risk after controls are implemented
5. Expand scope to the additional risk areas listed above

---

## Skills Demonstrated

| Skill | What I Practiced |
|---|---|
| Risk Identification | Identifying cybersecurity weaknesses |
| Asset Management | Connecting risks to affected systems |
| Risk Analysis | Evaluating likelihood and impact |
| Risk Scoring | Calculating risk scores |
| Risk Prioritization | Identifying risks requiring management attention |
| Risk Treatment | Recommending security improvements |
| HIPAA Awareness | Understanding healthcare information security concerns |
| Third-Party Risk | Identifying vendor security concerns |
| Documentation | Creating a structured risk register |
| Communication | Summarizing findings for management |

---

## What I Learned

GRC is not just about identifying cybersecurity problems. It is about understanding how those problems affect an organization, its information, its employees, and its ability to operate. Through this project I learned to:

- Identify weaknesses through interviews
- Determine which assets are affected
- Turn weaknesses into clear risk statements
- Evaluate likelihood and impact
- Prioritize risks using a risk register
- Recommend practical security improvements
- Communicate risks in language management can understand

---


## Repository Structure

```
riverside-health-grc-risk-assessment/
├── README.md
├── LICENSE
├── docs/
│   ├── 01-asset-inventory.md
│   └── 02-interview-and-risk-statements.md
└── risk-register/
    └── risk-register.csv
```

## Deliverables

- Organization and asset overview
- Simulated IT manager interview
- Six identified security weaknesses
- Six risk statements
- Completed risk register
- Likelihood and impact scoring
- Top three risk priorities
- Risk treatment recommendations
- Senior analyst feedback
- HIPAA security considerations

---


# Day 10 (GRC): ISO 27001 and the Statement of Applicability

**Goal of these notes:** be able to explain ISO 27001, the ISMS, Clauses 4-10 vs Annex A, the 93 controls, the Statement of Applicability (SoA), and how a Day 4 IDOR finding maps to a control.

---

## 1. The big picture

A company stores customer names, emails, passwords, payment details and documents. If someone hacks it, an antivirus or a firewall alone would not have been enough. The company needs a **complete system for managing information security**. That is what ISO 27001 describes.

## 2. What is ISO 27001?

ISO/IEC 27001 is an international standard that tells an organization how to **establish, implement, maintain and continually improve** an **Information Security Management System (ISMS)**.

| Part of the name | Meaning |
|---|---|
| ISO | International Organization for Standardization |
| 27001 | The standard number |
| Information security | Protecting information from unauthorized access, modification, disclosure or loss |
| Management system | An organized way of managing something |

**It is not a tool.** Tools help you perform security activities. ISO 27001 helps an organization manage security as a whole.

| Tool | What it does |
|---|---|
| Burp Suite | Tests web applications |
| Nmap | Discovers network services |
| SIEM | Monitors security events |
| Antivirus | Detects malicious files |
| **ISO 27001** | **Sets up the management system around all of these** |

## 3. What is an ISMS?

An ISMS is not a single software application. It is a collection of policies, procedures, processes, people and responsibilities, security controls, risk assessments, and monitoring and improvement activities.

```
ISMS = People + Policies + Processes + Controls + Improvement
```

**Example: a college student portal**

| ISMS element | Example |
|---|---|
| Policy | Students must use secure passwords |
| Procedure | How to create and remove employee accounts |
| Process | Reviewing access permissions every semester |
| Control | Multi-factor authentication |
| Responsibility | The IT administrator manages user access |
| Evidence | Login logs and access review records |

**Interview answer:** "An Information Security Management System is an organized framework of policies, procedures, processes and security controls used by an organization to protect its information assets and manage security risks."

## 4. The CIA triad

| Letter | Meaning | College exam portal example | Memory trick |
|---|---|---|---|
| **C**onfidentiality | Only authorized people can access information | Students cannot see another student's private results | Keep it secret |
| **I**ntegrity | Information stays accurate and unaltered | Nobody can secretly change your marks | Keep it correct |
| **A**vailability | Information is available when needed | You can open the portal when results come out | Keep it accessible |

ISO 27001 helps organizations manage risks to these three objectives.

---

## 5. Clauses 4-10: HOW to manage security

Clauses 4-10 are **requirements** of the standard. An organization defines the scope of its ISMS, but it cannot skip a clause because it does not like it.

| Clause | Name | What it means | Example |
|---|---|---|---|
| **4** | Context of the organization | Understand the organization, its activities, interested parties and the boundaries of the ISMS | What does the company do, what information does it store, who needs it protected? |
| **5** | Leadership | Management supports security, sets policy and assigns responsibilities | Appoint an Information Security Manager and approve the security policy |
| **6** | Planning | Identify risks, decide how to treat them, set objectives | Customer accounts could be accessed by unauthorized users, so plan controls to prevent it |
| **7** | Support | Resources, skills, awareness, communication, documentation | Staff get security training and procedures are documented |
| **8** | Operation | Put the plans into action, run risk assessment and treatment | Enforce access restrictions, monitor systems, perform security testing |
| **9** | Performance evaluation | Monitoring, measurement, internal audit, management review | Check whether access reviews happen and controls work |
| **10** | Improvement | Correct problems and keep improving | An audit finds former employees still have accounts, so fix the issue and improve the removal process |

### Memory trick: U - L - P - S - O - C - I

```
Understand -> Lead -> Plan -> Support -> Operate -> Check -> Improve
```

As a story: understand the company, get leadership involved, plan the security, arrange resources, execute the plan, check the results, improve what is not working.

---

## 6. Annex A: WHAT controls to consider

After planning, the organization needs specific security measures to think about, such as access control, secure authentication, logging, physical security, employee awareness, secure coding, backup and malware protection. **Annex A is the reference list of controls** used when deciding how to treat risks.

### Annex A in ISO 27001:2022 = 93 controls in 4 themes

| Theme | Control numbers | Count | Focus |
|---|---|---|---|
| **A.5 Organizational** | 5.1 - 5.37 | 37 | Policies, responsibilities, access rules, supplier security, incident management |
| **A.6 People** | 6.1 - 6.8 | 8 | Employee responsibilities, awareness, training |
| **A.7 Physical** | 7.1 - 7.14 | 14 | Buildings, restricted areas, equipment protection |
| **A.8 Technological** | 8.1 - 8.34 | 34 | Authentication, access restriction, logging, secure development, technical security |

**37 + 8 + 14 + 34 = 93**

**Memory trick: O - P - P - T** (Organizational, People, Physical, Technological). Think of a company building: the rules, the employees who follow them, the building and equipment, and the computers, applications and networks.

### How to read a control number

| Number | Meaning |
|---|---|
| A.5.15 | Organizational control, number 15 |
| A.6.3 | People control, number 3 |
| A.7.1 | Physical control, number 1 |
| A.8.3 | Technological control, number 3 |

### Controls to know for today

| Control | Simple meaning |
|---|---|
| **A.5.15 Access control** | Set rules for who can access information and assets |
| **A.8.5 Secure authentication** | Use secure methods to verify identities |
| **A.8.15 Logging** | Record relevant activities and events |
| **A.8.28 Secure coding** | Follow secure coding practices during software development |

**Important distinction:** A.5.15 sets the broader access-control rules. A.8.3 (Information access restriction) focuses on restricting access to information in line with those rules.

---

## 7. Clauses vs Annex A

Never confuse these. Restaurant analogy: the clauses tell you how to **manage the restaurant**, and Annex A gives a **reference list of security measures to consider**.

| Clauses 4-10 | Annex A |
|---|---|
| Requirements for the ISMS | Reference security controls |
| Explain how to manage security | Controls to consider for risk treatment |
| Seven main clauses | 93 controls (2022) |
| Must be addressed | Chosen based on the organization's risks and requirements |

**Remember:** "Clauses explain how to manage security; Annex A provides a reference set of controls that help manage security risks."

**Annex A is not a mandatory checklist.** The organization decides which controls it needs, checks them against Annex A so nothing necessary is overlooked, and justifies any exclusions. It can also add controls of its own.

---

## 8. Statement of Applicability (SoA)

Imagine a company with 100 employees storing customer data. It reviews its risks and decides it needs access control, secure authentication, logging, backup, physical security and secure development. Some Annex A controls may not be relevant to its scope. It needs **one document that records these decisions**: the SoA.

**Definition:** a document that records which security controls the organization needs, why they are included, whether they are implemented, and why any Annex A controls were excluded.

```
SoA = What + Why + Status
  What control?   Why is it needed?   Is it implemented?
  (and justify any Annex A control you exclude)
```

Formally, ISO 27001 requires the SoA to contain the necessary controls with their justification, their implementation status, and the justification for excluding any Annex A controls. In practice, organizations list all 93 controls, because that makes the exclusions easy to see. Do not memorize "all 93 must be implemented".

### The four columns of your SoA table

| Column | Meaning |
|---|---|
| Control | Which control is being discussed |
| Applicable? | Is it relevant and necessary for our ISMS? |
| Implemented? | Has it actually been put into practice? |
| Justification | Why it was included or excluded |

### Applicable and Implemented are NOT the same

- **Applicable:** the organization decided the control is necessary.
- **Implemented:** the control has actually been put into practice.

A control can be applicable but not yet implemented. Analogy: a house needs a security door (applicable), but the door has not been installed yet (not implemented).

**Example, college portal that stores marks:** access control is **Applicable = Yes**, **Implemented = No**, because the portal still needs proper role-based restrictions.

### Why an auditor cares

An auditor wants to see that the organization has:
1. Identified the controls it needs.
2. Explained why they were selected.
3. Recorded whether they are implemented.
4. Justified any Annex A exclusions.
5. Considered the controls against its identified risks.

The SoA is evidence of the organization's **risk-treatment decisions**. The auditor checks whether the implementation matches what the organization says it needs.

---

## 9. Connecting IDOR (Day 4) to ISO 27001

**Recap.** User A has account ID 101, User B has 102. User A opens `https://example.com/orders/101`, changes the ID to 102, and sees User B's private order.

- **The problem:** the application checks that you are logged in, but not that you are allowed to access that particular order.
- **Authentication** = who are you? **Authorization** = what may you access?
- **The server must check:** is the currently authenticated user allowed to access this particular order? It should never trust a user-supplied ID by itself.

### Which ISO 27001:2022 control maps to IDOR?

**Best direct mapping: A.8.3 Information access restriction.** It concerns restricting access to information and associated assets according to the organization's access-control policy. IDOR lets a user reach information they are not authorized to access.

| Control | Link to IDOR |
|---|---|
| A.5.15 Access control | The organization needs rules defining who can access information |
| A.5.18 Access rights | Permissions must be granted, reviewed, changed and removed appropriately |
| **A.8.3 Information access restriction** | **The application must restrict access to information according to the access policy** |

**Interview answer:** "I would primarily map IDOR to Annex A control A.8.3, Information access restriction. IDOR occurs when an application fails to enforce object-level authorization, so a user can access another user's information. Related controls are A.5.15 Access control and A.5.18 Access rights."

---

## 10. Practical task: mini SoA for the Unified Vulnerability Scanner

*Illustrative learning example. Check each status against your real code, configuration and evidence before writing "Yes" under Implemented.*

| Control | Applicable? | Implemented? | Justification |
|---|---|---|---|
| **A.5.15 Access control** | Yes | Verify | The scanner needs access-control rules to restrict application features and information to authorized users. |
| **A.8.3 Information access restriction** | Yes | Verify | Users should only access scan results and other information they are authorized to view. This helps prevent IDOR and other broken access control. |
| **A.8.15 Logging** | Yes | Verify | Recording security-relevant activity supports monitoring, investigation and incident response. |

### How to decide the Implemented column
Inspect your project and ask:
- Does it have authentication and role checks?
- Does the backend verify ownership of each scan or job?
- Does it record relevant security events?
- Can you demonstrate those controls working?

**Do not mark something implemented just because you intend to implement it.**

### A warning about A.7.1 Physical security perimeters
A common beginner reason for excluding it is "fully cloud-hosted, no office servers". Be careful. Cloud hosting does not automatically make physical security irrelevant. The cloud provider may handle data-centre security, but your organization still has supplier and shared-responsibility considerations. Whether a control is applicable depends on your **ISMS scope and risk assessment**.

---

## 11. How the three tracks connect

One problem, three perspectives:

| Track | Question | Activity |
|---|---|---|
| **WAPT** | Can I access another user's order? | Test authorization and find the IDOR |
| **SOC** | Can we detect and investigate suspicious access? | Review application logs, spot unusual access patterns |
| **GRC** | Does the organization have appropriate access controls and evidence? | Map the risk to A.8.3, review the SoA, check the control is implemented and effective |

A penetration tester finds the weakness. GRC helps the organization understand its obligations and manage the risk.

---

## 12. Using labs (TryHackMe, Hack The Box) for GRC practice

Practical rooms will not teach ISO 27001 or write an SoA for you. They show the technical problems that controls are meant to prevent. Use authorized environments only.

| What you discover | GRC connection |
|---|---|
| Weak authentication | A.8.5 Secure authentication |
| IDOR / broken access control | A.8.3 Information access restriction |
| Sensitive actions not logged | A.8.15 Logging |
| Insecure coding practice | A.8.28 Secure coding |
| Excessive user permissions | A.5.18 Access rights |

These are **learning mappings, not automatic compliance failures**. A real organization must assess risk, scope and actual control requirements.

### Lab workflow
1. Complete the lab in its authorized environment.
2. Understand the vulnerability, not just the flag.
3. Write down the root cause.
4. Explain the business impact.
5. Recommend a technical fix.
6. Identify the relevant ISO 27001 control.
7. Explain what evidence would show the control is working.

**Example**
- **Finding:** IDOR allows access to another user's scan report.
- **Root cause:** missing server-side object-level authorization.
- **Impact:** confidentiality breach.
- **Remediation:** verify on the backend that the authenticated user may access each scan report.
- **ISO mapping:** A.8.3 Information access restriction.

---

## 13. Quick revision

| Question | Answer in one line |
|---|---|
| What is ISO 27001? | A standard for establishing, running and improving an ISMS |
| What is an ISMS? | Policies + processes + people + controls + improvement |
| Clauses 4-10? | Requirements for how to manage security (U-L-P-S-O-C-I) |
| Annex A? | 93 reference controls in 4 themes (O-P-P-T) |
| SoA? | What controls, why, and implementation status; justify exclusions |
| Applicable vs Implemented? | Needed vs actually in place |
| IDOR maps to? | A.8.3, related to A.5.15 and A.5.18 |

---
**Status: Day 10 notes complete**

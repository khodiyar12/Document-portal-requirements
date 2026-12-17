# Requirements Pack: Document Request & Tracking Portal

**Business analysis portfolio project (P2): BRD, user stories, use cases, wireframes and traceability**

This project follows on from [P1: Transcript process redesign](https://github.com/khodiyar12/Transcript-process-redesign), where I mapped a college's transcript request process in BPMN and built the redesign in Camunda 8. P2 extends that work to the **four documents students request most often** (transcripts, bonafide certificates, letters of recommendation and leave requests) and specifies a portal that handles all of them.

> The institution is not named, and all screens use dummy data. Findings come from first-hand experience of the process, not a formal survey.

---

## Key finding

All four requests are paper-based and need the student to collect signatures in person. **The HOD signs off on all four, and the faculty advisor on three of four**, so the approvers' availability on a given day decides how long any request takes. The issuing offices themselves are quick. The portal therefore focuses on **digital approvals from anywhere, proof upload, automatic payment checks and status tracking**.

| Document | Approval chain today | Typical time today |
|---|---|---|
| Transcript | HOD → CoE (+ payment ~Rs 1,000) | ~1-5 working days |
| Bonafide certificate | Faculty advisor → HOD | ~1 day |
| LOR | Faculty advisor → HOD → LOR faculty | ~1-2 days |
| Leave request | Faculty advisor (confirms with parents) → HOD | ~1-2 days |

---

## What's in the pack

| Deliverable | File |
|---|---|
| **Business Requirements Document** (scope, stakeholders, requirements, wireframes, risks) | [`docs/BRD.pdf`](docs/BRD.pdf) · [editable Word version](docs/BRD.docx) |
| **21 user stories** with Given / When / Then acceptance criteria and MoSCoW priority | [`requirements/user-stories.csv`](requirements/user-stories.csv) |
| **20 functional requirements** | [`requirements/functional-requirements.csv`](requirements/functional-requirements.csv) |
| **10 non-functional requirements** (usability, security, DPDP Act privacy, etc.) | [`requirements/non-functional-requirements.csv`](requirements/non-functional-requirements.csv) |
| **Traceability matrix**: requirement → pain point → user story → wireframe → acceptance test | [`requirements/traceability-matrix.csv`](requirements/traceability-matrix.csv) |
| **Stakeholder register** with power/interest and engagement plan | [`requirements/stakeholder-register.csv`](requirements/stakeholder-register.csv) |
| **Use-case diagram** | [`diagrams/use-case-diagram.png`](diagrams/use-case-diagram.png) |
| **7 wireframes** (desktop and mobile) | [`wireframes/`](wireframes/) |

**Priorities:** 12 Must · 7 Should · 2 Could user stories, plus 3 explicit Won't-haves.

---

## Use-case diagram

![Use-case diagram](diagrams/use-case-diagram.png)

## Selected wireframes

| Approver inbox (mobile) | Request tracker |
|---|---|
| ![Approver inbox](wireframes/WF-04-approver-inbox.png) | ![Tracker](wireframes/WF-03-request-tracker.png) |

| New request form | Parent confirmation (mobile) |
|---|---|
| ![Form](wireframes/WF-02-new-request-form.png) | ![Parent](wireframes/WF-05-parent-confirmation.png) |

---

## Example user story

**US-13 · LOR · Must**
As a student, I want to choose the faculty member who will write my LOR and track all three approvals, so that I don't have to collect three signatures in person.

- *Given* I create an LOR request, *when* I choose a faculty member from my department's list, *then* the route is advisor → HOD → that faculty member.
- *Given* the request is in progress, *when* I open it, *then* the tracker shows all three steps and which one is current.

*Traces to:* FR-06, FR-11, FR-15 · pain point PP9 · wireframe WF-03

---

## Method

1. **Scope and stakeholders:** defined in/out of scope, assumptions, and a stakeholder register with a power/interest grid.
2. **Current state:** documented the approval chain, proofs and timing for each document type, and listed 10 pain points.
3. **Requirements:** wrote functional and non-functional requirements, including privacy under India's Digital Personal Data Protection Act, 2023.
4. **User stories:** 21 stories across 6 epics, each with testable acceptance criteria.
5. **Design:** use-case diagram and low-fidelity wireframes, tagged with the stories they serve.
6. **Prioritise and trace:** MoSCoW, and a traceability matrix checked so that every pain point and every requirement is covered.

## Limitations

- Based on first-hand experience of one college's procedures; not validated with staff or a survey.
- Fees, retention periods and peak load figures are assumptions, listed in the BRD.
- Wireframes are low fidelity and show layout and behaviour only.

## What's next

- **P3:** a project plan to deliver this portal (WBS, critical path, budget, risk register).
- Validate the requirements with students and office staff, then refine the Should and Could items.

---

**Skills shown:** requirements elicitation · stakeholder analysis · user stories and acceptance criteria · use-case modelling · wireframing · MoSCoW prioritisation · requirements traceability · non-functional and privacy requirements

*Author: Shivam Shukla · B.E. Computer Science and Engineering (2026)*

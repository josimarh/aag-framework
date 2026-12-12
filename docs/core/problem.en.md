# 1. The Problem

## 1.1 Statement

> Organizations cannot demonstrate, continuously and defensibly, that each relevant access remains appropriate. The information and decisions required to do so are spread across disciplines, processes and tools that do not share a common decision model.

## 1.2 Observable symptoms
The problem shows up as measurable signals:

- **Access certifications with high approval rates and low revocation rates.** Reviewers approve what they do not understand, because entitlements lack business semantics.
- **Exceptions and risk acceptances without expiration**, which become permanent.
- **Standing privileges** on critical resources without a current justification.
- **Entitlements granted and never used.**
- **Non-human identities without an identifiable owner.**
- **Compensating controls declared but never tested.**
- **SoD conflicts handled only within isolated systems**, with no cross-system view.
- **AI agents** operating with inherited or broad permissions, or without a defined chain of accountability.
- **Audits that verify whether the process was executed**, but not whether the decision was appropriate.

## 1.3 Why current approaches do not solve it
The current ecosystem has two well-developed layers and a gap between them:

| Layer | Who occupies it | What it answers |
|---|---|---|
| **Standards and frameworks** | NIST, ISO, COBIT, CIS | **What** must be controlled |
| **Gap** | — | **How to decide** whether a specific access is appropriate, who decides, on what criteria, for how long and what invalidates the decision |
| **Technology** | IGA, PAM, IdP, CIEM, ITDR platforms | **How** to execute and automate controls |

**AAG fills this gap.** AAG is neither another control model nor a platform: it is an **access appropriateness decision method**.

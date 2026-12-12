# 15. Reference Scenarios for Validation

Every AAG concept **MUST** be tested against these scenarios. A concept that does not help decide any of them should be revised or removed.

| ID | Scenario | What it tests |
|---|---|---|
| **S1** | DBA with standing administrative access to the production database | P4, D3, dominant factors |
| **S2** | Service account with domain administration privilege and no identifiable owner | P1, unknown context rule, D6 |
| **S3** | Employee transferred to another department who kept previous accesses | Trigger T1, privilege accumulation, P5 |
| **S4** | Contractor with privileged remote access to critical infrastructure | R1, R4, D4, criteria C1–C7 |
| **S5** | AI agent with access to email, ERP and customer data, acting on behalf of users | AI.1–AI.5, R6, capability combination |
| **S6** | SoD conflict in the ERP that cannot be removed, maintained with a compensating control | D4, P7, trigger T5, validity |

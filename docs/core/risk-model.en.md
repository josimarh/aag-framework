# 7. Risk Model

!!! info "Scope of this version"
    The Core defines the dimensions, the structural rules and a **preliminary qualitative classification method**. AAG **does not calculate a score**: it classifies using explicit, verifiable criteria. There are no weights or formulas. The method will be calibrated with real cases before version 1.0.

## 7.1 Risk dimensions

| Dimension | Central question | Example factors |
|---|---|---|
| **R1. Identity** | How trustworthy and controlled is the identity? | Type, relationship to the organization, verification, history, valid owner |
| **R2. Privilege Power** | How much damage does the privilege allow? | Read or write, administration, *blast radius*, ability to alter controls or logs |
| **R3. Resource Criticality** | How much does the resource matter? | Business criticality, data classification, regulatory impact |
| **R4. Exposure** | How exposed is the access? | Standing or just-in-time, long-lived credentials, external access |
| **R5. Usage** | Is the access actually needed? | Recent use, usage pattern, dormancy |
| **R6. Autonomy & Delegation** | Who acts, on whose behalf and with what freedom? | Autonomy Level, Delegation Chain, effective privilege |
| **R7. Control Effectiveness** | How much of the risk is actually mitigated? | Controls with demonstrated effectiveness |

**Role of each dimension:**

- **R1 to R4 and R6** determine the **Inherent Risk**.
- **R5 (Usage) does not reduce risk.** Lack of use does not make an access safer: a dormant privilege remains exploitable. Usage is **evidence of need** and guides the decision (Constrain, Convert to JIT or Revoke). At RT3 or higher, a dormant privilege is treated as an exposure modifier (7.4).
- **R7 is not a dimension of inherent risk.** It is the assessment of controls that turns Inherent Risk into **Residual Risk**.

## 7.2 Risk Tiers

| Tier | Name | General characterization |
|---|---|---|
| **RT1** | Low | Misuse with limited, contained impact |
| **RT2** | Moderate | Relevant but recoverable impact |
| **RT3** | High | Material impact on operations, data or compliance |
| **RT4** | Critical | Severe or systemic impact, or the ability to compromise controls |

## 7.3 Structural rules
1. **No multiplication of ordinal scales.** AAG **MUST NOT** be implemented by multiplying ordinal scores (such as "likelihood 1–5 × impact 1–5") as if they were quantities.
2. **Dominant factors** on their own define a minimum risk level.
3. **Unknown context raises risk** (see [section 6.3](architecture.md#63-contextualize)). When a dimension cannot be assessed with reliable data, the most unfavorable plausible level **MUST** be assumed, and that assumption **MUST** be stated in the Decision Record.
4. **An undemonstrated control does not reduce risk** (P7).
5. **Every classification MUST be explainable** from the steps in 7.4 (P10).

## 7.4 Classification method (preliminary)

### Step 1 — Dominant factors

| Condition | Minimum level |
|---|---|
| Ability to alter or disable security controls, logs or audit trails | **RT4** |
| Ability to grant or change other identities' access at broad scope (identity administration) | **RT4** |
| Administrative privilege over a resource of High or Critical criticality | **RT3** |
| No Accountable Owner | **RT3**, and Maintain is not allowed |
| Untreated SoD conflict ([section 10](sod.md)) | **RT3** |
| Toxic capability combination ([section 10](sod.md)) | **RT3** |

### Step 2 — Baseline level: Privilege Power × Resource Criticality

**Privilege Power (R2):**

| Level | Criterion |
|---|---|
| **Low** | Read access to non-sensitive information |
| **Medium** | Read access to sensitive information, or limited-scope write |
| **High** | Broad write or change, or limited-scope administration |
| **Critical** | Broad administration, ability to grant access or to alter controls |

**Resource Criticality (R3):**

| Level | Criterion |
|---|---|
| **Low** | Compromise with no material impact |
| **Medium** | Contained operational impact |
| **High** | Material impact on operations, personal or confidential data, or regulatory obligations |
| **Critical** | Essential process, highly restricted data or a security control component |

**Baseline matrix:**

| Resource Criticality ↓ / Privilege Power → | Low | Medium | High | Critical |
|---|---|---|---|---|
| **Low** | RT1 | RT1 | RT1 | RT2 |
| **Medium** | RT1 | RT1 | RT2 | RT3 |
| **High** | RT1 | RT2 | RT3 | RT3 |
| **Critical** | RT2 | RT3 | RT3 | RT4 |

### Step 3 — Context modifiers
The presence of **one or more** modifiers raises the baseline by **one level**:

- **R1:** external identity (contractor, partner) or without strong verification.
- **R4:** standing privilege; long-lived or unrotated credential; access from outside the organization's controls.
- **R5 (RT3+ only):** dormant privilege.
- **R6:** Autonomy Level A2 or A3; action on behalf of another identity through a Delegation Chain.

Together, modifiers raise the level by at most one. This avoids false precision from adding up qualitative factors; severe conditions must be listed as dominant factors.

**Inherent Risk** = the higher of the Step 1 result and the Step 2 + Step 3 result (capped at RT4).

### Step 4 — Residual Risk
Controls that meet P7 (and, when compensating, [section 9](compensating-controls.md)) **MAY** reduce the level by **at most one level**. Controls mitigate misuse; they do not remove the power of the privilege. The reduction **MUST** be justified in the Decision Record.

### Step 5 — Comparison with appetite
The GOVERN layer defines, per resource class or privilege type, the **maximum acceptable residual level**. Above it, the Maintain decision (D1) is not allowed; the options are Constrain, Convert to JIT, Compensate, Accept or Revoke.

## 7.5 Worked example

**Relationship:** DBA with standing administrative access to the production database containing customer data.

| Step | Analysis | Result |
|---|---|---|
| 1. Dominant factors | Administrative privilege over a resource of Critical criticality | Minimum **RT3** |
| 2. Baseline | Privilege Power **High** (administers the database but does not control central logs) × Resource Criticality **Critical** | **RT3** |
| 3. Modifiers | Standing privilege (R4) | **RT4** |
| Inherent Risk | Higher of RT3 and RT4 | **RT4** |
| 4. Controls | Session recording with independent review, tested within the period (C1–C7 met) | Residual **RT3** |
| 5. Appetite | Defined appetite: RT2 for administrative access to customer data | **Above appetite** |

**Decision:** D3 — Convert to Just-in-Time. Without the standing privilege, the R4 modifier no longer applies (inherent RT3) and, with the demonstrated controls, the residual is **RT2**, within appetite.

**Decision Authority:** resource owner + Security (RT3). **Triggers:** TR1, TR5, TR6. The decision is recorded individually, as it is RT3+.

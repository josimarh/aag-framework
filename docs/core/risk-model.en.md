# 7. Risk Model — Structure

!!! info "Scope of this version"
    The Core defines the **dimensions** and **structural rules** of the risk model. Weights, scales and quantitative criteria will be defined in a separate document.

## 7.1 Risk dimensions

| Dimension | Central question | Example factors |
|---|---|---|
| **R1. Identity** | How trustworthy and controlled is the identity? | Type, relationship to the organization, verification, history, valid owner |
| **R2. Privilege Power** | How much damage does the privilege allow? | Read or write, administration, *blast radius*, ability to alter controls or logs |
| **R3. Resource Criticality** | How much does the resource matter? | Business criticality, data classification, regulatory impact |
| **R4. Exposure** | How exposed is the access? | Standing or just-in-time, attack surface, authentication mechanisms, external access |
| **R5. Usage** | Is the access actually needed? | Recent use, usage pattern, dormancy |
| **R6. Autonomy & Delegation** | Who acts, on whose behalf and with what freedom? | Autonomy Level, Delegation Chain, effective privilege |
| **R7. Control Effectiveness** | How much of the risk is actually mitigated? | Controls with demonstrated effectiveness |

**Inherent Risk** is derived from R1 to R6. **Residual Risk** also considers R7.

## 7.2 Risk Tiers
AAG adopts four risk levels:

| Tier | Name | General characterization |
|---|---|---|
| **T1** | Low | Misuse with limited, contained impact |
| **T2** | Moderate | Relevant but recoverable impact |
| **T3** | High | Material impact on operations, data or compliance |
| **T4** | Critical | Severe or systemic impact, or the ability to compromise controls |

## 7.3 Structural rules
1. **No multiplication of ordinal scales.** AAG **MUST NOT** be implemented by multiplying ordinal scores (such as "likelihood 1–5 × impact 1–5") as if they were quantities.
2. **Dominant factors.** Some conditions on their own define a minimum risk level. Illustrative examples:
    - Ability to alter or disable security controls or logs → **minimum T4**.
    - Administrative privilege over a critical resource → **minimum T3**.
    - No owner → **minimum T3** and Maintain is not allowed.
3. **Unknown context raises risk** (see [section 6.3](architecture.md#63-contextualize)).
4. **An undemonstrated control does not reduce risk** (P7).

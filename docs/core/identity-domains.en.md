# 11. Identity Domain Profiles

The Profiles will be separate documents. The Core establishes their essential differences.

## 11.1 Comparison

| Aspect | Human | Non-Human (NHI) | AI Agent |
|---|---|---|---|
| **Lifecycle** | Months to years, driven by HR | Variable, driven by systems | Seconds to years, often ephemeral |
| **Typical owner** | Manager | System or application owner | Agent or solution owner |
| **Relative scale** | Baseline | Often far larger than human | Growing |
| **Dominant triggers** | TR1, TR4 | TR2, TR3, TR5 | TR3, TR6, TR7 |
| **Characteristic risk** | Privilege accumulation, SoD conflict | Static credentials, missing owner, excessive privilege | Autonomous action, delegation, capability combination, manipulation through malicious input |
| **Periodic review** | Useful as a complement | Limited | Insufficient; event-driven reassessment prevails |

## 11.2 Principles specific to AI agents
- **AI.1** Every agent **MUST** have a human Accountable Owner (P1).
- **AI.2** When acting on behalf of a user, the agent's effective privilege **SHOULD** be the **intersection** of the agent's and the user's privileges. The agent **MUST NOT** allow the user to exceed their own privileges.
- **AI.3** Accountability **MUST NOT** be diluted across chains of agents (P1.2).
- **AI.4** Changes of model, tools or autonomy level **MUST** be Invalidation Triggers (TR7).
- **AI.5** An agent **MUST NOT** expand its own privileges or approve the expansion of another agent's privileges.

## 11.3 Autonomy Levels (preliminary)

| Level | Name | Description |
|---|---|---|
| **A0** | Assistive | Suggests; does not execute actions |
| **A1** | Supervised | Executes actions with prior human approval for each action |
| **A2** | Bounded | Executes actions autonomously within a predefined scope and limits |
| **A3** | Autonomous | Plans and executes sequences of actions with broad discretion |

The higher the autonomy level, the higher the inherent risk (dimension R6), the shorter the maximum validity and the more demanding the controls.

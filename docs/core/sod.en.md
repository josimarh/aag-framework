# 10. Extended Segregation of Duties

AAG recognizes four forms of conflict:

| Type | Description | Example |
|---|---|---|
| **Intra-system** | Conflict within a single system | Creating a vendor and approving a payment in the ERP |
| **Cross-system** | Conflict distributed across systems | Changing code and approving its production deployment, on different platforms |
| **Capability combination** | A combination of capabilities that allows executing and concealing an action, or extracting and exfiltrating data | Agent with read access to sensitive data + external sending + action execution |
| **Delegated / Inherited** | Conflict arising from delegation or identity composition | User controlling an agent whose capabilities, combined with the user's own, create a conflict |

**Rule:** *Delegated / Inherited* conflicts **MUST** be attributed to the Accountable Owner of the chain, not only to the technical identity.

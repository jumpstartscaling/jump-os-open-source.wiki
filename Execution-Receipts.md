# Execution Receipts

A receipt is the durable record that connects an authorized request to an observed outcome. It should make it possible for an operator or reviewer to understand what happened without relying on the agent's final prose.

## Suggested receipt areas

- Principal identity and authentication method
- Task identity and idempotency key
- Policy revision and decision
- Worker or tool identity
- Input and output evidence
- Verification result
- Rollback state

The public repository includes a fictional JSON example and a starter schema. They are design aids, not live production receipts.
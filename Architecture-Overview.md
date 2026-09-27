# Architecture Overview

Jump OS treats agent execution as governed work rather than an opaque chat response. The architecture separates identity, policy, task authority, execution, evidence, verification, and rollback.

## Core control-plane questions

- Who requested the action?
- What policy allowed it?
- Which durable task owns the work?
- Which worker or tool performed it?
- What evidence was produced?
- Was the result independently verified?
- How does the system recover if verification fails?

The public repository is an architectural specification and community starting point. It is intentionally vendor-neutral and does not expose private Jumpstart Scaling infrastructure or deployment details.
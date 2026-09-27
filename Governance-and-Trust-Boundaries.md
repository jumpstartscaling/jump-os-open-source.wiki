# Governance and Trust Boundaries

Jump OS keeps authority boundaries explicit. Protocol adapters such as MCP and A2A may expose capability, but they should not silently become the authority for identity, policy, task ownership, verification, or rollback.

The public repository and Wiki contain public architectural research only. They do not contain customer data, credentials, tenant identifiers, private hostnames, private operational tooling, or deployment-specific mechanisms.

A governed system must be able to represent unknown, denied, expired, not revalidated, partially verified, and rollback required.
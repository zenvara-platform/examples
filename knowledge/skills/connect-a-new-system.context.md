# Connect a new system

A skill guides a user through a repeatable procedure rather than executing a fixed
pipeline. This one walks the four steps of wiring up one external system: pick the
connector type, create a connection that keeps its credential in the secrets store,
bind it into an environment under an alias, then prove the binding by reading one row
of real data through it.

It is here because the binding model is the part customers most reliably get wrong —
a call binds to an *environment*, never to a connection by name — and a procedure is
the right carrier for that distinction.

**Category:** operations
**Tags:** connections, environments, bindings, onboarding, operations

See [`connect-a-new-system.skill.yaml`](./connect-a-new-system.skill.yaml) and its document at
[`connect-a-new-system/document.md`](./connect-a-new-system/document.md).

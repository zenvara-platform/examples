# Troubleshoot a failed run

A skill guides a user through a repeatable procedure rather than executing a fixed
pipeline. This one walks a single failed flow run from its summary to its root cause:
read the run, narrow to the failing action in the logs, check the environment binding
before suspecting the credential, then change one thing and re-run to prove it.

It is here as a worked example of a skill about operating the platform itself — every
step names a concrete route or tool rather than paraphrasing one, and the procedure
states where it stops.

**Category:** operations
**Tags:** runs, troubleshooting, flows, logs, operations

See [`troubleshoot-a-failed-run.skill.yaml`](./troubleshoot-a-failed-run.skill.yaml) and its
document at [`troubleshoot-a-failed-run/document.md`](./troubleshoot-a-failed-run/document.md).

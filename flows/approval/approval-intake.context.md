# Approval intake

Run `approval-intake` manually with a synthetic request title such as “Office
supplies”, an `approver-id` from your instance, and an `owner-email` you control.
The approver decides on the board. The owner receives mail, and can be a
different person.

Load [approval-decide](approval-decide.context.md) and configure its internal
board, approver and SMTP binding first. The intake renders the plain-text Liquid
template with the request title, then uses unbound `engine.run-flow` to start
the durable decision flow. The caller needs permission to run both flows.

The intake completes with `approval-run-id`. Open that run to see the suspended
approval and find its card.

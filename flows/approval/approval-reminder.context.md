# Approval reminder

Use the same existing SMTP environment, connection alias and authorized sender
as [approval-decide](approval-decide.context.md), replacing the
`approval-mail`, `smtp` and `approvals@example.com` placeholders.

The cron scans Monday through Friday at 09:00 Europe/Berlin, subject to normal
trigger jitter. The deployment's existing `Triggers:RunAs` principal needs
`run:read` and visibility into the approval runs. Non-admin callers only see
their own runs. For a manual test, use a caller with the same visibility.

The unbound `engine.run` list returns at most the newest 200 visible suspended
decision runs. Each scan reminds the recorded owner once per eligible row
after 24 elapsed hours of run age. The scan skips manual pauses and rows missing
the task-wait reason, owner or start time. Friday requests can first be reminded
on Monday. The schedule uses weekdays and elapsed run age. It does not account
for holidays or measure time since card creation.

An approval can be reminded on successive scans. A card resolved after the list
step can still produce a reminder in that scan. Check `waiting-count` for the
number of successful sends and inspect the named send step for its message ID.

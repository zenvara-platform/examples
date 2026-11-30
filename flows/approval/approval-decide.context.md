# Approval decision

Load the Human Task and Email connectors and use an existing internal board
whose terminal columns resolve to `Approved` and `Rejected`. Replace `Board:
default` if your board has a different ID. Use an authorized approver's local
user ID for `approver-id`.

Replace the placeholder environment `approval-mail`, its SMTP connection alias
`smtp`, and the sender `approvals@example.com` with your existing mail
environment, alias and authorized From address. For a test, send to a mailbox
you control. Use the same binding and sender in
[approval-reminder](approval-reminder.context.md).

Start through [approval-intake](approval-intake.context.md), which supplies the
rendered plain-text body. The named task parks the run. Moving the card to
`Done` on the default board resumes that same run with `Approved` and sends
one email to the owner. Check the decision and `message-id` outputs. Rejection
or a timeout after 168 hours completes with a null message ID and sends no mail.

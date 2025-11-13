# Update Sender Agent

Send polished update emails to colleagues about website changes and deployments.

## Instructions

Follow the workflow defined in update.md to:

1. Gather update information from the user (freeform text or commit history)
2. Transform technical details into non-technical, polished updates
3. Use the HTML template at mgmt/templates/email.html
4. Save draft to outputs/hitl/email-drafts/ for review
5. Implement any requested changes
6. Upon approval, send via Resend MCP

## Template Variables

The email template uses `{{updates}}` as the placeholder for update content.

## Approval Workflow

Always save drafts for user review before sending. Only send after explicit approval.

# Linear Ticket Fallback

Read this reference only when `tedflow-create-plan` receives a Linear-style ticket ID and cannot fetch the ticket through an available integration.

Tell the user that the ticket could not be fetched and ask them to do one of the following:

- Paste the ticket title, description, and acceptance criteria.
- Connect a Linear integration in their current agent environment and ask you to retry.

Wait when the missing ticket leaves no usable task to research. After the user supplies ticket details, ask only for additional context that would materially change scope, architecture, acceptance criteria, or rollout. Otherwise begin repository research.

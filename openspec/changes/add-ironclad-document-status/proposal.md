## Why

Contoso staff cannot consistently tell whether a document-creation request in Ironclad is still processing, completed, or needs attention. Delayed or missing confirmations leave them unsure whether to wait or retry, risking lost work or duplicate documents.

## What Changes

- Make document-creation status visible to Admin, Super User, Creator, Reviewer, and Approver for Employer Agreements, SBCs, and booklets.
- Use template ID as the only matching field, with exact matching and no normalization.
- Display Completed, InProgress, Cancelled, Archived, Pending Signature, and Failed as distinct statuses.
- Mark an explicit timeout result as Failed without automatically retrying creation.
- For a missing template ID, show no status and explain that the ID is required; for no status result, show status unavailable and explain that no result was found.
- Surface conflicting status results as conflict/unresolved without choosing one, and show unrecognized values as unrecognized without mapping them to a known status.

## Non-goals

- Track the document's later review or approval lifecycle, or any signature lifecycle beyond displaying Pending Signature as a status.

- Assume a particular Ironclad status model, API, event, webhook, or lookup exists.
- Use real contracts, documents, or people; examples and test data remain synthetic.

## Open questions

- What evidence confirms each status, and how quickly must status update?
- Who owns unresolved requests, what may each staff role see beyond status, and what notification or history is needed?
- Which Ironclad capabilities and source of status data can be confirmed?

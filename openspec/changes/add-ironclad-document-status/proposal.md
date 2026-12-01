## Why

Contoso staff cannot consistently tell whether a document-creation request in Ironclad is still processing, completed, or needs attention. Delayed or missing confirmations leave them unsure whether to wait or retry, risking lost work or duplicate documents.

## What Changes

- Make document-creation status visible to Admin, Super User, Creator, Reviewer, and Approver for Employer Agreements, SBCs, and booklets.
- Use template ID as the only matching field, with exact matching and no normalization.
- Define the status meanings, evidence of creation, update expectations, and handling of unresolved or ambiguous requests without assuming unverified Ironclad capabilities.
- Treat a timeout or missing confirmation as proof that creation failed, or automatically retry creation.

## Non-goals

- Track the document's later review, approval, or signature lifecycle.

- Assume a particular Ironclad status model, API, event, webhook, or lookup exists.
- Use real contracts, documents, or people; examples and test data remain synthetic.

## Answered questions
- Can template ID alone associate a status with the correct individual creation request when multiple documents use the same template? Yes
- Which status values and evidence of creation are available, and how quickly can status be updated? Completed , InProgress, Cancelled , Archived , Pending Signature

## Open questions

- Who owns unresolved requests, what may each staff role see, and what notification or history is needed?

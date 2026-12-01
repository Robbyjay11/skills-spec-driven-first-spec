# Intent brief: Track document creation status in Ironclad

**Product owner**: Product owner, Contract Operations  |  **Engineering lead**: Engineering lead, Integrations Platform  |  **Date**: 2026-12-01

> Option C. Product owner leads. This brief explains the problem, not the solution. Nobody has written a rule
> for it yet: your proposal and spec decide what the system does, and your open questions say what is still
> unknown.

## 1. Problem and outcome

- **Problem**: Contoso's contract operations team submits document-creation requests to Ironclad but cannot consistently tell whether a document is still being created, was created, or needs attention. Delayed or missing confirmations leave staff unsure whether to wait or try again.
- **Outcome**: Staff can determine the creation state of each request, know what action is appropriate, and avoid losing track of work or creating duplicate documents.
- **Not decided yet**: which states exist, what evidence confirms creation, how quickly status must update, and who handles a request that does not complete.

## 2. Constraints

- Do not assume Ironclad exposes a particular status, API, event, webhook or lookup.
- Distinguish a document-creation request from the document's later review, approval or signature lifecycle.
- Do not treat a timeout or missing confirmation as proof that creation failed.
- Synthetic data only. Never use a real contract, document or person.

## 3. Synthetic examples

| Request | Situation | What staff need to know |
| --- | --- | --- |
| ICD-20261201-0001 | A request is submitted for synthetic document `DOC-SYN-4101`; confirmation is delayed | Whether creation is still pending or has completed |
| ICD-20261201-0002 | A submission receives no confirmation before the caller times out | Whether a document was created before anyone retries |
| ICD-20261201-0003 | A creation attempt reports an error | Whether creation failed, partially completed, or needs investigation |
| ICD-20261201-0004 | Two attempts are made for the same synthetic request | Whether they refer to one document or could create duplicates |

These examples describe questions to resolve, not verified Ironclad behavior or an agreed status model.

## 4. Open questions

1. Which creation states should staff see, and what observable evidence moves a request between them?
2. How can the team confirm that a document exists in Ironclad, and who can verify the available platform capabilities?
3. What should happen after a timeout, error, or ambiguous result, and how are retries kept from creating duplicates?
4. Who owns unresolved requests, what response time is expected, and how are staff notified?
5. Which request and document details may staff see, and how long must status history be retained?

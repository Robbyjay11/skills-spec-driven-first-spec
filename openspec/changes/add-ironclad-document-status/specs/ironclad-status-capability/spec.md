## ADDED Requirements

### Requirement: Creation status is visible for in-scope documents
The system MUST display the document-creation status to Admin, Super User, Creator, Reviewer, and Approver for Employer Agreements, SBCs, and booklets.

#### Scenario: Staff views an in-scope document status
- **GIVEN** a creation status is available for an in-scope document
- **WHEN** an Admin, Super User, Creator, Reviewer, or Approver requests its status
- **THEN** the creation status is visible to that staff member

### Requirement: Status matching uses the exact template ID
The system MUST match a creation status using only the template ID, with exact comparison and no normalization.

#### Scenario: Exact template ID matches
- **GIVEN** a status result is associated with a request's template ID
- **WHEN** the status is requested using that exact template ID
- **THEN** the associated status is returned without changing the template ID value

#### Scenario: Non-exact template ID does not match
- **GIVEN** a status result is associated with a request's template ID
- **WHEN** the status is requested using a template ID with different case or surrounding whitespace
- **THEN** the status result is not matched

### Requirement: Recognized status values remain distinct
The system MUST display each recognized status as its corresponding value: Completed, InProgress, Cancelled, Archived, Pending Signature, or Failed.

#### Scenario: A recognized status is displayed
- **GIVEN** a status result contains one of the recognized status values
- **WHEN** a staff member views the creation status
- **THEN** the corresponding status value is displayed without being mapped to a different recognized value

### Requirement: An explicit timeout is displayed as failure without retry
The system MUST display Failed when a creation request returns an explicit timeout result and MUST NOT automatically retry creation.

#### Scenario: Creation request returns an explicit timeout
- **GIVEN** a creation request returns an explicit timeout result
- **WHEN** its creation status is updated
- **THEN** the status is displayed as Failed and no automatic retry is initiated

### Requirement: Missing template ID is explained
The system MUST display no creation status and explain that a template ID is required when the template ID is missing or empty.

#### Scenario: Template ID is missing
- **GIVEN** a staff member requests a document's creation status without a template ID
- **WHEN** the status lookup is evaluated
- **THEN** no creation status is displayed and the staff member is told that a template ID is required

### Requirement: No returned status is reported as unavailable
The system MUST display status unavailable and explain that no result was found when a valid exact template ID has no returned status result.

#### Scenario: No status result is returned
- **GIVEN** a valid exact template ID is provided and no status result is returned
- **WHEN** a staff member views the creation status
- **THEN** status unavailable is displayed with an explanation that no result was found

### Requirement: Conflicting statuses are not silently resolved
The system MUST show a conflict or unresolved state and MUST NOT choose one status when results for the same exact template ID conflict.

#### Scenario: Results disagree for the same template ID
- **GIVEN** results for the same exact template ID contain conflicting statuses
- **WHEN** a staff member views the creation status
- **THEN** the result is shown as conflict or unresolved and neither status is selected

### Requirement: Unrecognized statuses are not mapped
The system MUST show a status value outside the recognized set as unrecognized and MUST NOT map it to a recognized status.

#### Scenario: An unrecognized status is returned
- **GIVEN** a status result contains a value outside the recognized status set
- **WHEN** a staff member views the creation status
- **THEN** the value is shown as unrecognized and is not mapped to a recognized status
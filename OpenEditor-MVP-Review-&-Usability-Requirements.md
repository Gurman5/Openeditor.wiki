[← Back to Home](Home)

## MVP Review
I looked over the current OpenEditor MVP and compared it with the latest PRD, User Flow, Figma design and the work the team has completed so far in Sprint 

The main frontend flow is already starting to come together:

Upload → Checking → Processing → Results → Download

The team has also worked on things like wrong file type handling, Cancel, timeout and warning users before they leave without downloading. The frontend is currently using HTMX and Alpine.js for these interactions.

---

## Usability Scenarios

### Normal Upload
Scenario: A user uploads a valid manuscript
Expected Result: The user should be able to move through Upload - Checking - Processing - Results - Download without getting confused or stuck.

### Wrong File
Scenario: A user uploads an unsupported file
Expected Result: The file should be rejected and the user should clearly understand why

### Cancel Processing
Scenario: A user decides to cancel while their manuscript is processing
Expected Result: The user should return to the upload screen without the page getting stuck

### Timeout
Scenario: The manuscript takes too long to process
Expected Result: The user should see a clear timeout message and know what they can do next

### Processing Error
Scenario: Something goes wrong during processing
Expected Result: The user should see a clear error message instead of a blank or frozen page

## Proposed Ideas

These are a few ideas that might make OpenEditor easier and more helpful for users. They are just suggestions for now and would need to be checked with the client before we decide to add them to the MVP.

### Help and Support

OpenEditor could have a small Help and Support section where users can quickly find information if they are unsure what to do.

### Report a Problem 

If something goes wrong, users could have a Report a Problem option

They could briefly explain what happened, an error reference number could be included to help the team find the issue

### Feedback

After a manuscript has been processed, users could have the option to leave a rating or short comment about their experience

---

## Proposed Requirements and Acceptance Criteria

### Help and Support

Requirements:
Users should be able to get help easily if they are unsure what to do or run into a problem.

Acceptance Criteria:
- Help is easy to find in OpenEditor
- Common upload and processing problems are explained clearly
- Users are given simple guidance on what they can do next
- Opening Help does not interrupt what the user is currently doing

### Report a Problem

Requirement:
Users should be able to report an issue if something goes wrong while using OpenEditor

Acceptance Criteria:
- A Report a Problem option is available when something goes wrong
- Users can briefly explain what happened
- The manuscript is not automatically included in the report
- Users receive a message confirming that the report was submitted

### Feedback

Requirement: 
Users should have the option to leave feedback after using OpenEditor

Acceptance Criteria:
- Giving feedback is optional
- Users can leave a simple rating or short comment
- Users can skip the feedback and continue

### Clear Error Messages

Requirement:
If something goes wrong, OpenEditor should make it clear what happened and what the user can do next

Acceptance Criteria:
- Error messages are easy to understand
- Technical server messages are not shown to the user
- Users are given a clear next step 
- The page does not get stuck after an error

---

## Questions for Client

- Would a Help and Support section be useful for OpenEditor?
- Would you like users to be able to report a problem directly through OpenEditor?
- Would it be useful for users to leave feedback after their document has been processed?
- If a user reports a problem, what kind of information would you want them to include?
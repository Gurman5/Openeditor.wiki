[← Back to Home](Home)

# OpenEditor — Product Requirements Document (PRD)

### Contents
- [1. Overview](OpenEditor-Requirements-Document#1-overview)
- [2. Problem Statement](OpenEditor-Requirements-Document#2-problem-statement)
- [3. Target Users](OpenEditor-Requirements-Document#3-target-users)
- [4. Scope](OpenEditor-Requirements-Document#4-scope)
- [5. Main User Scenario](OpenEditor-Requirements-Document#5-main-user-scenario)
- [6. User Journey](OpenEditor-Requirements-Document#6-user-journey)
- [7. Functional Requirements](OpenEditor-Requirements-Document#7-functional-requirements)
- [8. Non-Functional Requirements](OpenEditor-Requirements-Document#8-non-functional-requirements)
- [9. Edge Cases](OpenEditor-Requirements-Document#9-edge-cases)
- [10. Assumptions and Constraints](OpenEditor-Requirements-Document#10-assumptions-and-constraints)
- [11. Questions to Confirm](OpenEditor-Requirements-Document#11-questions-to-confirm)
- [12. Acceptance Criteria](OpenEditor-Requirements-Document#12-acceptance-criteria)

---

## 1. Overview
OpenEditor is a tool that will help people prepare manuscripts for publication. The idea is to let users upload a document, have the system check and improve the formatting, and then download the updated version.
## 2. Problem Statement
Manuscripts can have a lot of formatting problems, such as inconsistent headings, spacing, margins, paragraph styles and references. Fixing these issues manually can take a lot of time.
OpenEditor aims to make this easier by automatically checking and improving the document before it is submitted for publication.
## 3. Target Users
The main users are expected to be:
Academics
PhD students
Researchers
Authors
Other professionals preparing papers for publication
The system should also be simple enough for people who are not very technical to use.
## 4. Scope
In scope:
Uploading a manuscript
Processing the document
Applying agreed APA 7 formatting
Fixing common formatting problems
Checking references and DOIs using Crossref
Downloading the formatted document
Removing temporary files after processing
Providing a simple and easy-to-use interface
Still needs confirmation:
Which file types will be supported
Which APA 7 rules are most important for the MVP
How much of the existing CopyBot system can be reused
Exact upload or document limits

## 5. Main User Scenario
A researcher has finished writing a manuscript but the formatting is messy and inconsistent. They open OpenEditor, upload the document, and start the formatting process.
While OpenEditor is working, the user can see the progress so they know the system has not frozen. Once the document is finished, OpenEditor shows a short summary of what was changed and highlights anything that may still need attention.
The researcher then downloads the updated manuscript and can review it before submitting it for publication.
## 6. User Journey

```mermaid
flowchart TD
    A[Open OpenEditor] --> B[Upload manuscript]
    B --> C[Check uploaded file]
    C --> D[Process manuscript]
    D --> E[Check formatting and references]
    E --> F[Show processing progress]
    F --> G[Show results summary]
    G --> H[Show changes and flagged issues]
    H --> I[Download updated manuscript]
    I --> J[Remove temporary uploaded file]
```

## 7. Functional Requirements
- Users can upload a manuscript.
- OpenEditor applies the agreed APA 7 formatting.
- Common formatting problems such as headings, spacing and paragraph formatting are corrected.
- References and DOIs are checked using Crossref where needed.
- Users can download the processed document.
- Temporary uploaded files are removed after processing.
## 8. Non-Functional Requirements
- The system should be simple and easy to use.
- Uploaded documents should be handled securely.
- Users should be shown progress while their document is being processed.
- Reference checking should not create made-up citation information.
- The system should work reliably with different document layouts.
## 9. Edge Cases
- The system may also need to deal with:
- Missing or incorrect headings
- Bad paragraph formatting
- Missing or incorrect references
- Images and tables
- Unusual document layouts
- Large manuscripts
- Documents that fail during processing
## 10. Assumptions and Constraints
- The team will need regular feedback from the client.
- Example manuscripts will be needed for testing.
- The project only has three sprints, so the main OpenEditor features will be prioritised.
- The team expects access to existing CopyBot or related work where available.
- Some requirements still need to be confirmed with the client.
## 11. Questions to Confirm
- Which file types should the MVP support?
- Which APA 7 rules should be prioritised?
- Is Crossref checking required in the first MVP?
- What should happen if a document fails to process?
- What is the final word or file-size limit?
- How much of CopyBot can be reused?
- What should officially be considered out of scope?
## 12. Acceptance Criteria
- The first version of the PRD is ready when:
- The main users are identified.
- The main user journey is clear.
- The main requirements are listed.
- Edge cases and assumptions are documented.
- Anything that still needs client confirmation is clearly marked.
- UX has enough information to start working on the prototype.
 
 
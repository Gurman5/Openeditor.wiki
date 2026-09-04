[← Back to Home](Home)

# OpenEditor — Product Requirements Document (PRD)

### Contents

- [1. Overview](OpenEditor-Requirements-Document#1-overview)
- [2. Problem Statement](OpenEditor-Requirements-Document#2-problem-statement)
- [3. Client-Confirmed Direction](OpenEditor-Requirements-Document#3-client-confirmed-direction)
- [4. Target Users](OpenEditor-Requirements-Document#4-target-users)
- [5. Scope](OpenEditor-Requirements-Document#5-scope)
- [6. Technical Direction](OpenEditor-Requirements-Document#6-technical-direction)
- [7. MemberPress Integration](OpenEditor-Requirements-Document#7-memberpress-integration)
- [8. User Flow](OpenEditor-Requirements-Document#8-user-flow)
- [9. Functional Requirements](OpenEditor-Requirements-Document#9-functional-requirements)
- [10. Non-Functional Requirements](OpenEditor-Requirements-Document#10-non-functional-requirements)
- [11. Upload Rules](OpenEditor-Requirements-Document#11-upload-rules)
- [12. Edge Cases](OpenEditor-Requirements-Document#12-edge-cases)
- [13. Assumptions and Constraints](OpenEditor-Requirements-Document#13-assumptions-and-constraints)
- [14. Questions to Confirm](OpenEditor-Requirements-Document#14-questions-to-confirm)
- [15. Acceptance Criteria](OpenEditor-Requirements-Document#15-acceptance-criteria)

---

## 1. Overview

OpenEditor is a tool designed to help writers prepare manuscripts before submitting them to a journal or publisher.

Users will be able to upload a manuscript, have OpenEditor check and process the document, review the results, and then download the updated version.

OpenEditor will have its own frontend for writers and members, while still using the existing processing engine that is also used by CopyBot.

---

## 2. Problem Statement

Preparing a manuscript for publication can take a lot of time, especially when the document has inconsistent headings, spacing, margins, paragraph formatting or references.

OpenEditor aims to make this process easier by checking the manuscript and applying the agreed formatting automatically.

The goal is to give writers a simple way to prepare their document without needing to manually fix every formatting issue themselves.

---

## 3. Client-Confirmed Direction

Following the Sprint Catch-up with Joseph Crawford, the direction of OpenEditor was clarified.

The system will have two separate user experiences:

- **CopyBot** will continue to be used by editors.
- **OpenEditor** will have a separate frontend aimed at writers and members preparing manuscripts before submission.
- Both interfaces will share the existing backend processing engine where possible.
- OpenEditor will be restricted to members rather than being completely open to the public.
- Access should use the organisation's existing WordPress and MemberPress membership system instead of creating another OpenEditor username and password system.
- A full payment system is not part of the current MVP.

This allows the team to reuse the existing processing work while creating a simpler experience for writers.

---

## 4. Target Users

The main OpenEditor users are expected to be writers who are preparing manuscripts for publication, including:

- Academics
- PhD students
- Researchers
- Authors
- Other professionals preparing journal papers

The OpenEditor interface should be simple enough for users who may not be very technical.

For the MVP, access will mainly be provided to existing members through MemberPress.

---

## 5. Scope

### In Scope

- A separate OpenEditor frontend for writers
- Reusing the existing Flask processing engine where possible
- Member-only access through WordPress and MemberPress
- Uploading one manuscript at a time
- Checking the uploaded file before processing begins
- Processing agreed Microsoft Word document formats
- Applying the agreed APA 7 formatting rules
- Fixing common formatting issues
- Checking references and DOIs where required
- Showing the user that their document is being processed
- Showing the name of the document currently being processed
- Showing content such as rotating article abstracts while the user waits
- Showing a results summary after processing
- Showing any changes or issues that may still need attention
- Allowing the processed manuscript to be downloaded
- Allowing the user to return and process another manuscript
- Removing temporary uploaded files after they are no longer needed

### Out of Scope for the MVP

- A separate OpenEditor account or login system
- Public access without membership
- A full payment or subscription system inside OpenEditor
- Keeping a history of previously processed documents
- A database of user uploads
- Processing multiple manuscripts as a queue
- Support for unrelated file types such as `.rtf`, `.pdf`, `.bat`, `.exe`, `.php` or `.html`

---

## 6. Technical Direction

The OpenEditor frontend will be kept separate from the existing CopyBot frontend, while both can use the same processing engine.

The planned stack for the OpenEditor frontend is:

- Flask
- Jinja2 templates
- Vanilla JavaScript
- HTML/CSS
- Existing document-processing backend where possible
- Railway for deployment

The team should work from a separate development copy of the existing project rather than making changes directly to the live CopyBot system.

The frontend should mainly handle the user experience, upload validation, processing status, results and downloading.

The backend will handle the actual document processing and formatting.

---

## 7. MemberPress Integration

OpenEditor should use the organisation's existing WordPress and MemberPress system for access instead of creating another login system.

### Proposed Approach

The expected flow is:

**User logs into the existing WordPress website → MemberPress checks their membership → member opens the protected OpenEditor page → user is given access to the OpenEditor frontend.**

The MemberPress-protected page should only be available to users with an active membership.

Because the OpenEditor Flask application may be hosted separately on Railway, simply hiding the Railway link is not enough on its own.

A possible solution is for WordPress to provide OpenEditor with a short-lived signed access token after MemberPress confirms that the user is allowed access.

OpenEditor can then:

1. Receive the access token.
2. Check that the token is valid.
3. Create a temporary OpenEditor session.
4. Allow the user to access the upload and processing pages.
5. Reject or redirect users whose access token is missing or expired.

This approach means MemberPress can continue handling membership access while OpenEditor focuses on document processing.

The final technical method still needs to be checked with the development team before implementation.

---

## 8. User Flow

The detailed OpenEditor User Flow is now kept in its own Wiki document.

This includes:

- MemberPress access
- Upload rules
- File validation
- Processing
- Loading carousel
- Cancel behaviour
- Timeout behaviour
- Results checks
- Downloading
- Processing another document
- Error handling
- Advanced scenarios

See: [OpenEditor User Flow](OpenEditor-User-Flow)

---

## 9. Functional Requirements

### Access

- **FR-01:** Users must access OpenEditor through the existing membership system.
- **FR-02:** Users without the required MemberPress access should not be able to use OpenEditor.
- **FR-03:** OpenEditor should not require users to create a second account.

### Upload

- **FR-04:** Users can upload one manuscript at a time.
- **FR-05:** OpenEditor checks the uploaded file before processing begins.
- **FR-06:** Unsupported file types must be rejected.
- **FR-07:** Files that are too large must be rejected before processing.
- **FR-08:** Manuscripts over the agreed word limit must not continue to processing.
- **FR-09:** The user should receive a clear message explaining why an upload was rejected.

### Processing

- **FR-10:** OpenEditor processes the manuscript using the shared document-processing engine.
- **FR-11:** OpenEditor applies the agreed APA 7 formatting rules.
- **FR-12:** Common formatting problems such as headings, spacing and paragraph formatting should be corrected where supported.
- **FR-13:** References and DOIs should be checked using the agreed reference-checking process.
- **FR-14:** The processing page should show the name of the document being processed.
- **FR-15:** The user should be shown that processing is still happening.
- **FR-16:** OpenEditor should display rotating content, such as article abstracts, while the user waits.
- **FR-17:** Processing should have a timeout of around 10 minutes.
- **FR-18:** A Cancel option should be provided if the backend can safely support cancellation.

### Results and Download

- **FR-19:** A results page should be shown after processing finishes.
- **FR-20:** The results page should show any changes or flagged issues.
- **FR-21:** If there are no issues, the user should still see a successful results message.
- **FR-22:** Users can download the processed manuscript.
- **FR-23:** Users should be warned before leaving the results page if they have not downloaded their document.
- **FR-24:** Users can return to the upload screen to process another manuscript.
- **FR-25:** OpenEditor should not keep a history of previously processed documents.
- **FR-26:** Temporary uploaded files should be removed when they are no longer needed.

---

## 10. Non-Functional Requirements

- The system should be simple and easy to understand.
- Users should always know what stage their document is at.
- Uploaded documents should be handled securely.
- File validation should happen on both the frontend and backend where possible.
- OpenEditor should not accept unexpected or unsafe files.
- The system should avoid storing manuscripts longer than necessary.
- Reference checking should not create made-up citation information.
- Errors should be explained clearly instead of leaving the user on a blank or frozen screen.
- The system should work reliably with different manuscript layouts.
- The OpenEditor frontend should work with the existing backend without affecting the live CopyBot service.

---

## 11. Upload Rules

Before processing starts, OpenEditor should check the uploaded manuscript.

### File Type

Only supported Microsoft Word documents should be accepted.

The client confirmed that OpenEditor is intended for Word documents. The development team still needs to confirm exactly which Word formats the processing engine can safely support, such as `.docx` and older `.doc` files.

Other files should not be automatically converted or parsed as though they were Word documents.

### File Size

The current client-confirmed maximum is approximately:

**20 MB**

If the file is larger than the limit, the user should be told before processing starts.

### Word Count

The current working maximum is approximately:

**15,000 words**

This is intended to prevent very large documents, such as books, from using excessive processing resources.

The final technical method for checking the word count still needs to be agreed with the development team.

### File Safety

OpenEditor should not trust a file only because its filename ends in `.doc` or `.docx`.

The backend should also check that the uploaded file is actually a supported document before processing it.

---

## 12. Edge Cases

The detailed error and advanced scenarios will be documented in the separate User Flow page.

Some important cases include:

- User uploads an `.rtf` file
- User uploads a `.pdf`
- User uploads a `.bat`, `.exe`, `.php` or `.html` file
- A malicious file is renamed to look like a Word document
- File is larger than 20 MB
- Manuscript is over the agreed word limit
- Document is empty
- Word document is corrupted
- Word document is password protected
- Upload fails because of a network problem
- Processing fails unexpectedly
- Processing reaches the 10-minute timeout
- User presses Cancel while processing
- Reference checking fails
- No formatting problems are found
- User leaves the results page before downloading
- User tries to process another document before downloading the current one
- MemberPress access expires while OpenEditor is being used

These scenarios should be discussed with UX so that the correct messages, warnings and screens can be designed.

---

## 13. Assumptions and Constraints

- The project only has three sprints, so the main OpenEditor workflow will be prioritised.
- The team will continue receiving feedback from Joseph Crawford and the client team.
- Example manuscripts will be needed for testing.
- The team expects to reuse parts of the existing CopyBot processing system.
- OpenEditor should not make changes directly to the live CopyBot environment during development.
- MemberPress and WordPress will continue to manage member access.
- OpenEditor will not keep a permanent history of uploaded manuscripts for the MVP.
- Only one manuscript will be processed at a time.
- Some features, such as cancelling processing, depend on what the existing backend can technically support.
- The frontend is planned to use Flask, Jinja2 and vanilla JavaScript and be deployed through Railway.

---

## 14. Questions to Confirm

Some decisions still need technical or client confirmation:

- Which Microsoft Word formats can the backend actually support: `.docx`, `.doc`, or both?
- Is 15,000 words the final manuscript limit?
- Which APA 7 formatting rules are the highest priority for the MVP?
- Which formatting problems should be automatically fixed and which should only be flagged?
- What should happen when Crossref cannot verify a reference or DOI?
- Can the current processing engine safely support a Cancel button?
- How should OpenEditor stop an active processing job when the user presses Cancel?
- What should happen if only part of the processing pipeline fails?
- What is the final method for securely passing MemberPress access from WordPress to the Flask application?
- When exactly should temporary uploaded and processed files be deleted?

---

## 15. Acceptance Criteria

The OpenEditor MVP should meet the following main requirements:

- A valid member can access OpenEditor through the existing membership system.
- A user without valid membership access cannot use OpenEditor.
- A user can upload a supported Word manuscript.
- Invalid or unsafe files are rejected before processing.
- Files over the agreed limits are rejected with a clear message.
- The user can see which manuscript is being processed.
- The processing page clearly shows that OpenEditor is still working.
- The agreed formatting and reference checks are run.
- The user always reaches a results page when processing completes.
- The results clearly show successful checks and any issues that still need attention.
- The user can download the processed manuscript.
- The user is warned before leaving if the processed document has not been downloaded.
- The user can return to the start and process another manuscript.
- Previous manuscripts are not stored as a document history.
- Temporary files are removed after they are no longer needed.
 
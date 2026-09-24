Updated after client meeting – 22 September 2026
These are the main changes and decisions that came from the latest client meeting. They should be used when updating the OpenEditor MVP requirements, Figma designs and frontend/backend work.

-----

## 1. File Upload Requirements

The file requirements should be clear and positive instead of focusing on what the user cannot do.

Requirement:
OpenEditor should clearly tell users what type of file they can upload and the supported limits before they choose a file.
**Accepts .docx files up to 20 MB and up to 15,000 words.**

Acceptance Criteria:
- The supported file type is clearly shown before upload
- The 20 MB file limit is clearly shown
- The 15,000-word limit is clearly shown
- The wording is simple and positive
- The same wording is used throughout the UI

-----

## 2. Results Page

The Results page should be simple and help the user understand that their document is ready and what they can download.

The client said the website does not need to show every change in detail because the Word document itself can show the changes using Track Changes. The main purpose of the page is to help the user get their processed document.

Requirement:
The Results page should give the user a simple summary and make the download options clear.

Acceptance Criteria:
- The user can clearly see that processing has finished
- A short summary of the result is shown
- Download options are easy to find
- The page does not need to show every individual document change
- Detailed changes can be viewed in the downloaded Word document
- The page stays simple and focused on the result
- Possible Output Formats

The client suggested having two versions of the document:
- Changes accepted
- Track Changes version

This still needs to be checked with Dev to see whether the current CopyBot output can support both versions.

-----

## 3. Download & File Expiry

The processed file should only be kept for a limited amount of time rather than being stored permanently.

The client discussed keeping the file temporarily so that users have time to contact support if something goes wrong. Around 24 hours was discussed, followed by automatic deletion.

Requirement:
Processed files should only be stored temporarily and should not become permanent document history.

Acceptance Criteria:
- The processed file is stored temporarily
- The file is automatically deleted after the agreed time
- There is no permanent document history
- The stored file only has the access needed for downloading
- The retention time can be changed if needed

-----

## 4. Download Errors and Support

If a download fails, the user should know what happened and what they can do next.

For major problems, Joseph suggested directing the user to technical support by email.

Requirement:
Download and processing errors should give users a clear explanation and an easy next step.

Acceptance Criteria:
- The user sees a clear message if a download fails
- The user can try the download again where possible
- Technical backend details are not shown
- Major problems include a way to contact technical support
- The support option is easy to find

**Tech Support email: TBC**

-----

## 5. MemberPress Access

Users should not be able to start using OpenEditor unless they have valid access.

The client described the member flow as checking whether the user is already signed in through MemberPress before they can upload a document.

Requirement:
OpenEditor should check the user's MemberPress access before allowing them to use the tool.

Acceptance Criteria:
- A valid MemberPress member can access OpenEditor
- A user without valid access cannot start processing
- OpenEditor does not need its own login page
- MemberPress continues to handle membership access
- The backend checks the relevant MemberPress access information

-----

## 6. Stripe Access

Users who pay for access should also have their access checked before they can use OpenEditor.

The client described a separate Stripe flow where the user pays and receives a Stripe session/token that can then be checked by OpenEditor.

Requirement: 
OpenEditor should check that a paid user has a valid Stripe session before allowing them to process a document.

Acceptance Criteria: 
- A successful payment gives the user valid access information
- OpenEditor checks the Stripe session before processing starts
- Expired or invalid Stripe sessions are rejected
- Payment handling stays outside the OpenEditor frontend
- Users do not need a separate OpenEditor account

-----

## 7. Session and Security

The client raised a security concern about someone getting access once and then being able to keep using the tool without being checked again.

A system is therefore needed to make sure users are still authorised before they use OpenEditor.

Requirement:
User access should be checked instead of giving someone permanent access after their first visit.

Acceptance Criteria:
- Access is checked before processing starts
- MemberPress users are checked through their membership access
- Paid users are checked through their Stripe session
- Expired or invalid access is rejected
- Old sessions cannot be reused indefinitely

Note:
A separate user database has not been confirmed as a requirement.
The current approach is to investigate MemberPress and Stripe authentication/session checks first. Michael mentioned that some way of keeping track of users may be needed, but he also noted that a full user-tracking system could add a lot of extra scope.

-----

## 8. Updated User Flow

Based on the latest discussion, the main flow is now:

Access Check
↓
Upload
↓
Checking / Processing
↓
Results
↓
Download

The access check happens before the user can upload a document.
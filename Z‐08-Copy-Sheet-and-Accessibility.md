[← Back to Home](Home)

# Z-08: Copy sheet and accessibility checklist

Applies to Z-02 to Z-05. Copy follows Ray's wiki deck. Target reading level is Grade 8, no jargon.

## Copy sheet

### Upload (Z-02)
| Element | Copy |
|---|---|
| Step label | STEP 1 OF 4 / UPLOAD |
| Heading | Upload your manuscript |
| Lead | OpenEditor formats your document to APA 7 and checks your references. Your file is temporary and is deleted once you download the result. |
| Drop zone | Drag and drop your Word document here |
| Browse button | Browse files |
| Rules | .doc or .docx only · 20 MB maximum · 15,000 words maximum |
| Continue button | Continue (disabled until a valid file is loaded) |
| File loaded | [filename] · [size] · [word count] · Ready to process |
| Change file button | Choose a different file |

Error messages: see the Z-02 Upload Error Copy page.

### Processing (Z-03)
| Element | Copy |
|---|---|
| Step label | STEP 2 OF 4 / PROCESSING |
| Heading | Correcting your manuscript |
| File name | [filename] · [size] |
| Status | Still working. Longer manuscripts take a few minutes. |
| Timer | Elapsed [time] · Stops automatically at 10:00 |
| Cancel button | Cancel |
| Carousel label | WHILE YOU WAIT |
| Carousel body | Placeholder, to be ported from index.html |

Cancel confirm modal: Cancel processing / Stop working on your manuscript? / Processing will stop and your upload will be deleted. You will need to upload your file again to start over. / Keep processing / Cancel and start over

Cancelled: Processing cancelled / You cancelled this job / Your upload has been deleted. Nothing was saved. You can upload your file again whenever you are ready. / Upload a file

Timed out: This took longer than ten minutes / Unable to finish processing your manuscript. Please try again. Your upload has been deleted. Complex documents with many tables or embedded objects are the usual cause. / Try again

### Results (Z-04)
Issues found: Your manuscript has been processed / Some formatting issues were found and changes have been made. / CHANGES MADE AUTOMATICALLY / THINGS TO REVIEW / Review the changes in your downloaded document. / Continue to download

No issues: Your manuscript was processed successfully / No major formatting issues were found. / CHECKS COMPLETED / Your processed document is ready to download. / Continue to download

### Download (Z-05)
Download: Your document is ready / Your processed manuscript is ready to download. Your processed file is temporary and will not be saved as document history. / Download processed document / Want to process another document? / Process another document

Post-download: Processing complete / Your document has been downloaded. This file is temporary and will not be saved as document history.

Guard modal: Download warning / Have you downloaded your document? / Your processed file will not be saved when you leave this page. / Download first / Continue without downloading

## Accessibility checklist

| Requirement | Applies to | Status |
|---|---|---|
| Drop zone reachable and operable by keyboard (Tab to focus, Enter or Space to open the file picker) | Upload | Dev dependency |
| Continue button communicates its disabled state to screen readers, not colour alone | Upload | Dev dependency |
| Inline errors announced when they appear (ARIA live region) and linked to the drop zone | Upload | Dev dependency |
| Progress indicator announces phase changes (ARIA live, polite) | Processing | Dev dependency |
| Elapsed time does not announce on every tick, only on phase change or timeout | Processing | Dev dependency |
| Carousel rotation does not steal focus and is not announced | Processing | Dev dependency |
| Modals trap focus, open focused on the first button, and close on Escape | Cancel confirm, Download guard | Dev dependency |
| Focus returns to the triggering element when a modal closes | Cancel confirm, Download guard | Dev dependency |
| Auto-fixed vs needs review distinguished by text and position, not colour alone | Results | Design, met |
| Every interactive element reachable by Tab in a logical order | All | Dev dependency |
| Layout holds at 360px viewport width | All | To verify |
| Text contrast meets 4.5:1 (black on white throughout, red error text checked) | All | Design, met |
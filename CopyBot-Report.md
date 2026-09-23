[← Back to Home](Home)

# CopyBot Report
 
**Language:** Python 
**Frontend:** Jinja / HTML + Vanilla js
**Framework:** Flask
**Hosted on:** Railway
 
## What can it do that the client wants
 
| Client Requirements | Does CopyBot do it | What CopyBot does instead |
|---|---|---|
| Accepts .docx files | ✅ Yes | – |
| Fixes structure, heading, and indentation issues in final doc | ❌ No | CopyBot only spots structure and heading issues and lists them in the summary. |
| Fixes citations in final doc | ⚠️ Not completely | CopyBot only auto-fixes citations when it has a valid DOI and the formatting is incorrect. |
| Returns a correctly formatted document without manual intervention | ❌ No | Automatic changes like citation fixes have to be accepted by the user in the Word document. Indentation and heading issues are listed as comments in the Word document for the user to fix on their own. |
| Formats according to APA7 | ⚠️ Not completely | CopyBot only formats the reference list according to APA7 standards. |
| Uses CrossRef API instead of generative AI to check citations | ⚠️ Not completely | CopyBot uses the CrossRef API for all citations first and falls back to generative AI if there is no DOI in the citation. |

### Note
- File handling(upload/download) exists in `main.py`. Temp files are cleaned up via `os.unlink()` calls throughout the processing services
## What Team OpenEditor would have to do
 
- Determine whether the CrossRef API can reliably verify a citation when no DOI is present. What is the fallback if CrossRef is unable to verify the DOI?
  **Relevant files:** `reference_checker.py`
- Remove manual accept/reject step from output. Automatic citation fixes need the user to confirm changes in word and heading/structure issues are listed as comments
  **Relevant files:** `output_generation.py`, `output_generation_samfix.py`
- Apply structure, heading, and indentation corrections to the final document instead of just flagging them. This involves writing a new module for correcting and adding indentation, which CopyBot does not currently handle.
  **Relevant files:** `output_generation.py`, `output_generation_samfix.py`
- Formatting the entire document according to the APA7 guidelines. This would require a new file.

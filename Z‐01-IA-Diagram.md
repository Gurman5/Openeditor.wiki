[← Back to Home](Home)

# Z-01: OpenEditor IA Diagram (Concept A)

Four canonical screens: Upload, Processing, Results, Download.
Entry is now a mandatory auth gate (Step 0) before Upload.
File retention is 7 days, keyed to MemberPress ID or Stripe session token.

Entry point · Error / exit state · Modal (popup) · Open question for Dev

```mermaid

flowchart TD
    MP(["MemberPress login\n(existing OAPA member, free)"]):::entry
    ST(["Stripe payment\n(non-member, ~$5 AUD)"]):::entry

    MP --> G
    ST --> G

    subgraph S1["STEP 1 OF 4: Upload"]
        U["Upload\ndrag-drop + browse\nrules shown: .docx, 20 MB, ~15k words"]
        UE["Inline red-text errors\nwrong type, fake .docx, over 20 MB,\nover word limit, empty, corrupted,\npassword-protected, network fail"]:::error
        U -. invalid file .-> UE
        UE -. pick another file .-> U
    end

    subgraph S0["STEP 0: Auth Gate (before tool)"]
        G{"Validate session"}
        GM["Check MemberPress\nREST API — is this\nan active member?"]
        GS["Check Stripe\nsession token — has\nthis person paid?"]
        GF["Access denied\n— no valid session"]:::error
        G --> GM
        G --> GS
        GM -- valid --> U
        GS -- valid --> U
        GM -- invalid --> GF
        GS -- invalid --> GF
        GF -. re-authenticate .-> MP
    end

    U -- "Continue (valid file)" --> C

    subgraph S2["STEP 2 OF 4: Processing"]
        C["Checking\nsub-state"]
        P["Processing\nfilename, progress bar,\nabstracts carousel, elapsed time"]
        C --> P
        CD{"Cancel?\nconfirm dialog"}:::modal
        TO["Timed out\nafter 10:00"]:::error
        CX["Cancelled"]:::error
        P -- Cancel --> CD
        CD -- confirm --> CX
        CD -- keep going --> P
        P -- "hits 10:00" --> TO
    end

    CX -- "fresh Upload, no file kept" --> U
    TO -- "Try again" --> U

    P -- done --> R

    subgraph S3["STEP 3 OF 4: Results"]
        R{"Any issues?"}
        RI["Issues found\nauto-fixed vs needs your review"]
        RN["No issues\nsuccess message"]
        R -- yes --> RI
        R -- no --> RN
    end

    RI --> D
    RN --> D

    subgraph S4["STEP 4 OF 4: Download"]
        D["Download\nonly chance to download"]
        DD["Downloaded"]
        G2{"Guard modal\nHave you downloaded\nyour file?"}:::modal
        D -- Download --> DD
        D -- "Process another or leave\nbefore downloading" --> G2
        G2 -- "go back" --> D
        G2 -- confirm --> U
    end

    DD -- "Process another, no guard" --> U

    OQ1["Open: what if job fails mid-run?"]:::open
    P -.- OQ1

    classDef entry fill:#eeeeee,stroke:#333,color:#000
    classDef error fill:#fde2e2,stroke:#c0392b,color:#000
    classDef modal fill:#fff4d6,stroke:#b7950b,color:#000
    classDef open fill:#ffffff,stroke:#888,stroke-dasharray:4 3,color:#000
```
## State Inventory
Screen | State or error | How it's shown | What happens next
-- | -- | -- | --
Auth Gate (Step 0) | Member arrives via MemberPress | Outside the tool (WordPress) | MemberPress REST API call validates session
Auth Gate (Step 0) | MemberPress session valid | Outside the tool | Goes to Upload
Auth Gate (Step 0) | Non-member arrives, pays ~$5 AUD via Stripe | Outside the tool (Stripe checkout) | Stripe issues session token, redirects to hidden URL
Auth Gate (Step 0) | Stripe session token valid | Hidden URL check | Goes to Upload
Auth Gate (Step 0) | MemberPress session invalid | Access denied screen | Re-authenticate via MemberPress
Auth Gate (Step 0) | Stripe session token invalid | Access denied screen | Re-authenticate via Stripe
Upload (Step 1 of 4) | Default, rules shown | Screen | User picks a file
Upload (Step 1 of 4) | Valid file loaded | Screen, Continue enabled | Continue to Processing
Upload (Step 1 of 4) | Wrong file type | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Fake .docx (wrong content) | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Over 20 MB | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Over word limit (~15k) | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Empty file | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Corrupted file | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Password protected file | Inline red text | Stays on Upload
Upload (Step 1 of 4) | Network fail mid-upload | Inline red text | Stays on Upload, retry
Processing (Step 2 of 4) | Checking | Sub-state | Moves to Processing automatically
Processing (Step 2 of 4) | Processing | Screen | Goes to Results when done
Processing (Step 2 of 4) | Browser closed mid-process | Server continues running | File saved to server on completion
Processing (Step 2 of 4) | Cancel confirm | Modal | Confirm → Cancelled; Keep going → Processing
Processing (Step 2 of 4) | Cancelled | State | Fresh Upload, no file kept
Processing (Step 2 of 4) | Timed out (10:00) | State | Try again → Upload
Processing (Step 2 of 4) | Job fails mid-run | Open question for Dev | TBC
Results (Step 3 of 4) | Issues found | Screen state | Continue to Download
Results (Step 3 of 4) | No issues | Screen state | Continue to Download
Download (Step 4 of 4) | Ready to download | Screen | User downloads
Download (Step 4 of 4) | Leaving before downloading | Guard modal | Go back → stays on Download; Confirm → fresh Upload
Download (Step 4 of 4) | Downloaded | Screen state | Process another → Upload, no guard


[← Back to Home](Home)

# Z-01: OpenEditor IA Diagram (Concept A)

Four canonical screens: Upload, Processing, Results, Download. Checking is a sub-state of Processing, so the progress indicator reads STEP 1 to 4 OF 4. No paywall screen: members enter free via MemberPress, non-members pay \~$5 AUD before reaching the tool.

Entry point

Error / exit state

Modal (popup)

Open question for Dev

```mermaid

flowchart TD
    M(["Member entryvia MemberPress, free"]):::entry
    N(["Non-member entrypays ~$5 AUD first"]):::entry

    M --> U
    N --> U

    subgraph S1["STEP 1 OF 4: Upload"]
        U["Uploaddrag-drop + browserules shown: .doc/.docx, 20 MB, ~15k words"]
        UE["Inline red-text errorswrong type, fake .docx, over 20 MB,over word limit, empty, corrupted,password-protected, network fail"]:::error
        U -. invalid file .-> UE
        UE -. pick another file .-> U
    end

    U -- "Continue (valid file)" --> C

    subgraph S2["STEP 2 OF 4: Processing"]
        C["Checkingsub-state"]
        P["Processingfilename, progress bar,abstracts carousel, elapsed time"]
        C --> P
        CD{"Cancel?confirm dialog"}:::modal
        TO["Timed outafter 10:00"]:::error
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
        RI["Issues foundauto-fixed vs needs your review"]
        RN["No issuessuccess message"]
        R -- yes --> RI
        R -- no --> RN
    end

    RI --> D
    RN --> D

    subgraph S4["STEP 4 OF 4: Download"]
        D["Downloadonly chance to download,file deleted after leaving"]
        G{"Guard modalHave you downloaded your file?"}:::modal
        DD["Downloaded"]
        D -- Download --> DD
        D -- "Process another or leavebefore downloading" --> G
        G -- "go back" --> D
    end

    G -- confirm --> U
    DD -- "Process another, no guard" --> U

    OQ1["Open: what if the job fails mid-run?"]:::open
    P -.- OQ1

    classDef entry fill:#eeeeee,stroke:#333,color:#000
    classDef error fill:#fde2e2,stroke:#c0392b,color:#000
    classDef modal fill:#fff4d6,stroke:#b7950b,color:#000
    classDef open fill:#ffffff,stroke:#888,stroke-dasharray:4 3,color:#000
```

## State inventory

| Screen | State or error | How it's shown | What happens next |
| --- | --- | --- | --- |
| Entry | Member arrives (MemberPress, free) | Outside the tool | Goes to Upload |
| Entry | Non-member pays \~$5 AUD | Outside the tool | Goes to Upload |
| Upload (Step 1 of 4) | Default, rules shown | Screen | User picks a file |
| Upload (Step 1 of 4) | Valid file loaded | Screen, Continue enabled | Continue to Processing |
| Upload (Step 1 of 4) | Wrong file type | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Fake .docx (wrong content) | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Over 20 MB | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Over word limit (\~15k) | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Empty file | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Corrupted file | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Password protected file | Inline red text | Stays on Upload |
| Upload (Step 1 of 4) | Network fail mid-upload | Inline red text | Stays on Upload, retry |
| Processing (Step 2 of 4) | Checking | Sub-state | Moves to Processing automatically |
| Processing (Step 2 of 4) | Processing | Screen | Goes to Results when done |
| Processing (Step 2 of 4) | Cancel confirm | Modal | Confirm → Cancelled; Keep going → Processing |
| Processing (Step 2 of 4) | Cancelled | State | Fresh Upload, no file kept |
| Processing (Step 2 of 4) | Timed out (10:00) | State | Try again → Upload |
| Processing (Step 2 of 4) | Job fails mid-run | Open question for Dev | TBC |
| Results (Step 3 of 4) | Issues found | Screen state | Continue to Download |
| Results (Step 3 of 4) | No issues | Screen state | Continue to Download |
| Download (Step 4 of 4) | Ready to download | Screen | User downloads |
| Download (Step 4 of 4) | Leaving before downloading | Guard modal | Go back, or confirm → fresh Upload |
| Download (Step 4 of 4) | Downloaded | Screen state | Process another → Upload, no guard |
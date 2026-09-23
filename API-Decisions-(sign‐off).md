[← Back to Home](Home)

# API Decisions (sign-off)

Decisions below need explicit client (Joey) sign-off before shipping. See the full technical contract: [docs/api-contract.md](https://github.com/Well-0/Openeditor/blob/main/docs/api-contract.md)

- [ ] **Carousel default** - abstract carousel on the Processing screen defaults to ON (`CAROUSEL_ENABLED=true`), with a fallback article if the live feed fails. Confirm this is acceptable, or should it default OFF until fully tested?
- [ ] **Download retry rule** - first *successful, complete* download marks the file as consumed on the frontend; the file stays available server-side until the 24h TTL, so a failed/interrupted download can be retried without re-uploading. Confirm this matches expectations.
- [ ] **Clean vs. tracked-changes preview** - not feasible this sprint (would require a second pipeline run or new endpoint). Contract returns tracked-changes only. Confirm this is acceptable for this sprint, with a toggle logged as a future enhancement.
- [ ] **24h file TTL** - matches Darian's proposal, already confirmed fine by Joey per the transcript. Listed here as a checkpoint, not an open question.
- [ ] **Upload limits (20MB / 15k words vs backend's current 16MB / 10k words)** - need to confirm final limits before backend env vars are updated to match.
# Public release checklist｜公開發行清單

## Portfolio documentation
- [x] Public repository established
- [x] English and Traditional Chinese product introduction
- [x] Brand story, architecture, historical evidence and known limitations
- [x] Six designated public brand assets transferred and checked against the original Drive downloads (byte-for-byte / SHA-256)
- [ ] Sanitized actual UI screenshots or synthetic demonstrations (brand artwork does not satisfy this item)

## Source and binary publication gates
- [ ] Independent public source, configuration, paths, process and port isolation
- [ ] Private identities, credentials, history, fixtures and embedded resources audited
- [ ] Original dynamic mascot engine and private art excluded; public resources validated
- [ ] DEFECT-01 / DEFECT-06 and authorization-boundary tests
- [ ] DEFECT-05 / DEFECT-10 and related regressions
- [ ] Generic local/Drive first-run setup
- [ ] Setup Assistant and Prompt Studio verified
- [ ] Go vet/test, public Windows x64 build and PE checks
- [ ] Native Windows acceptance and explicit OAuth/Drive acceptance results
- [ ] Clean release ZIPs, manifest, SHA-256 checksums and read-back verification
- [ ] Licensing and third-party notices reviewed
- [ ] Publish release tag and verified artifacts

This checklist reflects evidence, not intended deadlines. A portfolio preview is distinct from an installable release.

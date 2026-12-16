# Changelog

Every release of `tailscale-mcp`, newest first. Generated from the commit
history by [git-cliff](https://git-cliff.org); do not edit by hand.

## 2.1.3 — 2026-12-16

### Fixed

- Say a write that ran out of budget may have been applied (Q199)

### Tests

- A write that ran out of budget says it may have been applied

## 2.1.2 — 2026-12-15

### Fixed

- Say a write whose answer was lost may have been applied (Q198)

### Tests

- A write whose answer was lost says it may have been applied

### Housekeeping

- Take serde 1.0.230, 1.0.229 was yanked (Q197)

## 2.1.1 — 2026-12-07

### Fixed

- Take serde_json 1.0.157 for RUSTSEC-2026-0649 and 0650 (Q196)

### Documentation

- Record why the 2026-11-19 drift waits for Frank (Q190)
- Record the 2026-11-26 drift, still waiting on Q190 (Q193)
- Record the 2026-12-03 drift, a new Service id field waits for Frank (Q194)

### Housekeeping

- Ignore RUSTSEC-2026-0543, chrono unmaintained via rmcp (Q191)
- Take url 2.5.9 for RUSTSEC-2026-0592, Url::origin unreachable here (Q192)
- Take pin-project-lite 0.2.19, 0.2.17 was yanked (Q195)

## 2.1.0 — 2026-11-13

### Documentation

- Give the second Q156 the free number Q163 (Q183)
- Note what rmcp 3.7.0 changed since the 3.2.0 study
- Record why the post-2.0.5 re-vendors hold the release (Q185)

### Build and CI

- Rust 1.100.0 (MSRV 1.100)

### Housekeeping

- Re-vendor the API description served on 2026-10-26
- Re-vendor the API description served on 2026-10-29
- Take rmcp 3.9.0 for RUSTSEC-2026-0462
- Re-vendor the API description served on 2026-11-13

## 2.0.5 — 2026-10-26

### Fixed

- Finish a crates.io publish that stopped halfway

### Documentation

- A crates.io rerun does not skip crates already uploaded (Q181)

### Build and CI

- Pull the Rust base image from Google's mirror of Docker Hub

## 2.0.4 — 2026-10-26

### Fixed

- Spell policy validate tests entries as objects
- Send ttlMs and cacheScope on every listing under 2026-07-28
- Take rustls 0.23.46 for RUSTSEC-2026-0346 to 0349
- Take tokio 1.54.1, rustls-webpki 0.103.16 and webpki-roots 1.0.11

### Documentation

- Hold 2.0.4 while the container base image is rate-limited (Q180)

### Tests

- Every listing under 2026-07-28 carries ttlMs and cacheScope

## 2.0.3 — 2026-10-10

### Fixed

- Report meets_floor as null when the version cannot be read
- Name the missing binary or credential when no surface is available

### Documentation

- Say which two of the eleven local-file tools touch no file

### Tests

- A version that cannot be read is not said to meet the floor
- The shipped-version check proves it catches the status it was written for
- A server with no surface names the binary and the credential it lacks

## 2.0.2 — 2026-10-10

### Fixed

- Ask a tailscale that lives in an app bundle however PATH reaches it

### Changed

- Drop the unused registry accessor and two branches build() never reaches

### Documentation

- Record how the four weak tests were tightened (Q177)

### Tests

- A search path into the app bundle still reaches the CLI behind it
- A README preset count is read as a number, not found inside one
- Drop the toolset-surface check, which compares surface() with itself
- A description claims a place on disk, not just the word "file"
- The secret test claims only that clientSecret is sent, not that answers drop it

### Build and CI

- Pass the profile path through to instrumented children

## 2.0.1 — 2026-10-09

### Fixed

- Refuse an argument to a tool that takes none

### Documentation

- Note the fields the API description gained by 2026-10-09

### Tests

- An update that changes nothing is refused before it is sent
- A broken pipe or an unwritable secret file is a CLI failure
- A tool name the protocol or our prefixes would not allow is refused
- A lowercase bearer scheme is admitted like the capitalised one
- A bounded transfer, certificate, watch, probe or wait bounds the process too
- The funnel tier check names both funnel tools rather than a prefix

### Build and CI

- Quote the version in a pattern, end sha256sum's options
- Skip the failing-test commit ahead of the 2.0.1 fix

## 2.0.0 — 2026-10-09

### Added

- **Breaking:** Refuse an argument a tool does not take

### Fixed

- Match the operator hint, not the bare word
- Refuse a base URL with a query or fragment
- Refuse a tailnet named . or ..

### Changed

- **Breaking:** Remove the stdin, discovery and file-reading API nothing calls
- **Breaking:** Remove RequestBuilder::budget
- **Breaking:** Make every model non-exhaustive, with Default

### Tests

- Prune the 150 tests the test-audit bar marks least useful
- Send multiUse, the name the invite parameter has
- A refusal by name reaches no control plane
- Give every session a fake control plane

### Build and CI

- Exempt 9fff35e from the commit-message check
- Mark breaking entries, skip four test-first commits
- Pull the Rust base image from AWS's mirror of Docker Hub

### Housekeeping

- Drop CLAUDE.md; Claude Code reads AGENTS.md natively
- Re-vendor the API description served on 2026-10-09

## 1.3.2 — 2026-10-07

### Fixed

- Take rustls 0.23.45 for RUSTSEC-2026-0285

### Documentation

- Record the Show HN and r/Tailscale announcements (Q159-Q162)

### Build and CI

- Ask weekly whether the vendored description still matches the served one

### Housekeeping

- Re-vendor the API description served on 2026-10-07

## 1.3.1 — 2026-09-07

### Fixed

- Prefer the shim the macOS applications install

## 1.3.0 — 2026-09-07

### Added

- Offer devices as audit subjects, without burying the rest

### Build and CI

- Select the stable channel with rust-toolchain.toml

## 1.2.2 — 2026-09-07

### Fixed

- Refuse to delete a tailnet named `-`

## 1.2.1 — 2026-09-06

### Fixed

- Say only what is true of the session being spoken to

## 1.2.0 — 2026-09-06

### Added

- Offer values for the slots that have a knowable set

### Fixed

- Accept the device identifiers the instructions promise

### Documentation

- Ticket 32, device identifiers and argument completions

## 1.1.0 — 2026-09-06

### Fixed

- Five parameters reached a model with nothing saying what they are (Q135)
- The session redactor held no secrets, four releases running (Q136)
- A prompt was offered in sessions holding none of its tools

### Changed

- Say what the public library is for, and drop what nothing calls

### Documentation

- Ticket 31 said the token conversion had not landed, four releases on (Q134)
- Step 6 was done, and my reason for doubting it was wrong (Q137)
- Record removing the last hand-publishing credential (Q138)

### Build and CI

- The runbook asked for a release commit cliff does not skip

## 1.0.4 — 2026-09-05

### Fixed

- The release never told the tap, because GITHUB_TOKEN cannot (Q132)
- The tool listing printed a floor as though it were a tier (Q133)

### Documentation

- Say why an OAuth client is the better credential to leave in a config
- Split pointing a client at it from giving it a credential
- Put both credential shapes before the argument for choosing

## 1.0.3 — 2026-09-05

### Fixed

- The startup note named toolsets the session offers nothing from
- The public-bind refusal did not parse as a sentence
- Version said it also speaks the protocol it just named
- Tools ignored the surface switches it accepts and documents
- The result cap did not cover resources
- The instructions named toolsets the session had just said were hidden
- Two more places named a toolset the session does not offer

### Documentation

- Ticket 26's tailnet run is no longer outstanding
- Ticket 26's write path is blocked by the billing plan
- The Homebrew channel was documented but never published (ticket 29)
- The tap follows the release rather than being pushed to (Q124)
- Record that the tap now follows the release by itself
- A private channel for reporting a vulnerability

### Tests

- Call the DNS tool that exists (ticket 26)
- The write path, as far as a real tailnet will take it (ticket 26)

### Build and CI

- Poke the tap when a release publishes (Q125)
- Let the tap poke be run by hand, and say when its token is missing
- Keep asking about advisories after the pushes stop (Q126)
- Move off the actions that still target Node 20

## 1.0.2 — 2026-09-05

### Documentation

- Record the three calls the 1.0.0 bootstrap forced

### Build and CI

- Publish by trusted publishing, not by token (ticket 31)

## 1.0.1 — 2026-09-05

### Fixed

- The two things crates.io and the MCP registry refused

## 1.0.0 — 2026-09-05

### Added

- Five ways to install the server (ticket 29)

### Documentation

- The README and the reference pages (ticket 30)

### Build and CI

- Build, checksum and publish a tagged release (ticket 28)
- Set the default toolchain without --default

### Changes

- Initial commit
- Skeleton, core plumbing and server bootstrap (tickets 01-06)
- Contract test harness (ticket 07)
- Add the local status toolset: 25 read-tier tools
- Add the local preferences toolset: 8 tools that change this node
- Add the serve and funnel toolset: 10 tools that publish from this node
- Add the local files toolset: 11 tools that touch the local filesystem
- Add the tailnet lock toolset: the eight tools that change the trust root
- Add the debug toolset: 22 readers and 8 runtime knobs
- Add the passthrough: one tool for a command no other tool covers
- Ticket 15 — control-plane REST client foundation
- Typed models and the schema drift tripwire (ticket 16)
- Devices and posture toolsets (ticket 17)
- DNS and policy toolsets (ticket 18)
- Ticket 18 review fixes, and the models ticket 19 needs
- Keys, users, invitations, contacts and settings (ticket 19)
- Ticket 19 review: stop requiring what the API does not
- Webhooks, services, OAuth apps, logging and organisation (ticket 20)
- Self-severing detection, and stop gating on open enums (tickets 20 review, 21)
- Nine resources and three prompts (ticket 22)
- Apply the ticket 21-22 reviews
- Serve MCP over Streamable HTTP (ticket 23)
- Four subcommands and the policy pair (tickets 24, 25)
- End-to-end tests against a real node and tailnet (ticket 26)
- Continuous integration, and the Linux bug it found (ticket 27)



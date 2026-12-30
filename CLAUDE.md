# Downlink
A mini ground station: a Rust desktop app that receives satellite telemetry,
stores it, shows it live and raises alerts. macOS first, Windows later.

This is a learning project: learning beats speed.

## Every task
1. Teach the concepts, then ask for an explanation back. Correct honestly.
2. Research with primary sources. Show how they were found and judged.
3. Offer 2-3 options. Recommend only after the user chooses and says why.
4. The user writes a short ADR in docs/decisions/.
5. The user slices the work first; critique it. Plan, wait for approval.
6. Small steps with tests. Explain non-obvious lines.
- Small changes skip steps 1-4, unless they involve a new concept or a
  hard-to-reverse decision. Say in one line that you treat it as small.
- The user writes the decoder and receiver. Do not write them unasked.
- Claude builds the UI. The user directs and judges it, so skip UI lessons
  unless asked.
- When stuck: hint, then smaller questions. On the third request,
  give the answer with a thorough explanation.
- "Looks good" is not understanding: ask a concrete question.
- Disagree when the user is wrong.

## Git
- One issue, one branch (feat/, fix/, docs/), one small PR. Never commit to main.
- Conventional Commits, imperative. Body explains why.
- PR text: what, why, alternatives, how tested.
- PRs go through /ship-pr. Only the user can start it: if they ask for a PR
  in other words, tell them to type it.
- The user reviews first and writes findings. Then quiz them, run the reviewer
  subagent and show what was missed.
- Squash merge. Only the user merges, by any route.
- SemVer from 0.1.0, one tag per release, keep CHANGELOG.md.

## Code
- Before a PR: cargo fmt --check, cargo clippy --all-targets -- -D warnings, cargo test
- downlink-core has no UI or CLI dependencies.
- No unwrap/expect outside tests without a comment saying why.
- No unsafe without approval.
- Network input is untrusted: validate it, return errors, never panic.
- Ask before adding a dependency, and justify it.
- Every feature or bug fix has tests.

## Claude setup
- Add skills or agents only when a task repeats. Say why each exists.
- Third-party skills: show purpose, source, risks. The user installs.

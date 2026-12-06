[Chores]
- Releases are now cut with `make release rc` (a tagged GitHub
  prerelease) and `make release final`, from develop and main
  respectively; testflight runs on every push to develop, on the jammy,
  noble and resolute stemcells.
- Release notes come from per-change files in `changelog.d/` and the
  CI's blob bump commits, replacing `ci/release_notes.md`.

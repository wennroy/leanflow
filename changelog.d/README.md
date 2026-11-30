# Pending changelog entries

This directory holds **unreleased changelog entries**, one small file per
change. They are folded into the `CHANGELOG.md` next to this directory when a
release is cut, and the consumed files are deleted.

Because every change gets its own file, parallel branches and git worktrees
never edit the same lines, so merging them cannot produce changelog conflicts.

## Adding an entry

Create a new file named `<YYYYMMDD-HHMMSS>-<short-slug>.md` (for example
`20250115-143012-csv-export.md`) and write the entry under Keep a Changelog
category headings:

```markdown
### Added
- Added CSV export to the reports page.
```

- Categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`,
  `Security`. One file may use several.
- Prefix incompatible changes with `**BREAKING:**`.
- Add a new file rather than editing an entry that came from another branch.

## At release time

Every file here except this `README.md` is merged by category into a new dated
section of `CHANGELOG.md`, together with anything still listed under its
`[Unreleased]` heading, and the consumed files are deleted. Keep this
`README.md`: it marks the project as using changelog fragments.

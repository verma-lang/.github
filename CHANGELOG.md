# Changelog

## 1.8.0

- The version is now defined in one place: `verma --version`, the REPL banner and the language server
  all report the version in `package.json`.
- `verma --help`, `-h` and `help` print the command list and exit with status 0. Running `verma` with no
  command, an unknown command, or a command missing its file argument prints a short message plus the
  command list and exits with status 1.
- Fixed the help text, where the `--version` line sat under "Options for run, test and repl".
- `run`, `build`, `dis`, `check` and `fmt` now report an unreadable or missing file in one line
  (`verma run: cannot read 'x.vrm': file not found`) instead of a Node.js stack trace. `fmt` on a path
  that does not exist now says so.
- `verma install --frozen` now says "1 package verified" instead of "1 packages verified".
- Package metadata: the `files` list now matches what is shipped (the license is `LICENSE.md`; the
  missing `SPEC.md` and `INSTALL.md` entries are gone), the license field points at `LICENSE.md`, and
  development-only scripts and dependencies that referred to files outside the package were removed.
- README: corrected the version numbers, the license summary and the broken license link, and removed
  references to files that are not part of the package.

# 01: The gate names the crashing specification and reports the rest

**What to build:** when upstream's checker panics during an `alliumpy gate` run, the gate
finds the specification or specifications that crash it, for example by running the
checker on each file alone. It names each one as "the checker could not report" and
still prints the ordinary report and closing count for every other file. The exit
status stays 3.

Today one crashing specification hides every other file's results. The gate runs
upstream's `check` and then `analyse` once each, in process, over every path, and the
panic ends the whole invocation. Running the gate on a directory holding `z/х`, which
panics upstream's parser, next to a healthy specification exits 3 and prints nothing
about the healthy file.

**Blocked by:** none

**Status:** ready-for-agent

**Open point, to settle with the maintainer before building:** a specification checked
alone loses what it imports from other specifications, so its report can differ from
the report of a run over the whole set. Do the reports from per-file runs count as the
gate's result, or does the gate only name the crashing file and report the other files
when that is safe, for example when none of them imports from another?

- [ ] A pytest case puts a crashing specification, `z/х`, next to a healthy one. The
      gate shows the healthy file's diagnostics, names the crashing file and exits 3,
      in both the `text` and `github` formats.
- [ ] Decision 0019's exit-status section is amended to say what status 3 now reports.
- [ ] The packaging specification under `specs/` moves with the change, and
      `just specs-gate` is green.
- [ ] `allium` is unchanged, and `just parity` is green.
- [ ] `just check` ends with `All checks passed and the worktree is unchanged.`

<!-- NEWS.md is maintained by https://fledge.cynkra.com, contributors should not edit this file -->

# dblog 0.0.0.9055

## Continuous integration

- Sync the workflows with cynkra/cynkratemplate (#55).


# dblog 0.0.0.9054

## Chore

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/46986969013


# dblog 0.0.0.9053

## Chore

- Tidy DESCRIPTION with usethis::use_tidy_description() (#54).


# dblog 0.0.0.9052

## Continuous integration

- Sync the workflows with cynkra/cynkratemplate (#53).


# dblog 0.0.0.9051

## Chore

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/38032779007


# dblog 0.0.0.9050

## Continuous integration

- Run coverage checks after pkgdown push.

## Uncategorized

- Feat(ci): Render `README.md` and `index.md` in CI (cynkra/cynkratemplate#118).


# dblog 0.0.0.9049

- Refactor(ci): Serve the revdep scripts with the actions instead of copying them (cynkra/cynkratemplate#149).

- Feat(ci): Run R-hub checks on every `cran-*` push, through `rhub-setup` and `rhub-check` actions (cynkra/cynkratemplate#145).

- Feat(ci): Report coverage on pull requests from this repository (cynkra/cynkratemplate#146).

- Ci: Bound every job with `timeout-minutes` (cynkra/cynkratemplate#144).

- Fix(revdep2): Let a slice with no packages check nothing instead of failing (cynkra/cynkratemplate#150).

- Feat: Build a binary package in every check job and share it as an artifact (cynkra/cynkratemplate#141).

- Fix(ci): Collect the fleet's workflow fixes after the move to central actions (cynkra/cynkratemplate#139).


# dblog 0.0.0.9048

## Documentation

- Break lines at meaning boundaries (#49).

- Harmonize README and pkgdown front page rendering (#48).


# dblog 0.0.0.9047

## Chore

- Remove Copilot setup steps.

## Continuous integration

- Align with cynkratemplate.

## Uncategorized

- Refactor(ci): Serve the actions from this repository instead of copying them (cynkra/cynkratemplate#121).

- Refactor(ci): Move every script out of the workflows and into a named action (cynkra/cynkratemplate#120).

- Refactor(ci): Make an action of what the workflows say more than once.

- Refactor(ci): Move every script that could change out of the workflows.

- Refactor(ci): Extract the last three scripts, which only a named action can hold.

- Fix(ci): Keep the raw name expression out of the running job's step list (cynkra/cynkratemplate#119).

- Fix(fledge): Push the bump to the default branch wherever that is allowed (cynkra/cynkratemplate#117).

- Fix(ci): Make a failing `rcc` run say what failed, and link to it (cynkra/cynkratemplate#115).

- Fix(ci): Exempt deprecation warnings from the roxygenize warning gate (cynkra/cynkratemplate#114).


# dblog 0.0.0.9046

## Features

### ci

- Align the `revdep2`, `revdep4` and `revdepx` subsystems with `rigraph`.

## Uncategorized

- Ci: Fail the roxygenize step on roxygen2 warnings (#111).


# dblog 0.0.0.9045

## Bug fixes

### ci

- Backport kit fixes from `rigraph`, `duckdb-r` and `dm`.


# dblog 0.0.0.9044

## Continuous integration

- Wrap the commit status update into an action.

- Route ccache through one-word compiler wrappers on Unix.

- Name every step and restore the log entry `setup-pandoc` swallows.


# dblog 0.0.0.9043

## Continuous integration

- Add sharded `revdep2` workflow.

## Uncategorized

- Ci: Harden `workflow_run` workflows against untrusted pull requests (#106).

- Ci: Pin third-party actions to commits and let Renovate keep them pinned (#105).


# dblog 0.0.0.9042

## Chore

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/30974892596

## Continuous integration

- Remove unused pr-commands workflow.

## Uncategorized

- Ci: Give every workflow and job an explicit `permissions` block (#103).

- Ci: Pass workflow context through the environment, not into script text (#102).

- Ci: Add a Windows arm64 (`windows-11-arm`) check on R-release (#99).


# dblog 0.0.0.9041

- Ci: Run all smoke-test checks even when one fails (#97).

- Ci: Apply matrix `env` vars in the workflow, not in custom actions (#95).

- Ci: Link the responsible workflow run in snapshot update PRs (#96).


# dblog 0.0.0.9040

## Continuous integration

- Lock down `format-suggest` egress (audit → block).


# dblog 0.0.0.9039

## Bug fixes

### ci

- Emit empty package matrix when there are no (rev)deps.

## Uncategorized

- Ci: Harden `format-suggest` against `pull_request_target` pwn requests (#93).


# dblog 0.0.0.9038

## Continuous integration

- Run on Ubuntu 26.04.

- Align workflows with template.


# dblog 0.0.0.9037

## Continuous integration

- Update ccache-action reference.

- Bump action version.


# dblog 0.0.0.9036

- Ci: Unify fledge.yaml across cynkratemplate and fledge (#86).


# dblog 0.0.0.9035

## Chore

- Add ccache to `.gitignore` and `.Rbuildignore`.

## Continuous integration

- Create snapshot update PR against correct branch.

- Add reference to `/apply-patch` workflow in commit message.

- Clarify rationale for not deploying on schedule.


# dblog 0.0.0.9034

## Continuous integration

- Only run fledge on pushes to main.


# dblog 0.0.0.9033

## Continuous integration

- Tweak fledge workflow and ccache action.


# dblog 0.0.0.9032

## Chore

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/25394356053

## Continuous integration

- Cosmetics.

- Bump action versions.

- Install clang-format-21.

- Align fledge workflow.

- Harmonize.


# dblog 0.0.0.9031

## Continuous integration

- Fix comment (#47).

- Tweaks (#46).

- Test all R versions on branches that start with cran- (#45).


# dblog 0.0.0.9030

## Continuous integration

- Fix comment (#47).

- Tweaks (#46).

- Test all R versions on branches that start with cran- (#45).


# dblog 0.0.0.9029

## Continuous integration

- Install binaries from r-universe for dev workflow (#44).


# dblog 0.0.0.9028

## Continuous integration

- Fix reviewdog and add commenting workflow (#43).


# dblog 0.0.0.9027

## Chore

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/17451415476

- Auto-update from GitHub Actions.

  Run: https://github.com/r-dbi/dblog/actions/runs/14636222154

## Continuous integration

- Use workflows for fledge (#42).

- Sync (#41).

- Use reviewdog for external PRs (#40).

- Cleanup and fix macOS (#39).

- Format with air, check detritus, better handling of `extra-packages` (#38).

- Enhance permissions for workflow (#37).

- Permissions, better tests for missing suggests, lints (#36).

- Only fail covr builds if token is given (#35).

- Always use `_R_CHECK_FORCE_SUGGESTS_=false` (#34).

- Correct installation of xml2 (#33).

- Explain (#32).

- Add xml2 for covr, print testthat results (#31).

- Fix (#30).

- Sync (#29).


# dblog 0.0.0.9026

## Continuous integration

- Avoid failure in fledge workflow if no changes (#28).


# dblog 0.0.0.9025

## Continuous integration

- Fetch tags for fledge workflow to avoid unnecessary NEWS entries (#27).


# dblog 0.0.0.9024

## Continuous integration

- Use larger retry count for lock-threads workflow (#26).


# dblog 0.0.0.9023

## Continuous integration

- Ignore errors when removing pkg-config on macOS (#25).


# dblog 0.0.0.9022

## Continuous integration

- Explicit permissions (#24).


# dblog 0.0.0.9021

## Continuous integration

- Use styler from main branch (#23).


# dblog 0.0.0.9020

## Continuous integration

- Need to install R on Ubuntu 24.04 (#22).

- Trigger run (#16).

- Use Ubuntu 24.04 and styler PR (#20).


# dblog 0.0.0.9019

## Continuous integration

  - Correctly detect branch protection (#19).


# dblog 0.0.0.9018

## Continuous integration

  - Use stable pak (#18).


# dblog 0.0.0.9017

## Continuous integration

  - Trigger run (#17).
    
      - ci: Trigger run
    
      - ci: Latest changes


# dblog 0.0.0.9016

## Continuous integration

  - Trigger run (#16).

  - Use pkgdown branch (#15).
    
      - ci: Use pkgdown branch
    
      - ci: Updates from duckdb


# dblog 0.0.0.9015

## Continuous integration

  - Install via R CMD INSTALL ., not pak (#14).
    
      - ci: Install via R CMD INSTALL ., not pak
    
      - ci: Bump version of upload-artifact action


# dblog 0.0.0.9014

## Chore

  - Auto-update from GitHub Actions.
    
    Run: https://github.com/r-dbi/dblog/actions/runs/10425482998

  - Auto-update from GitHub Actions.
    
    Run: https://github.com/r-dbi/dblog/actions/runs/10200110967

  - Auto-update from GitHub Actions.
    
    Run: https://github.com/r-dbi/dblog/actions/runs/9728444611

  - Auto-update from GitHub Actions.
    
    Run: https://github.com/r-dbi/dblog/actions/runs/9691619402

## Continuous integration

  - Install local package for pkgdown builds.

  - Improve support for protected branches with fledge.

  - Improve support for protected branches, without fledge.

  - Sync with latest developments.

  - Use v2 instead of master.

  - Inline action.

  - Use dev roxygen2 and decor.

  - Fix on Windows, tweak lock workflow.

  - Avoid checking bashisms on Windows.

  - Better commit message.

  - Bump versions, better default, consume custom matrix.

  - Recent updates.


# dblog 0.0.0.9013

- Internal changes only.


# dblog 0.0.0.9012

- Internal changes only.


# dblog 0.0.0.9011

- Internal changes only.


# dblog 0.0.0.9010

- Internal changes only.


# dblog 0.0.0.9009

- Harmonize yaml formatting.

- Revert changes to matrix section.

- Reduce parallelism.

- Also check dev on cran-* branches.

- Update hash key for dev.

- Remove R 3.3.

- Merge pull request #12 from r-dbi/f-safe-deparse.

- Work around problems with names containing backslashes in `deparse()` (#12).

- Work around duckdb storing external pointers in the driver object.

- Add dbCreateTable() and dbAppendTable() methods.


# dblog 0.0.0.9008

- New `dblog_cnr()` (#8).


# dblog 0.0.0.9007

- Add `display` argument to collecting logger to combine printing and collecting (#7).
- Override `dbQuoteString()` for `"SQL"` class.
- Override `dbQuoteLiteral()`.


# dblog 0.0.0.9006

- Dynamic instantiation of S4 classes.
- Failed calls are wrapped with `try()`.


# dblog 0.0.0.9005

- Fix logging output to file, add line break.
- Switch to `deparse(backtick = FALSE)` to create parseable code.
- Fix error when wrapped DBI method fails.


# dblog 0.0.0.9004

- Same as previous version.


# dblog 0.0.0.9003

- Support logging of calls to DBIResult.
- Remove dependency on evaluate package.
- New `make_text_logger()`, renamed from `make_console_logger()`.
- `make_console_logger()` gains `path` argument, is useful again.


# dblog 0.0.0.9001

Initial prototype. Exported functions:

- `dblog()` wraps an arbitrary DBI driver with a custom logger.
- `get_default_logger()` is the default console logger. 
- `make_console_logger()` creates a new console logger (for internal use only).
- `make_collect_logger()` creates a new logger that collects logging output and emits all at once.

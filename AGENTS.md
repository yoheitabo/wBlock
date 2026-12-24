# Agent maintenance entry

This checkout is the source and maintenance workspace for wBlock. Users continue
to use the native Safari extension and application; do not replace either
with a separate agent-facing application. The upstream [README](README.md),
[license](LICENSE) and [privacy policy](PRIVACY_POLICY.md) retain their own roles.

## Route by symptom or requested change

| Task | Source owner | Verification |
| --- | --- | --- |
| Filter compilation, exceptions, quota or privacy | `wBlockCoreService/` | Matching `scripts/test_*.swift`; native gate |
| Browser script behavior or message boundary | `extension-src/` | `scripts/run-ci-tests.sh --javascript`; inspect generated diff |
| Native app setup, settings and presentation | `wBlock/`, `wBlock.xcodeproj/` | Mapped native tests and relevant simulator UI gate |
| Background updates and login behavior | `FilterUpdateAgent/`, `FilterUpdateLoginItem/`, `FilterUpdateService/`, core | Targeted native tests; validate the proposed state without changing live login items |
| Web artifact generation | [minify script](scripts/minify-extension-js.sh), `scripts/codemirror-build/` | Locked build and diff with generated files |
| CI selection and test inventory | [CI workflow](.github/workflows/ci.yml), `scripts/ci_plan.py`, `scripts/run-ci-tests.sh` | `python3 -m unittest discover -s scripts -p test_ci_plan.py` |

Start at the relevant source owner and its regression test. For an existing
known issue, the [reliability audit record](docs/audit-reliability-2026-09.md)
can identify the original evidence, but it does not prove current runtime
behavior. Do not scan large generated resources or screenshots for routine
routing. Edit the unminified extension source, not generated shipped copies;
regenerate and check the diff when the source actually changes.

## Boundaries

- Preserve deployment targets, runtime permissions, privacy, site-scoped
  behavior, explicit opt-in state, protected-site exceptions and native
  Safari validation. Do not discard a compatibility or safety path just
  because it is conditionally executed.
- No expansion of host access, credential access, collection or transmission
  of browsing data, bypass of access checks, or new external endpoint solely
  to make agent work easier.
- Use fixtures and isolated builds for diagnosis. Do not change installed
  extensions, Safari profile settings, saved filters or scripts, or login
  agents to test a repository change. Live reproduction requires its own
  permission and is a separate verified result.
- Keep signing, App Store upload, releases, tags, Homebrew publication and
  upstream contact separate from ordinary source maintenance. Do not infer
  authority to deploy from a branch/commit request.
- Use the existing CI route. For native local verification select the exact
  known `WBLOCK_DERIVED_DATA` rather than an arbitrary installed app; native
  and simulator claims require the intended macOS/Xcode environment. On other
  hosts use available isolated tests and record unverified runtime limits.
- Documentation-only changes use the cheap CI planning check; never mark a
  native or live behavior verified based on doc checks, a passing planner, or
  the absence of errors in a static inspection.

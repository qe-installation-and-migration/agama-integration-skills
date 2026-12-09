---
name: verify-playwright-change
description: "Verify a change to the agama-playwright tests (Playwright UI tests for the Agama installer): static check, run on a real Agama instance, fix failing tests, decide whether the TEST or the PRODUCT is wrong. Use after editing or adding any agama-playwright test, page object or fixture, or when such a test fails."
---

# Verify an agama-playwright change

Repo facts (locator rules, page objects, timeouts, scenarios, version pins) are in the repo's own `AGENTS.md` and `docs/technical.md`. This skill is only the loop. Read those first.

## Inputs

- **ISO / Agama instance under test.** Ask the user for the source (`agama-devel`, or `sles`), and for `sles` the version (16.0, 16.1, 16.2) and then the flavor (Online, Full). One question at a time, only what is missing, only valid values. Never guess or pick a default. If you cannot ask, stop and report what is missing. To get a SLES ISO, use the `prepare-test-iso` skill.
- The change to verify (a diff on a branch).

## The loop

```
edit -> static check -> run on real Agama -> pass? -> done (push)
                              |
                              fail
                              v
                  look at the real page -> classify
                     |                        |
                 TEST wrong               PRODUCT broke
                     |                        |
                 fix, rerun             STOP: report it, do not adapt the test
```

1. **Static check.** `npm run lint` and `npx playwright test --list`: every test must be listed, with no errors.
2. **Run on a real Agama instance** (a VM booted from the ISO, with `AGAMA_HOST=<ip>`). Run only the tests you changed first (`--grep`), then the whole suite once.
3. **On failure, look at the real page** with a browser (`playwright-cli`: snapshot, then use the printed locator). Do not guess a selector.
4. **Classify before you change anything:**
   - **TEST wrong**: your selector or flow is wrong. Fix it, go to 2.
   - **PRODUCT changed or broke**: Agama behaves differently than the test expects. Never change the test to hide it. Stop, and report it (what you did, what you saw, what you expected).
5. **Stop conditions:**
   - All tests pass: done.
   - Same test fails 3 times with a different fix each time: stop and report, do not keep trying.
   - The VM does not boot: this is infrastructure, not your change. Do not retry (each try costs minutes). Report "not verified locally: the VM did not boot" with the error.
6. Tear the VM down when you are done.

Registration codes (`SCC_REGCODE`, `SCC_REGCODE_HA`, `SCC_REGCODE_SLES4SAP`) come only from the environment. Never print, log, assert on or write one to a file.

## In primer (sandbox)

You cannot run `npm test` or a browser in the sandbox. Use the host tools instead:

- Step 1: `ln -sfn /usr/local/lib/node_modules node_modules`, then `npx --no-install playwright test --list`. Never run `npm install`.
- Step 2: `agama_local_test` (`grep` for some tests, `scenarios: true` for the planning scenarios only). Without `grep` it runs the suite over several VMs.
- Step 3: `agama_page` (open, login, snapshot, find, click, fill, select, check, type, press, reload, close). It is the host form of `playwright-cli`.
- Ask with `ask_user_question` if you have it.
- Stop the VM with `agama_vm_down`. On `VM BOOT FAILED` call it once and do not call `agama_local_test` again.
- Put the PRODUCT findings and "not verified" items in `SUMMARY.md`.
- `openqa_verify` comes after all of this passes (`dry_run` first, 5 runs per ticket). It is the final gate, not a debug loop.

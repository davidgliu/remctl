# Brief: tests pass on a Mac with no remctl helpers installed

## Goal

remctl's gate passes on the Mac Studio, which has never run `install.sh`, so the Studio can land
remctl. Two tests passed only where `remctl-private` and `remctl-bridge` sit in `~/.local/bin`:

- `test_add_grocery_treats_helper_error_as_success_when_section_verified` exits at
  `require_private_metadata` ("remctl-private is unavailable").
- `test_gather_doctor_checks_includes_eventkit_write_access` gets the "EventKit write access was
  not checked" warning instead of reaching the patched EventKit check.

## Constraints

- Change tests only. The helper lookup in `remctl_runtime.resolve_binary_path` stays as it is.
- Stub the helper check the way the sibling tests already do (`private_available`), so each test
  still asserts what its name says.
- Never skip or weaken a gate step.

## Done when

- Both tests pass with no helpers installed and with `REMCTL_PRIVATE_PATH` and
  `REMCTL_BRIDGE_PATH` set to an executable.
- `gate-queue --kind pr` passes on the Mac Studio.

## Not doing

- Installing the helpers on the Studio.
- The 3 full-history gitleaks findings in README.md, which are placeholder tokens.

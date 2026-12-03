# Verification

How the engineering skills verify changes in this repo across static gates, seam suites, and local simulation.

## Static gates

Commands that check source without running it (typecheck, lint, SAST, format):

- **Fast check** (run during the red-green loop): `<command, or None>`
- **Full static gate** (run before committing): `<command, or None>`

Fix findings at the source rather than adding inline suppressions or exclusion rules. Any unavoidable suppression requires explicit user approval and an inline rationale.

## Seam and acceptance suites

Commands that verify invariants at pre-agreed seams:

- **Targeted seam test** (single file or package): `<command>`
- **Full acceptance / invariant suite** (integration, property-based, fuzz): `<command>`

## Local simulation

A locally controlled reproduction of the deployed topology with external dependencies faked or emulated, controllable inputs, and observable outputs and probes. Set to `None` when the repo has no simulation (for instance, a pure library).

- **Boot / teardown**: `<command, or None>`
- **Controlled external boundaries**: `<fakes, emulators, synthetic fixtures>`
- **Inputs and fault injection**: `<how to seed state, trigger events, or inject faults>`
- **Outputs and probes**: `<logs, endpoints, database state, UI, or test probes to inspect>`

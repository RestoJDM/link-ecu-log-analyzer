<div align="center">

# Link ECU Log Analyzer

**Evidence-first analysis for Link ECU and PCLink `.llgx` logs.**

[![Latest release](https://img.shields.io/github/v/release/RestoJDM/link-ecu-log-analyzer?label=release)](https://github.com/RestoJDM/link-ecu-log-analyzer/releases/latest)
![Python standard library](https://img.shields.io/badge/Python-standard%20library-3776ab?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

</div>

> [!IMPORTANT]
> This skill is an analysis aid, not a substitute for a qualified tuner, engine builder, verified sensor calibration, mechanical pressure gauge, or controlled dyno process. Stop testing when a log or physical symptom indicates a credible fuel-pressure, oil-pressure, temperature, detonation, electrical, or control hazard.

Link ECU Log Analyzer is a reusable Codex/Agent Skill that turns PCLink logs into quantified, evidence-limited findings. It uses vehicle-specific references when available and says when the logged channels or configuration details are not enough to support a conclusion.

## What it analyzes

| Area | What it looks for |
|---|---|
| Starting and idle | Cranking, post-start, cold start, warm-up, settled idle, and throttle-return recovery |
| Fueling | Lambda/AFR behavior, target tracking, injector usage, and rail or differential fuel pressure |
| Loaded operation | MAP/boost behavior, boost control, ignition, and knock-channel validity |
| Engine protection | Oil pressure relative to RPM and oil temperature, temperatures, and ECU voltage |
| Comparisons | Repeatable changes against a known-good log from the same build |

Analysis depends on the channels actually logged. Missing or unvalidated signals are reported as limitations, never replaced with assumed values.

## Quick start

### 1. Install the skill

Download the latest release ZIP and import it through your host's skill interface, or extract its top-level `link-ecu-log-analyzer` folder into a recognized skills directory. Keep `SKILL.md`, `scripts/`, `references/`, and `assets/` together.

For OpenAI-hosted skill upload and API integration, see the [official Agent Skills documentation](https://developers.openai.com/api/docs/guides/tools-skills).

### 2. Set up the vehicle

Ask the skill to guide you through the profile instead of editing a template by hand:

> Use the `link-ecu-log-analyzer` skill to guide me through first-time vehicle setup and create my profile.

Choose **Quick setup**, **Full setup**, or **Analyze first**. `Unknown` and `Skip` are valid answers. The result is a reusable `link-ecu-vehicle-profile.md` file that can be attached with future logs.

### 3. Analyze a log

Attach the vehicle profile and `.llgx` log, explain what was happening, and say what you want checked. For example:

> Use the `link-ecu-log-analyzer` skill to inspect this `.llgx` file. Check the third-gear pull for lambda target error, differential fuel-pressure loss, injector margin, boost control, temperatures, oil pressure, and ECU voltage. My vehicle profile and log context are attached.

Without a profile, the skill still reports channel coverage, trends, event timing, correlations, target tracking, and relative changes. It will not invent engine-specific limits or tuning values.

## Vehicle and log context

| File | Use it for |
|---|---|
| [`assets/link-ecu-vehicle-profile-template.md`](assets/link-ecu-vehicle-profile-template.md) | Stable build details: engine, ECU, fuel, sensors, scaling, injectors, pumps, control strategies, confirmed limits, and known-good baselines |
| [`assets/link-ecu-log-context-template.md`](assets/link-ecu-log-context-template.md) | Session details: fuel blend, ambient conditions, start temperature, test type, gear, recent setting changes, and driver observations |

The analyzer asks only for missing information that could materially change the requested conclusion. Profiles can be updated conversationally—for example, “Update my profile with this new fuel-pressure sensor calibration.”

The skill does not request or read `.pclx`, `.pcl5`, `.pcl`, or other Link tune files. Identify the Link ECU model and describe relevant setting changes when known.

## How evidence is handled

Findings distinguish between **confirmed**, **observed**, **inferred**, and **unknown** information. When configuration is incomplete, the analysis favors relative evidence such as target error, pressure drop, RPM variability, voltage sag, and repeatable event timing.

The analyzer will not:

- reuse fuel, boost, oil-pressure, temperature, idle, or ignition values from another vehicle;
- convert AFR to lambda without a known fuel/display convention;
- confuse rail pressure with differential fuel pressure or coolant temperature with oil temperature;
- treat an absent or static knock channel as evidence of no knock;
- recommend tuning around a likely mechanical, electrical, sensor, or fuel-supply fault;
- declare an engine completely safe from one log.

A typical report includes a short verdict, profile coverage, quantified findings, concerns ranked by consequence and confidence, missing channels, and actions grouped as **CHANGE**, **VERIFY FIRST**, **KEEP / LOCK IN**, and **WATCH**.

## Isolated local parser

The parser uses only the Python standard library. For a stricter host-filesystem boundary, [`scripts/run-parser-sandboxed.ps1`](scripts/run-parser-sandboxed.ps1) runs it in Docker with only the selected `.llgx` file mounted read-only, networking disabled, a read-only container filesystem, Linux capabilities removed, and privilege escalation disabled.

Place the log inside the project folder, install and start Docker Desktop, then run:

```powershell
.\scripts\run-parser-sandboxed.ps1 .\logs\example.llgx -List
```

The launcher rejects paths outside the project and symbolic links or junctions. The container receives only the selected log; it does not receive the rest of the project or other host files. This harness does not alter or control ChatGPT's hosted skill environment; a skill instruction alone is not a filesystem security boundary.

## Example requests

- “Check this cold start and tell me whether the RPM sag is airflow, ignition, or fueling related.”
- “Compare this warm-up log with my last known-good log by coolant-temperature region.”
- “Analyze these loaded pulls for lambda error, fuel-pressure loss, injector margin, boost, and voltage.”
- “Check oil pressure versus RPM and oil temperature. Use the builder limits in my profile.”
- “My setup details are incomplete. Analyze what the log proves and list what must be verified before changing the tune.”

## Repository layout

| Path | What's there |
|---|---|
| [`SKILL.md`](SKILL.md) | Skill entry point and analysis workflow |
| [`assets/`](assets/) | Vehicle profile and per-log context templates |
| [`references/`](references/) | Analysis playbook, safety gates, and onboarding guidance |
| [`scripts/`](scripts/) | `.llgx` parser and PowerShell Docker launcher |
| [`sandbox/`](sandbox/) | Minimal parser container |
| [`agents/openai.yaml`](agents/openai.yaml) | OpenAI agent metadata |

## Troubleshooting

| Symptom | What to check |
|---|---|
| `No ds3 channels found` | The file may be incomplete, not an `.llgx` log, or from an unsupported format revision |
| Expected channels are missing | Enable the relevant parameters in PCLink logging and capture the event again |
| Values or units look implausible | Verify sensor calibration, units, pressure reference, duplicated channel occurrences, and format compatibility |
| The report cannot judge a limit | Add the builder/OEM limit, target-table value, sensor reference, or a comparable same-build baseline to the profile |

The parser reflects an observed PCLink `ds3` layout and may need updates for future format revisions.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 RestoJDM.

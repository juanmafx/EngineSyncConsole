# EngineSyncConsole

A browser-based systems console that simulates a TF33-class eight-engine aircraft: spool dynamics, fuel routing, autoflight, alerts, and cockpit audio, driven by a deterministic, seedable simulation core.

Built with React 19 and Vite. The simulation core in `src/domain` is plain JavaScript with no React dependency, and the project is tested with Vitest.

> **Project history:** originally created in 2026, modernized in 2026.

> **Not for operational use.** This is an educational model for visualization and systems logic. It is not certified, not validated against flight data, and must not be used for training credit, flight planning, or engineering decisions.

![Main Overview](docs/screenshots/main-overview.png)

## Why This Project Exists

Multi-engine systems are hard to reason about from static tables because the interesting behavior is coupled: a throttle change moves the spools, which moves thrust, fuel flow and temperature, which moves weight, speed and alert state. This project makes those couplings visible and interactive, and keeps the physics in a pure module so that the behavior can be tested, replayed, and studied without a browser.

## What It Does

| Area | Behavior |
| --- | --- |
| Engines | Eight independent throttles, N1/N2 first-order spool lag, EPR, RPM, EGT, oil pressure and temperature, EGT trend, single-engine fault injection |
| Fuel | Four tanks, two burn schedules, crossfeed equalization, boost and transfer controls, payload selection, endurance and range estimates |
| Autoflight | AFCS master, altitude hold, heading hold and nav coupled modes (both steer to the target heading), speed hold, autothrottle with a 5 second manual override |
| Alerts | Master warning and caution, per-engine annunciators, prioritized and acknowledgeable audio |
| Telemetry | Live trend charts over a rolling 360-sample window |
| Headless | A command-line scenario runner that emits reproducible JSON statistics |

## Architecture

The dependency rule points inward: the UI depends on the domain, and the domain depends on nothing.

```text
src/
  app/             Composition root, tab registry
  domain/          Pure, framework-free simulation core
    aircraft/      Airframe constants
    alerts/        Thresholds and alert rules
    atmosphere/    International Standard Atmosphere
    engine/        Spool dynamics and engine outputs
    flight/        Kinematics, heading control, autothrottle
    fuel/          Mass-conserving tank model
    math/          Seeded PRNG, numerics, statistics
    simulation/    State, step function, metrics, scenarios
    telemetry/     Performance estimates
  features/        One folder per console tab, plus simulation hooks
  infrastructure/  Audio engine and seed resolution
  ui/              Shared cockpit and layout components
  styles/          Global stylesheet
db/                Optional SQLite schema
scripts/           Headless simulator and test report writer
tests/             Unit, property-based, statistical, schema and UI tests
```

This is a client-only application with no server, so there is no frontend/backend split. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the model equations, complexity notes, and known limitations.

## Quick Start

Requires Node.js 24 (see `.nvmrc`).

```bash
npm ci --ignore-scripts
npm run dev
```

Open the URL Vite prints. Browsers block audio until the first interaction, so click any control to start the cockpit sound.

## Usage Guide

1. **Engines:** move the throttles and watch N1, N2, EGT and fuel flow lag behind the command. Enable a fault on one engine to see degraded output.
2. **Fuel Emulation:** set payload, toggle transfer and crossfeed, and watch tank levels, endurance and range respond.
3. **Autopilot:** engage AFCS, set targets, and enable Speed Hold. Moving a throttle by hand suspends the autothrottle for 5 seconds.
4. **Gear:** cycle the lever and observe transit and lock indications.
5. **Telemetry:** inspect speed, thrust margin, altitude, vertical speed and per-engine trends.
6. **Alerts:** use the header to acknowledge alerts and set the master and alert volumes.

### Reproducible Runs

Append a seed to fix the engine noise sequence in the browser:

```text
http://localhost:5173/?seed=42
```

Browser runs depend on timers and on when controls are moved, so exact replay is only guaranteed by the headless runner:

```bash
npm run simulate -- --seed 42 --duration 600
npm run simulate -- --seed 42 --duration 900 --autopilot --target-speed 420
```

The output is JSON containing the final state and summary statistics. The same seed and arguments produce the same output.

## Configuration

| Setting | Where | Values |
| --- | --- | --- |
| `seed` | URL query string | Integer from 0 to 4294967295. Invalid or missing values use a random seed |
| `--seed` | `npm run simulate` | Integer from 0 to 4294967295, default 42 |
| `--duration` | `npm run simulate` | 0.5 to 86400 seconds, rounded to the 0.5 second tick, default 600 |
| `--autopilot` | `npm run simulate` | Enables AFCS and speed hold |
| `--target-speed` | `npm run simulate` | 180 to 565 knots, default 442 |
| Aircraft model | `src/domain/aircraft/constants.js` | Engine count, tank capacity, limits, masses |
| Alert limits | `src/domain/alerts/thresholds.js` | Warning and caution thresholds |

The application uses no environment variables or secrets.

## Alert Logic

| Alert | Level | Condition |
| --- | --- | --- |
| EGT Critical | Warning | Any engine above 760 C |
| EGT High | Caution | Any engine above 700 C |
| Low Oil Pressure | Caution | Any engine below 35 psi |
| Oil Temp High | Caution | Any engine above 123 C |
| EGT Trend Abnormal | Caution | Absolute EGT rate above 7 C/s |
| Fuel Imbalance | Caution | Wing tank difference above 2.2% of total capacity |
| Throttle Asymmetry | Caution | Left and right bank average difference above 2.2% |
| Electrical Bus Low | Caution | Bus A or B below 25 V |
| Airframe Ice | Caution | Anti-ice is off |
| Engine Degraded | Caution | Fault injection is enabled |
| Gear Unsafe | Caution | Lever down, not locked, not in transit |
| Boost Pump Off, Fuel Transfer Off | Caution | The respective system is off |

Oil Temp High, EGT Trend Abnormal, Boost Pump Off and Fuel Transfer Off are visual only and play no audio. Electrical Bus Low cannot currently fire, because the modeled bus voltages never drop below 25.2 V. Gear Unsafe has no failure model. See the known limitations in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Database

The console does **not** use a database, and the schema is **optional**. [`db/schema.sql`](db/schema.sql) is a small SQLite schema for anyone who wants to store headless run results for analysis:

```bash
sqlite3 runs.db < db/schema.sql
```

## Testing

```bash
npm test             # Run the full suite
npm run test:report  # Run the suite and regenerate reports/tests/
npm run lint
npm run build
```

The suite covers property-based invariants (fuel mass conservation, envelope bounds, heading convergence), statistical checks of the PRNG (chi-square uniformity, moments, serial correlation), International Standard Atmosphere reference values, seeded reproducibility, schema constraints, command-line validation, test report integrity, and UI behavior.

The latest committed run is in [reports/tests/SUMMARY.md](reports/tests/SUMMARY.md).

## Security Notes

The application has no accounts, forms, network API, persistence, or secrets. Production builds ship a restrictive Content Security Policy, the only external input (`seed`) is strictly validated, and CI uses read-only permissions with actions pinned to commit hashes. See [SECURITY.md](SECURITY.md) and [docs/SECURITY_AUDIT.md](docs/SECURITY_AUDIT.md).

## Screenshots

These screenshots were captured before the 2026 modernization and have not been recaptured.

| Engines | Fuel Emulation |
| --- | --- |
| ![Engines Tab](docs/screenshots/engines-tab.png) | ![Fuel Emulation Tab](docs/screenshots/fuel-emulation-tab.png) |

| Autopilot | Telemetry |
| --- | --- |
| ![Autopilot Tab](docs/screenshots/autopilot-tab.png) | ![Telemetry Tab](docs/screenshots/telemetry-tab.png) |

| Gear | Flight Commands |
| --- | --- |
| ![Gear Tab](docs/screenshots/gear-tab.png) | ![Flight Commands Tab](docs/screenshots/flight-commands-tab.png) |

| Fuel Session | Low-Burn Session |
| --- | --- |
| ![Telemetry Fuel Session](docs/screenshots/telemetry-fuel-session.png) | ![Telemetry Fuel Session, Low Burn](docs/screenshots/telemetry-fuel-session-lowburn.png) |

| Alert Panel | High-Power Alert |
| --- | --- |
| ![Alert Panel](docs/screenshots/alarm-panel-pinned.png) | ![High-Power Alert](docs/screenshots/alarm-high-power-engines.png) |

## Roadmap

The expansions below are **pending**: none has been started. Each is written as a self-contained brief that an autonomous coding agent can execute end to end, with explicit constraints, deliverables and acceptance criteria. A human reader can treat it as a design document.

| Status | Expansion | One-line goal |
| --- | --- | --- |
| Pending | [1. Real physics provider (JSBSim)](#expansion-1-wire-the-console-to-a-real-physics-provider-jsbsim) | Drive the console from an open-source flight dynamics model instead of only the in-house approximation |
| Pending | [2. Full alert logic test coverage](#expansion-2-full-alert-logic-test-coverage) | Pin every threshold in the [Alert Logic](#alert-logic) table with boundary tests |
| Pending | [3. Possibilities unlocked](#expansion-3-possibilities-unlocked-by-the-provider-layer) | Features that become possible once the provider layer exists |

---

### Expansion 1: Wire the console to a real physics provider (JSBSim)

![Physics provider architecture](docs/images/physics-provider-architecture.svg)

> **Agent brief.** You are extending EngineSyncConsole so that its engine and flight values can come from [JSBSim](https://github.com/JSBSim-Team/jsbsim), an open-source flight dynamics model, through a pluggable **PhysicsProvider** layer. Work in the phases below, in order. Do not start a phase until the previous phase's acceptance criteria pass. Never remove or weaken the in-house model: it stays the default.

#### 1.1 Objective

- **Primary:** introduce a `PhysicsProvider` contract with three implementations: `InHouseProvider` (default, wraps today's `src/domain`), `JsbsimReplayProvider` (plays recorded JSBSim runs) and `JsbsimLiveProvider` (development only, streams a running JSBSim).
- **Secondary:** use JSBSim reference runs to measure and document how far the in-house model is from a physics-based one, and calibrate it where that is justified.
- **Non-goal:** certified or training-grade fidelity. The [operational use disclaimer](#enginesyncconsole) still applies.

#### 1.2 Verified facts (checked 10 Dec 2026)

These were verified by running JSBSim, not taken from memory. Re-verify them in Phase 0 because versions change.

- **Package:** `pip install jsbsim` installs JSBSim **1.3.3** with Python bindings ([PyPI](https://pypi.org/project/jsbsim/), [Python API](https://jsbsim-team.github.io/jsbsim/python/FGFDMExec.html)).
- **Bundled aircraft:** includes `B747` (4 turbofans, the closest match to this project), `XB-70` (6 engines), `737`, `787-8`, `A320`, `MD11` and others. **There is no bundled eight-engine model.**
- **Default time step:** 1/120 s (0.00833 s). The console ticks at 0.5 s, so the provider must run 60 JSBSim frames per console tick.
- **Trim works:** after `fdm['simulation/do_simple_trim'] = 1` at 34,000 ft and 280 KCAS, the B747 held 34,012 ft and 279.8 KCAS after 30 s. **Without trim the aircraft dived roughly 7,700 ft in 30 s**, so always trim before recording.
- **Engine properties that exist** (per engine `i`): `propulsion/engine[i]/n1`, `/n2`, `/thrust-lbs`, `/fuel-flow-rate-pps`, `/seized`, `/stalled`, `/bleed-factor`, `/set-running`, plus `fcs/throttle-cmd-norm[i]`, `propulsion/tank[k]/contents-lbs`, `propulsion/cutoff_cmd`, `propulsion/starter_cmd`.
- **Engine properties that do not exist:** the turbine model has internal EGT, EPR and oil accessors in C++ ([FGTurbine](https://jsbsim-team.github.io/jsbsim/classJSBSim_1_1FGTurbine.html)), but **they are not published as properties** for the B747. EGT, EPR, oil pressure and oil temperature must therefore keep coming from `deriveEngineOutputs()` in `src/domain/engine/engineModel.js`, fed with the provider's N1 and N2.
- **Spool response differs by about 3x:** in a trimmed B747, a throttle step from 0.76 to 1.0 took N1 from 83.1% to 100% with a 63% rise time of **1.6 s**. The in-house model uses a 5.4 s N1 time constant on the way up. Neither value is validated against TF33 data, so **do not simply copy JSBSim's value**; record the gap and decide with published engine data.

Probe used for the facts above:

```python
import jsbsim

fdm = jsbsim.FGFDMExec(None)
fdm.set_debug_level(0)
fdm.load_model('B747')
fdm['ic/h-sl-ft'] = 34000
fdm['ic/vc-kts'] = 280
fdm['ic/gamma-deg'] = 0
fdm['ic/psi-true-deg'] = 90
fdm.run_ic()
fdm['propulsion/set-running'] = -1      # start all engines
fdm['simulation/do_simple_trim'] = 1    # trim for level flight
for _ in range(int(30 / fdm.get_delta_t())):
    fdm.run()
print(fdm['propulsion/engine[0]/n1'], fdm['velocities/vc-kts'], fdm['position/h-sl-ft'])
print(fdm.query_property_catalog('engine'))  # list available engine properties
```

#### 1.3 Hard constraints

1. **The in-house model remains the default** and keeps every existing test green. A provider is opt-in only.
2. **Determinism is preserved.** `npm run simulate` with the same seed and arguments must produce byte-identical output with the default provider.
3. **`src/domain` stays framework-free.** The provider contract may live in `src/domain/simulation/provider/`; anything that touches a network, a WebSocket or Python lives in `src/infrastructure/` or `scripts/`.
4. **No runtime network in production builds.** The live provider is behind a development-only flag, and the production Content Security Policy is not relaxed. See [SECURITY.md](SECURITY.md).
5. **JSBSim is never bundled into the browser build.** It runs as a separate Python process. JSBSim is LGPL-licensed; keep it as a separately installed dependency and record the licensing reasoning in `docs/ARCHITECTURE.md` before distributing anything that includes it.
6. **The UI must always tell the truth about its source.** Show the active provider in the header, and raise a caution if a live provider disconnects.
7. **Conventional commits, one logical change per commit,** with tests in the same commit as the code they cover.

#### 1.4 Data contract and field mapping

The provider returns exactly the state shape that `stepSimulation()` returns today (see `src/domain/simulation/simulationState.js`), so the UI does not change.

| Console field | JSBSim source | Conversion and notes |
| --- | --- | --- |
| `throttles[i]` (0 to 100) | `fcs/throttle-cmd-norm[i]` | Divide by 100 |
| `n1Pct[i]` | `propulsion/engine[i]/n1` | Percent, direct |
| `n2Pct[i]` | `propulsion/engine[i]/n2` | Percent, direct |
| `thrustLbf[i]` | `propulsion/engine[i]/thrust-lbs` | Direct |
| `fuelFlow[i]` (lb/h) | `propulsion/engine[i]/fuel-flow-rate-pps` | Multiply by 3600 |
| `airspeedKt` | `velocities/vc-kts` | Calibrated airspeed; the in-house model does not distinguish, so document the choice |
| `altitudeFt` | `position/h-sl-ft` | Direct |
| `headingDeg` | `attitude/psi-deg` | Normalize to 0 to 360 |
| `verticalSpeedFpm` | `velocities/h-dot-fps` | Multiply by 60 |
| `tankQty` | `propulsion/tank[k]/contents-lbs` | Model-specific tank layout; map onto `fwd`, `aft`, `leftWing`, `rightWing` and document the mapping |
| `egt`, `epr`, `oilPressure`, `oilTemp` | **Not available** | Derive in-house with `deriveEngineOutputs()` from the provider's N1 and N2 |
| Fault injection | `propulsion/engine[i]/bleed-factor`, `/seized`, `propulsion/cutoff_cmd` | Choose one, explain the choice, and test it |
| Engine count | B747 has 4, console has 8 | Phase 1 to 3: drive console engines `2k` and `2k+1` from JSBSim engine `k`, average their throttles, and label this as paired mode in the UI. Phase 4 removes pairing |

#### 1.5 Phased plan

##### Phase 0: Discovery (no product code)

- Pin the JSBSim version in `scripts/jsbsim/requirements.txt`.
- Dump the B747 property catalog to `docs/jsbsim/property-catalog-b747.txt`.
- Re-verify every fact in section 1.2 and update it if anything changed.
- **Accept when:** the catalog file is committed and section 1.2 matches it.

##### Phase 1: Offline reference harness

- Write `scripts/jsbsim/record_reference.py`: trim, apply a scripted throttle profile, sample every 0.5 s, and write `reports/jsbsim/<scenario>.json` in the console's state shape.
- Scenarios: steady cruise, throttle step up, throttle step down, single-engine cutoff, and long cruise fuel burn. Mirror the arguments of `npm run simulate`.
- **Accept when:** running the script twice produces identical JSON, and each file passes a JSON schema check in Vitest.

##### Phase 2: Comparison and calibration

- Write `scripts/jsbsim/compare.js`: for each scenario, report RMSE per field, steady-state error and 63% rise time, and write `reports/jsbsim/COMPARISON.md`.
- Add Vitest tests that read the committed fixtures, so a regression in either model is caught in CI without needing Python.
- Calibrate in-house constants only where published data supports the change, and record every change with its source in `docs/ARCHITECTURE.md`.
- **Accept when:** the report exists, CI stays green without Python installed, and every constant change has a cited source.

##### Phase 3: Provider layer and replay

- Add the `PhysicsProvider` contract and `InHouseProvider`, and route `stepSimulation` callers through it with no change in behavior.
- Add `JsbsimReplayProvider`, selected with `?provider=replay&scenario=<name>`, validated as strictly as `seed` is today.
- Show the active provider in the header.
- **Accept when:** all existing tests pass unchanged, the default output is byte-identical, and replay renders each scenario in the browser.

##### Phase 4: Live bridge (development only)

- Write `scripts/jsbsim/bridge.py`: a WebSocket server bound to `127.0.0.1` that receives throttle and control messages, advances JSBSim 60 frames per 0.5 s tick, and streams state at 10 to 20 Hz.
- Add `JsbsimLiveProvider` in `src/infrastructure/`, enabled only in `npm run dev` with `?provider=jsbsim`.
- On disconnect, fall back to `InHouseProvider` from the last good state and raise a **PHYSICS SOURCE LOST** caution.
- **Accept when:** the console flies from live JSBSim data, survives a killed bridge with a visible caution, and the production build contains no WebSocket code path.

##### Phase 5: Eight-engine TF33-class aircraft model

- Author a JSBSim aircraft and engine XML with eight turbofans, based on publicly documented TF33 and B-52-class figures, with a source for every number.
- Remove paired mode when this model is active.
- **Accept when:** the model trims at cruise, each engine responds independently, and the sources are listed in `docs/jsbsim/MODEL_SOURCES.md`.

#### 1.6 Definition of done

- [ ] The default provider is unchanged, and all existing tests and the headless runner are byte-identical
- [ ] Replay and live providers are selectable, validated and labeled in the UI
- [ ] Comparison report committed, and fixture tests run in CI without Python
- [ ] Disconnect fallback tested, with a visible caution
- [ ] README, `docs/ARCHITECTURE.md`, `SECURITY.md` and `CHANGELOG.md` updated
- [ ] No production CSP relaxation and no new runtime network access

#### 1.7 References

- [JSBSim repository](https://github.com/JSBSim-Team/jsbsim)
- [JSBSim documentation](https://jsbsim-team.github.io/jsbsim/) and [Python `FGFDMExec` API](https://jsbsim-team.github.io/jsbsim/python/FGFDMExec.html)
- [`FGTurbine` class reference](https://jsbsim-team.github.io/jsbsim/classJSBSim_1_1FGTurbine.html), which explains which engine values exist internally
- [JSBSim on PyPI](https://pypi.org/project/jsbsim/)
- [JSBSim Python examples (hello world)](https://agodemar.github.io/jsbsim-python-examples/notebooks/01_jsbsim_hello_world.html)
- [JSBSim engine configuration (FlightGear wiki)](https://wiki.flightgear.org/JSBSim_Engines)

---

### Expansion 2: Full alert logic test coverage

> **Agent brief.** Make every row of the [Alert Logic](#alert-logic) table provably correct at its boundary.

- **Current state:** `tests/domain/alerts.test.js` covers nominal quiet, warning priority over cautions, gear transit suppression, alert transitions and unique identifiers.
- **Task:** add one test per alert that checks both sides of its limit. Comparisons are strict, so for example `EGT Critical` must not fire at 760 C and must fire at 761 C (`src/domain/alerts/alertRules.js` uses `>`).
- **Property tests:** with [fast-check](https://fast-check.dev/), assert that any engine above 760 C always raises the master warning, and that no alert fires for states generated inside all limits.
- **Known gaps to encode as tests, not to fix silently:** `Electrical Bus Low` cannot fire today and `Gear Unsafe` has no failure model. Write tests that document the current behavior and link to the limitation in `docs/ARCHITECTURE.md`.
- **Tooling:** [Vitest](https://vitest.dev/) and fast-check are already dev dependencies, so add nothing new.
- **Accept when:** every alert in the table has a boundary test, `npm run test:report` is regenerated, and CI is green.

---

### Expansion 3: Possibilities unlocked by the provider layer

Once the console has a provider contract and a physics-based source, these become possible:

- **Validated envelopes:** compare climb, cruise and fuel burn against a physics model instead of hand-tuned curves, and show the deviation live.
- **Realistic failures:** flameout, seized engine and fuel starvation from real tank contents, using JSBSim's `seized`, `stalled` and `cutoff_cmd`, instead of only a fixed 0.86 health factor.
- **Swappable providers:** the same contract can later wrap other simulators, for example [FlightGear](https://www.flightgear.org/), which uses JSBSim, or a commercial simulator's data output, without touching the UI.
- **Hardware in the loop:** drive the eight throttles from a physical throttle quadrant through the browser's [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API) or [WebHID](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API).
- **Record and replay for analysis:** store provider runs in the optional SQLite schema in `db/schema.sql` and compare sessions over time.
- **Scripted training scenarios:** JSBSim script files can schedule events such as an engine failure at a given time, which turns the console into a repeatable scenario trainer for learning purposes.
- **Explainable alerts:** a rule layer that records which explicit condition fired each alert and why, so every caution can be traced back to its threshold and input values.
- **Telemetry anomaly detection:** use the existing statistics module in `src/domain/math/` to learn a baseline per engine and flag drift before a hard threshold is reached.
- **Instructor station:** a second browser view that injects faults and watches the crew view, using the same provider stream.

## License and Attribution

Source code is released under the [MIT License](LICENSE). The engine model is loosely based on publicly known characteristics of the Pratt & Whitney TF33 / JT3D family and is not affiliated with or endorsed by any manufacturer.

The origin and license of the audio files in `public/sounds/` are not documented in this repository, so the MIT grant should not be assumed to cover them.

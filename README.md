# M_signals

<!-- M-PROJECT-UPDATE:BEGIN -->
<img src="apps/live_data/icon.png" alt="M_signals launcher icon" width="144" />

## Latest project update — 2026-12-18

Live Data retains the original signal display and M_signals branding. Source 1.2.23 was qualified; central 1.2.24 uses native-size artwork. New shared-runtime updates still require review; the existing catalog entry is available.

[Approved HD icon master](https://github.com/nunovelasco-creator/M_STORE/blob/main/branding/hd-352/M_signals.png) · [Source history](https://github.com/nunovelasco-creator/M_signals/commits/main) · [Releases](https://github.com/nunovelasco-creator/M_signals/releases)
<!-- M-PROJECT-UPDATE:END -->


<!-- M-DISTRIBUTION:BEGIN -->
## M_STORE distribution

**Status checked on 2026-12-18:** **M_signals 1.2.24** is present in the central catalog (installation ID `live_data`). Available — physical validation pending. The central package version may differ from the source release; catalog inclusion does not itself establish physical validation.

[Current catalog](https://github.com/nunovelasco-creator/M_STORE/blob/main/catalog.json) · [Sync status](https://github.com/nunovelasco-creator/M_STORE/blob/main/status.json) · [Integration policy](https://github.com/nunovelasco-creator/M_STORE/blob/main/UPSTREAM_POLICY.md)

The live catalog takes precedence over this dated snapshot.
<!-- M-DISTRIBUTION:END -->

<!-- M-DOCS:BEGIN -->
## Current status

> Automatically generated from source, releases and catalog. This does not imply physical MGU validation. The descriptive sections below preserve project history.

- **Latest change on main:** [2e9a1a9b](https://github.com/nunovelasco-creator/M_signals/commit/2e9a1a9b94e8583bb362f07a7aaa2a330865feb4) — 2026-12-18
- **Code and history:** [Commits](https://github.com/nunovelasco-creator/M_signals/commits/main) · [Releases](https://github.com/nunovelasco-creator/M_signals/releases) · [Tests / Actions](https://github.com/nunovelasco-creator/M_signals/actions)
- **Recorded upstream baseline:** [24afb646](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086)

### Source versions

| Component | Version | Source |
|---|---|---|
| M&#95;signals | 1.2.23 | [Manifest](https://github.com/nunovelasco-creator/M_signals/blob/main/apps/live_data/app.json) |

### Recent releases

- [v1.2.23](https://github.com/nunovelasco-creator/M_signals/releases/tag/v1.2.23) — 2026-12-17
- [v1.2.22](https://github.com/nunovelasco-creator/M_signals/releases/tag/v1.2.22) — 2026-12-17
- [v1.2.21](https://github.com/nunovelasco-creator/M_signals/releases/tag/v1.2.21) — 2026-12-17
- [Installation catalog](https://github.com/nunovelasco-creator/M_signals/releases/tag/catalog)
- [See versions actually available in M_STORE](https://github.com/nunovelasco-creator/M_STORE#current-status)

### Recent changes

- [2e9a1a9b](https://github.com/nunovelasco-creator/M_signals/commit/2e9a1a9b94e8583bb362f07a7aaa2a330865feb4) · 2026-12-18 — docs: mirror original application documentation
- [d6ce8a96](https://github.com/nunovelasco-creator/M_signals/commit/d6ce8a96b8699d5ba063227231632d8b57b96c20) · 2026-12-17 — docs: mirror original application documentation
- [b078abe6](https://github.com/nunovelasco-creator/M_signals/commit/b078abe61dff4459ccca7a72bc11a4b130954c01) · 2026-12-17 — Qualify approved HD icon as new immutable 1.2.23 package
- [6e7581e5](https://github.com/nunovelasco-creator/M_signals/commit/6e7581e53f146fcaac433f7f738ed71237c6531c) · 2026-12-17 — Integrate approved M&#95;STORE HD 352px launcher icon
- [a14360f5](https://github.com/nunovelasco-creator/M_signals/commit/a14360f5774be2fa278954fc03bfd2d8932da3a5) · 2026-12-17 — docs: mirror original application documentation
- [2e723c89](https://github.com/nunovelasco-creator/M_signals/commit/2e723c89e02d68f5b24842467846b406514af7b9) · 2026-12-17 — Apply approved premium launcher icon &#40;1.2.22&#41;
- [7eae3cc4](https://github.com/nunovelasco-creator/M_signals/commit/7eae3cc45e1395eae682ba5d1e3d8973bcc67ef6) · 2026-12-17 — docs: mirror original application documentation
- [c0b1b37f](https://github.com/nunovelasco-creator/M_signals/commit/c0b1b37fe4f185208a94ec90ecb7236e4a23b3ef) · 2026-12-17 — docs: keep generated English strings safe in Python templates

<!-- M-DOCS:END -->

<!-- M-UPSTREAM-DOCS:BEGIN -->
## M_signals — adaptation of the original project

**Upstream:** [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) · [accepted baseline 24afb6465027](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086)

**M-specific changes:** Custom name and icon. Transparent margin for native focus; original layout, logic and functions preserved.

**Installing the M edition:** [M_STORE](https://github.com/nunovelasco-creator/M_STORE#current-status). Do not install the original edition with the same ID at the same time.

### Original description and screenshots

> Original screenshots and instructions describe the upstream project; they do not establish identical M layouts or physical validation.

- **Live Data** — Live values from the car and its control units, and nothing but reading. **Gauges:** screens of your own made of dials, sport-display bars and big numbers (with the last 5 minutes as a trace); tap a gauge to choose its value from the car signals, the trip computer or the engine unit; one screen can be the home-screen widget. **Trips:** a trip computer that counts every drive in the background: distance, fuel, consumption and cost per trip, the last 5 trips, today, 7 / 30 days. **Signals:** what the car sends the head unit on its own (SOME/IP, nothing asked). **Engine:** the engine unit's values worth a look in groups (oil pressure and level, rail pressures, boost, ignition and knock per cylinder, VANOS, injector corrections, spark plug and particulate filter wear ...), decoding built in for the B58 / B48 / B38 (DME8FF_R), and every cylinder's misfires on one gauge. Units of your choice: °C / °F, bar / psi / kPa, Nm / lb-ft, kW / hp / PS, km / miles, litres / gallons (mpg), lambda or AFR. **Units:** every control unit's identification and, with a catalog made from the public SGBD reference (`kit/tools/sgbd_catalog.py`, not in git), every identifier its type lists. Its diagnostic link refuses everything but UDS `22` and OBD-II `01` / `09` before it reaches the car. Details: [apps/live_data/README.md](apps/live_data/README.md).

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_dial.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_signals.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_engine.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_trips.png)

[Full original documentation and instructions](docs/upstream/README.md) · [Original license](docs/upstream/LICENSE.original)
[Original project manual and full gallery](docs/upstream/PROJECT-README.md)
[Latest original documentation — not necessarily integrated](docs/upstream/LATEST-ORIGINAL.md)

<!-- M-UPSTREAM-DOCS:END -->

M_STORE adaptation of Live Data for BMW MGU iDrive 7. Read-only signals and diagnostics, customizable gauges, trip computer and the original widget.

**Local changes:** M_signals name, custom icon with transparent margin for native focus, widget name and version increment. Original code and data preserved. Technical ID `live_data` retained; do not install alongside the original.

**Upstream:** [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) · [commit 24afb6465027](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086) · [original documentation](https://github.com/cauliflowermossgrape/idrive7-apps/blob/24afb6465027f4b4cb342251ae7ae306c8643086/apps/live_data/README.md).

**Installation:** [M_STORE](https://github.com/nunovelasco-creator/M_STORE). Distribution depends on package testing and validation; physical MGU validation is pending.

Original MIT license retained. Credits to the upstream author and contributors.

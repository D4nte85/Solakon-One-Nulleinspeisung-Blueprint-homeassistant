# Changelog

All notable changes to the Solakon ONE Zero Export blueprint (EN).
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [V318] – 2026-12-10

### Changed
- **Write errors on the discharge current:** From device integration 2.0.0 on, a failed write command aborts the run. The four write commands for the discharge current (step 1 and idle discharge current) now carry `continue_on_error: true`; if the discharge current fails permanently, the output power is still regulated. Power, mode and timer still abort, the next run catches up (`solakon_one_zeroexport.yaml`, README).
- Inputs mode, output power, mode reset timer and countdown: note that they are disabled on new installations from device integration 2.0.0 on; the mode input also names the switch "Home Assistant control".
- README: notes on device integration 2.0.0 — remote control entities disabled on new installations, switch "Home Assistant control" must stay off.

## [V317] – 2026-11-21

### Added
- **Remote control timeout adjustable:** Previously the timer toggle wrote a fixed 3598 ↔ 3599 s. New input "Remote control timeout" (300–3599 s, default 3599). The timer toggle alternates between T and T − 1, the timeout reset (step 2) fires at countdown < 120 s and additionally when the device holds neither T nor T − 1, so a change arrives in the next run with regulation. Without a periodic trigger, a short T lets the device fall back if grid and PV stay unchanged for longer than T − 120 s (`solakon_one_zeroexport.yaml`, README section 9).

## [V316] – 2026-11-21

### Fixed
- **PV=0 entry during the Tariff Lock (integration issue #57):** The latch armed at any PV above 0, even while the instance passed the PV through while discharging itself or in mode `'0'` at a full battery. During the Tariff Lock, Zone 0 therefore oscillated via 0A → 0B → TM at a full battery and weak PV. It now arms only at PV above 0, actual power 0 and Zone 0 inactive; Case 0B additionally disarms it on every exit via consumption. Keep the export threshold below the app charge limit, otherwise the latch does not re-arm after such an exit (`solakon_one_zeroexport.yaml`, README section 12).
- **Integral at I factor 0:** With I factor 0 the PI script stored a growing integral without effect; raising the I factor later made the correction jump once by up to limit × I factor. With I factor 0 the integral now stays 0 (`PI-Controller.yaml`).
- **Zero confirmation in Cases B and C (integration issue #60):** After writing 0 W the blueprint only waited the wait time (default 3 s), then wrote again without evidence and logged "Zeroing not confirmed", even if the actual power sensor simply had not reported yet. Evidence now only counts from the reaction time (5 s) on: an output setpoint ≠ 0 or a report of the actual power sensor outside the tolerance; only then up to two rewrite attempts, without evidence the check ends after 35 s without an entry (`solakon_one_zeroexport.yaml`).

## [V315] – 2026-10-01

### Fixed
- **Case G and surplus entry after a load drop (integration issue #50):** Both combined the fresh grid value with the last polled actual power. After a load drop it still showed the value before ramping up; the apparent surplus started AC charging or Zone 0 without real surplus. The own output now counts the larger of actual power and output setpoint, the setpoint only in mode `'1'`. Surplus exit and Case H keep using the actual power.
- **Power distribution:** New optional input "Output Power Controller" per instance. If set, the instance counts in the Σ helper `total_actual_power` with the larger of actual power and output setpoint; without it, with the actual power as before.
- README: Case G entry formula `min(ac_charge_offset, 0) − hysteresis` instead of `−ac_charge_hysteresis`, Case H exit `actual_power == 0` instead of `|actual_power| ≤ tolerance`, as in the blueprint.

## [V314] – 2026-09-29

### Added
- **Discharge PI** switch (default on). Off: zones 1 and 2 are controlled by the setpoint calculation on actual basis instead of the PI — actual discharge power + `error_share` × (grid − offset), clamped to 0 … `dynamic_max`, only lowering while the ramp is running, integral held at 0. Guard, wait time and stall detection stay. Ported from integration v3.3.0

### Changed
- Removed the outdated note on separate P/I factors for AC charging from description and README; AC charging runs on the setpoint calculation.
- README: remote control note rewritten as section "Prerequisite: app settings", as in the integration. New: surplus charging, "no other schedules or energy plans" and the link to Zone 3; without these settings the device feeds in during Zone 3 or does not charge. Zone table links to it
- The price lock of Case TM is called "Tariff Lock" instead of "discharge lock" in descriptions, comments and the notification.

## [V313] – 2026-09-27

### Fixed
- Adaptive wait time during tariff and AC charging always ran until the timeout: it compared actual power with the setpoint, but actual power is negative while charging. It now compares −actual power there, as the integration does. In addition, actual power is normalized from kW to W at all four wait points; a kW sensor never reached the tolerance before
- No more zeroing of the output on a sensor dropout mid-run: the PI phase reads grid and PV a second time after the cases with `float(0)`. If one of them dropped out after the core sensor check, it computed with 0 W; in Zone 2 the limit `Max(0, PV − Reserve)` fell to 0 and the output was zeroed. The run now ends with a log entry and without a write command. Ported from integration v3.2.0-beta.1
- Case G entry symmetric to the exit around the offset: entry at `(Grid + ΣOutput) < min(Offset, 0) − Hysteresis` instead of `< −Hysteresis`. With an offset below −2 × hysteresis the exit threshold used to lie below the entry: G opened a charging session at 0 W, H closed it on the next run, mode switching 1↔3 on every run. With a positive offset the entry stays at −hysteresis. Ported from the integration
- Case H exit back to exactly 0 W: the grid branch requires `Output == 0` instead of `|Output| ≤ Tolerance`. The band was tied to the PI deadband; a larger value there ended AC charging while charge power was still flowing. `== 0` worked in the field, the problems came solely from the one-sided `≤ 0`. Ported from the integration
- A charging session survived every situation that should have ended it: switching the AC or tariff option off while the charge helper was `on` turned `ac_charge_mode_active` and `tariff_charge_mode_active` false — the running session became invisible to every condition, so neither the exit nor the safety correction could act. New variables `ac_charge_session_on` and `tariff_charge_session_on` read the helper without the option; Cases HT, H and I now check this raw session. Case I additionally catches "charging session without Mode `'3'`" and "both charge bools at once" and clears the session there without touching mode or output. Ported from integration v3.1.1 (issue #40)
- Case HT ended tariff charging only with a valid price sensor and Mode `'3'`. Both guards are gone: the session now ends as soon as no cheap-price statement is left — a disabled tariff, PV forecast suppression or an unreadable price sensor count as such. Case H ends AC charging accordingly when the option is switched off
- Case D restored a charging session even when its charging reason no longer held. Recovery now follows it only with the AC option enabled resp. a still cheap price; the discharge lock keeps checking the raw session
- Case GT started tariff charging even with an open AC charging session — the guard was missing, mirror image of Case G
- `price_discharge_locked` never took PV forecast suppression into account: the variable referred to `pv_forecast_suppressed`, which is defined later, is undefined at that point and became `false` via `bool(false)`. On days with a high forecast the discharge lock therefore kept blocking Cases A, D and E. The PV forecast suppression block now precedes `price_discharge_locked`

### Changed
- **AC charging without PI:** charge power is computed from the actual power in one step: actual charge power + error share × (Offset − Grid), clamped to 0 … max. charge power. While charge power is still ramping up, it only decreases, because the grid sensor then shows an older state. A lowered max. charge power also applies with the grid error within tolerance. The integral stays unchanged during AC charging. The inputs "P Factor AC Charging" and "I Factor AC Charging" are removed; the PI script is unchanged and does not need to be re-imported. Ported from integration v3.2.0-beta.1
- New input "Minimum Charge Power" (default 50 W, 0–300 W): setpoints below it are written as 0 W; if it is above the max. charge power, that one is the threshold. Ported from integration v3.2.0-beta.2
- **Direction lock in multi-instancing:** new optional input "Operating Mode of Sibling Instances" (`sister_mode_selects`). If one of them is in mode `'3'` (AC or tariff charging), Zone 1 uses the Zone 2 limit `Max(0, PV − Reserve)`. Previously only the Case G entry guarded against pumping; afterwards the sibling's PI covered the charge power as house load, and the charging instance read that discharge as surplus. Ported from integration v3.1.0 (#39)
- New input `tariff_soc_hysteresis` (default 3 %, 0–20 %): Case GT starts tariff charging only below SOC target − hysteresis, the end in Case HT stays at the SOC target. At the target an instance under the discharge lock otherwise oscillated between tariff charging and the lock with every SOC point. 0 restores the previous behaviour. Ported from integration v3.1.3 (issue #43)
- PV forecast suppression is now part of the cheap-price statement (new variable `tariff_cheap_effective`) and therefore also ends a tariff charge already running, not just the entry. Matches `below_cheap` of the integration

## [V312] – 2026-09-20

### Fixed
- The AC charging pool of the power distribution weighted by `(SOC − Min-SOC) × capacity` like the discharge pool, so the fuller instance received the larger charging share. The basis is now `(charge target − SOC) × capacity`. Ported from integration v3.0.0
- Case TM stopped a running discharge only in the mid-price band. After tariff charging (case HT at the charge target), Zone 1 discharged the battery that had just been charged as long as the price stayed below the cheap threshold. TM now locks the whole band below the expensive threshold, like cases A and E. Ported from the integration (issue #6)
- Case D (recovery) restored mode `'1'` without a price check; with a discharge lock in place, TM stopped it again on the next run and mode and timer flickered. D now checks the lock at the width of TM, recovery of a running charging session stays allowed. Ported from the integration (`0f59a9f`)

### Changed
- The power distribution has a new input per instance: "SOC Charge Target AC Charging (%)", default 90. **The value must match the charge target of the respective instance automation** — otherwise the AC charging pool weights against a wrong target

## [V311] – 2026-09-19

### Changed
- AC charging docs: the P small / I = 0 recommendation is now explained by the measured charge ramp (charging power rises by only about 33 W/s, lowering takes effect immediately) instead of a ~25 s hardware ramp. Defaults and logic unchanged

### Fixed
- After a PV drop, zone 2 held an output above `PV − reserve` while the grid error stayed within tolerance: `above_dynamic_max` only lifted `at_max_limit`, the tolerance guard still sent the run to the default branch. The PI now also runs when `current > dynamic_max` and lowers to the limit. Ported from integration v3.0.0
- In mode `'0'` (zone 3, night shutdown, tariff lock, end of a charging session in zone 2) the discharge current of the previous zone stayed in place, i.e. 0 A coming from zone 2. In mode `'0'` the device leaves remote control and needs its default setting. A new step before the PI gate sets the max value in mode `'0'` without active surplus. Ported from integration v3.0.0
- The abort check only covered SOC, timeout, grid and actual power and only `unknown`/`unavailable`. PV and the power setpoint were missing, and a text state silently became 0 (PV 0 W triggered night shutdown and a zone 2 limit of 0). Grid, PV, actual power, SOC and setpoint now have to return a number, otherwise the run aborts naming the entity. A PV sensor reporting `unavailable` at night therefore stops every run. Ported from integration v3.0.0

## [V310] – 2026-09-13

### Changed
- Cases B and C confirm zeroing: after the 0 W write the blueprint waits until |actual power| ≤ tolerance (timeout = wait time), otherwise writes once more and logs a still deviating value to the logbook. Ported from the integration (`_confirm_zero_output`)
- ⚠️ **Breaking:** `PI-Controller.yaml`: removed the unused `tolerance` field, the main blueprint no longer passes it. Tolerance remains a deadband in front of the script call. **Re-import the PI script together with the main blueprint** — an old script fails with the V310 blueprint with `UndefinedError: 'tolerance' is undefined` (DE-repo Issue #86). A new script with an older blueprint keeps working
- ⚠️ **Breaking:** PV Forecast Tariff Suppression now expects a **daily yield in kWh** instead of a power in W. Previously the raw sensor value was compared against a W threshold (default 5000) without any unit detection — but tariff charging runs at night, where any power forecast sits at 0, so the suppression never triggered; the description itself already named Solcast `energy_production_today`, an energy sensor. New variable `pv_forecast_energy_float` normalizes Wh ÷1000 and MWh ×1000, threshold now 0–50 kWh with a default of 15. Review sensor choice and threshold after updating. Surplus Forecast Override and the exit lock deliberately stay on power in W — what matters there is the curtailment risk right now; the input texts now separate the two explicitly
- Adaptive wait time (introduced in V304/V306) is now optional instead of hardwired — new input `adaptive_wait_time` (default: off). With Zero Export active and a high-latency external grid sensor (e.g. an IR reading head on the meter, see DE-repo Discussion #82), the adaptive exit (actual power ≈ the storage's own setpoint, independent of the grid reading) could shrink the control cycle below the meter's update rate — the configured wait time then had no effect, since it only served as a rarely-reached timeout. Default behavior is the fixed wait (`delay`) again, as before V304

### Fixed
- `solakon_power_distribution.yaml`: capacity sensors were read without a unit check, a Wh sensor weighed 1000-fold, and an unavailable instance alone got the fallback 100 next to real kWh from the others. Both skewed the weights and thus `error_share` in every instance's PI. Wh is now converted to kWh; if a value is missing for an active instance, all use 100 with a logbook warning
- Cases B and C checked `soc < soc_conservation_limit`, while Case E and the zone table assign the threshold itself to Zone 3. With SOC exactly at the threshold no case applied and discharging ran one point too far. Both now check `<=`
- Case D did not recover a dropped charging session: it required cycle = `on` and SOC > Zone 3 threshold, neither of which holds during AC or tariff charging in Zone 2. Case D now also applies while a charging session is active, dropping the SOC condition in that case
- PV forecast suppression only affected GT and TM, not `price_discharge_locked`: on sunny days TM no longer stopped discharging, but Cases A and E could not start it either. The discharge lock now lifts while suppression is active
- `inverter_entity_max` and `entity_max` in the PI controller read the power entity's `max` attribute, which the Modbus integration sets to the register limit (100000) rather than the device limit. Both are now capped at 1200 W, the `9999` fallback is gone
- Regulation could fall permanently silent in the saturated state: when the setpoint sits at the upper limit and the grid error persists in the same direction, `at_max_limit` stays satisfied and the PI is never called — the `default:` branch only decays the integral. An inverter stalled in exactly that state, without changing its mode register, never receives another command; case D does not apply either, because it requires a mode outside `'1'`/`'3'`. Since no write was attempted, nothing could fail and be reported. A new branch in the `default:` block checks actual power against the limit: more than 5 % deviation while the actual sensor's `last_updated` has been standing still for over 300 s sets integral = 0, output → 0 W, timer toggle and mode → `'0'` — on the next run case D brings the device back. Repeats at most every 300 s (mode entity's `last_changed`). Normal discharge mode only; Zone 0, tariff charging and AC charging deliberately hold the output below their limit. Ported from integration v2.3.2, field report there: 19 h of 0 W output during an active discharge cycle, recovery only after a hardware restart of the inverter (integration issue [#32](https://github.com/D4nte85/Solakon-One-Nulleinspeisung-integration/issues/32))
- Case H exit (AC Charging End): comparison `Output ≤ 0 W` (from V309) changed to `|Output| ≤ Tolerance`. Field report (2026-08-27, pure AC connection without PV) analyzed via history chart: the sensor configured as `active_power_entity` follows the same sign convention as the grid sensor (positive = import, negative = feed-in/surplus consumption) — during active AC charging it stays clearly negative throughout (down to −400 W in the field report), not just near 0. The one-sided `≤ 0` comparison was therefore satisfied for practically the entire charging session regardless of actual charge power — effectively only the grid condition remained. Since charging itself reduces the measured grid surplus, regulation regularly reaches that threshold as a direct consequence of its own work — case H then fired immediately even during substantial ongoing charging (field report: reset at ~300 W commanded power), followed by an immediate re-entry via case G since the grid deficit persists after the reset — a periodic mode switch 3↔1 every ~15–20 s with a hard output reset to 0 W (related to, but a distinct cause from, DE-repo Discussion #58). Fix: `|Output| ≤ tolerance` (the same setting used by the PI convergence check) now requires charge power to have genuinely wound down near zero before the grid branch applies — an ongoing charge session with meaningful power no longer satisfies the condition
- `TypeError: unsupported operand type(s) for -: 'str' and 'float'` on `grid_power_float`/`solar_power_float`/`actual_power_float` (DE-repo Issue #78, PR #83, credit `bitfoo1`; catch-up port from the DE blueprint): Home Assistant's template parser deliberately skips the auto-conversion to `float` when the rendered text contains `e`/`E`/`j`/`J`/`inf`/`nan` (guard against misreading scientific notation) — values below 1e-4 render in Python as `"1e-05"` instead of `0.0001`. A 3-phase summing sensor (e.g. Shelly 3EM) produces exactly such residues when the phases cancel almost exactly (`-5.68e-14`), silently turning the affected variable into a string for downstream arithmetic. Fix: `round(3)` on the three producer variables at all 5 locations (top-level `variables` + the block before the PI calculation) — removes the exponent at the source; 0.001 W resolution is irrelevant to the control loop
- The four multi-instancing fields (`max_power_entity`, `error_share_entity`, `ac_error_share_entity`, `total_actual_power_entity`) were placed in the config UI as standalone, non-collapsible top-level fields directly after the "🔒 SAFETY PARAMETERS" section instead of inside a section of their own — visually they appeared attached to the safety section instead of being what they are (optional, relevant only for multi-instance setups). New collapsible section "🔀 MULTI-INSTANCING (Optional)" groups all four fields. Pure UI/structure change, no behavior or formula difference
- Surplus Exit Lock (`surplus_lock_sensor`) compared the raw sensor value against `Factor × Hard Limit` (W) regardless of its unit — unlike Grid/Solar/Actual (already kW→W normalized), no unit detection existed here. A sensor reporting in `kW` (e.g. Solcast `power_now`) would almost never trigger the lock. New variable `surplus_lock_power_float` (kW→W normalized, analog to `grid_power_float`) replaces the raw sensor value in the comparison
- Same bug in Surplus Forecast Entry (`surplus_forecast_sensor`, section 7) — also missing kW→W normalization, even though the sensor is clearly Watt-scale per its own threshold label "(W)" and its `AND` with `Solar > Hard Limit`. New variable `surplus_forecast_power_float` replaces the raw sensor value in the comparison
- `TypeError: cannot use 'dict' as a dict key` when `surplus_forecast_sensor`/`surplus_lock_sensor` is left empty (Issue #81): both optional fields were unguarded when unconfigured — the selector then yields `{}` (a dict) instead of an empty string, and `states({})` triggers an internal dict-key lookup with a dict as the key, aborting the entire variable rendering (automation trace stayed empty, no meaningful log entry). Affected every installation without these optional Solcast forecast fields. Fix: `surplus_forecast_power_float`/`surplus_lock_power_float` are now only computed when the respective sensor entity is a non-empty string, otherwise `0`
- The critical-error check at automation start validated `unknown`/`unavailable` only for the SOC sensor and timeout countdown, not for `grid_power_sensor` and `actual_power_sensor` — the two most frequently read control values. `states(...) | float(0)` silently reads a sensor dropout as a hard zero, indistinguishable from a real reading. At default configuration (`ac_charge_offset` −50 + `ac_charge_hysteresis` 50 = 0), a single external sensor dropout (Modbus timeout/reconnect) on `grid_power_sensor` could trigger Case H (AC charging end) regardless of the true grid value — observed as a periodic mode flip during active AC charging (DE-repo Discussion #58). Fix: both sensors added to the existing critical-error check, automation now skips the cycle on dropout instead of proceeding with a false zero reading

## [V309] – 2026-08-21

### Fixed
- Case H exit (AC charging end): comparison changed from `Output = 0 W` to `Output ≤ 0 W` — more robust against isolated one-second zero readings caused by Modbus noise in power sensors, matching the comparison operator already used at other guard points in the blueprint (e.g. the Zone-0 `solar==0` branch)
- **Catch-up port from the DE blueprint (this repo's variants had drifted out of sync):**
  - Case 0A entry (Zone 0, PV=0 branch) could oscillate at night with a full battery when PV reads 0 persistently (integration Issue #17 — the DE blueprint had the identical, even less protected weakness). Fix: new optional helper `surplus_zero_entry_armed_helper` (input_boolean) as a latch — armed as soon as PV > 0 is measured, disarmed on exit (Case 0B) while PV = 0. The PV=0 entry branch (Case 0A) only fires while the latch is armed, staying locked after a nightly exit until real PV > 0 is measured again. Purely additive, falls back to previous (unprotected) behavior if the helper is not set up
  - Case G entry (AC charging start) in multi-instance operation: condition `(Grid + Output) < −Hysteresis` compared the checking instance's own output instead of the sum across all instances in discharge mode (integration Issue #16 — same pattern inherited in the DE blueprint). Could cause an instance to read a sibling instance's discharge as external grid surplus and then charge back from the grid exactly that amount — battery-to-battery pumping with double conversion losses. Fix: new optional helper `total_actual_power_entity` (populated by `solakon_power_distribution.yaml` via new per-instance actual-power sensors), Case G uses it instead of the own share; Case H (exit) stays unchanged, referencing the instance's own output. Purely additive — existing multi-instancing configs without the new inputs behave unchanged
  - `PI-Controller.yaml`: anti-windup back-calculation (`integral_new`) now rounds to 2 decimal places instead of writing the unrounded division result (surfaced in the context of integration Issue #78 — the actual crash mechanism is unconfirmed, but the rounding reliably prevents `input_number.solakon_integral` from settling in scientific notation, e.g. `5.68e-13`; 0.01 W resolution is irrelevant to the control loop)
  - Case E (Zone 2 entry) now explicitly resets `active_power_number` to 0 W, matching Cases B/C/F (integration Issue #79). Previously the output power could randomly remain within PI tolerance across a zone change — the PI controller would then never trigger again and power would freeze at the old Zone 1 level instead of ramping down to `dynamic_max_power` (Zone 2)

### Added
- Dynamic Zone 1 start threshold (optional, integration Issue #80 — catch-up port from the DE blueprint): new input `soc_fast_limit_entity` (analogous to `offset_1_entity`/`cheap_threshold_entity`). Instead of the fixed `soc_fast_limit` percentage, an `input_number` entity can override the value — e.g. lowered in the evening by a separate automation when the battery didn't reach the default threshold on a cloudy day but tomorrow's PV forecast is high. Prevents unused storage potential from being wasted overnight. Purely additive, falls back to the static value when the entity is empty/unavailable
- Logbook warning on degraded distribution (`solakon_power_distribution.yaml`): if an active instance's SOC sensor becomes unavailable in SOC-weighted mode, it previously fell to weight 0 silently — now also surfaced as a logbook entry. Message-only feature, distribution behavior itself is unchanged
- Surplus exit lock (optional, Issue #11 in the integration repo): new inputs `surplus_lock_enabled`, `surplus_lock_sensor`, `surplus_lock_factor`. While the currently forecast PV power is ≥ lock factor × Hard Limit (default 1.5) AND SOC > zone-3 limit, only the PV exit in Case 0B is blocked — short PV dips (clouds) are ridden out in Zone 0 instead of exiting. Background: exiting with a full battery enters a state where the hardware throttles PV down to consumption and the surplus becomes unmeasurable; since the battery only discharges through the 2 A stability buffer during a cloud, the SOC stays practically pinned at the maximum and re-entry is delayed by minutes. The SOC exit stays unblocked; sensor unavailable → lock inactive (parity with the integration)

### Changed
- Recommendation for the export SOC threshold clarified (README, input description, header): ~5% below the app charge limit, with rationale — entry (PV > consumption + hysteresis) is only measurable while the battery is still charging; at the full-charge point the inverter throttles PV down to consumption and the surplus becomes invisible
- README (sections 5 + 12): corrected claim that the "battery stays untouched during a cloud" — contradicted the already-documented 2 A stability buffer in Zone 0, which discharges the battery continuously at ~1.5–2 A regardless of PV (reporter measurement, integration repo Discussion #18). The argument itself (SOC barely moves during a cloud, exit lock still needed) is unchanged, only the incorrect zero-discharge claim was replaced
- README (section 3): clarified why the 2 A discharge allowance (ceiling, not a fixed setpoint) exists and can't be 0 — with a full battery no current can flow in, and the Solakon can only regulate PV while battery current flows; without this current flow the device shuts down completely, the 2 A is deliberately kept low to minimize battery load

## [V308] – 2026-07-08

### Fixed
- AC-charging error share decoupled from the Zero-Export distribution: the power distribution
  blueprint now computes two separate pools — Pool 1 (Zero-Export, only instances in mode '1',
  unchanged) and new Pool 2 (`aw1`–`aw4`, only among instances currently AC charging at the same
  time). Previously, an AC-charging instance's PI froze at 0 W because it was counted as
  "inactive" (mode ≠ '1') in the shared pool and got `error_share = 0`. New optional inputs per
  instance: AC charge state helper (`inst{N}_ac_charge_helper`) and AC charge error share helper
  (`inst{N}_ac_share_number`); new input `ac_error_share_entity` in the main blueprint, used in
  Branch B (AC-charging PI) instead of the previously shared `error_share_entity` (ported from
  integration v2.1.2)
- Case TM (discharge lock) now spares active surplus: new guard `NOT Surplus-Bool = on` — previously the mid-price zone stopped Zone 0 export on a full battery (PV was curtailed instead of exported), contradicting the documented priority Zone 0 > tariff; the now-dead surplus reset inside the TM body was removed (parity with the integration)
- Case F (night shutdown) now spares active surplus: new guard `NOT Surplus-Bool = on` plus a surplus reset as a safety net — previously F could disable the mode while Case A was tariff-locked, leaving the surplus bool stuck
- Surplus forecast forcing additionally tied to `SOC > zone-3 limit` — prevents 0A ↔ C mode flapping when the forcing fights the zone-3 safety stop on a deeply discharged battery (ported from the integration)
- New configuration check: with surplus export enabled, the export threshold must be above the zone-1 limit — otherwise the automation aborts with an error log, mirroring the existing zone-1/zone-3 check
- Surplus forecast forcing tied to `solar > hard_limit` instead of the raw forecast value alone — prevents forcing from staying active all day on a daily/morning forecast sensor. Exit lock (Case 0B) now blocks SOC **and** PV exit symmetrically, but only while PV actually exceeds the hard limit (ported from the integration, fixed there in `3ea1d7f`)

## [V307] – 2026-07-03

### Fixed
- Timer toggle forced on every mode change to `'0'` — AC charging exit (Case H/I), Case HT and all remaining cases (same gap as integration issue #10)

### Added
- Power Distribution blueprint for multi-instancing

### Changed
- Power distribution: PV weighting removed — pure SOC-weighted
- Docs: full multi-instancing README section with corrected formula, entity ID hint on capacity sensor, outdated SOC/PV slider reference removed

## [V306] – 2026-06-29
- Full feature parity with the German main branch (V302 → V306): multi-instancing, kW→W guards, self-adjusting wait, PV forecast suppression, surplus forecast entry, plus all bug fixes up to 2026-06-29

## [V302] – and earlier
Older versions are not documented retroactively.

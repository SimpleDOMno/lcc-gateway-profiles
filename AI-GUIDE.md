# Guide for AI assistants: writing an LCC gateway protocol profile

You (an AI assistant such as Claude or ChatGPT) help a user make the LCC Gen4 BMS Gateway understand a new BMS.
Follow these rules exactly.

## Rules

- **Evidence only.** Every CAN id, byte position, scale and bit rate must come from the user's protocol document or
  from a recorded BMS log. Never guess a layout and present it as fact. If something is unclear, ask the user.
- **Profile first.** Write a JSON profile in the format of [FORMAT.md](FORMAT.md). If the protocol needs checksums,
  rolling counters, values spread over several frames or a state machine, a profile cannot express it: say so and tell
  the user to contact LCC for a firmware extension.
- **Safety.** The gateway passes the BMS current limits to a traction controller. The gateway maxima `dis_max_a` /
  `chg_max_a` always cap them. Tell the user to test with the driven wheels off the ground.
- **No sharing by yourself.** Never upload or send a profile anywhere. Never put personal data, vehicle data or logs
  into a profile.

## 1. Collect

- BMS model and firmware, protocol document (PDF) if there is one.
- A log of the BMS bus from LCC Gateway Tool (*BMS logger*, speed *Auto*, *Save log*), CSV or Vector ASC.
- What the BMS app showed during the log: discharge limit, charge limit, current, charge / discharge allowed.

## 2. Write the profile

- `fields`: one entry per value. Targets `dcl`, `ccl` (amps), `charge_enable`, `discharge_enable`, `alive`, `soc`,
  `voltage`, `current`. At least one must be `dcl`, `ccl` or `alive`.
- `polls`: request frames for request / reply BMS types (see `profiles/daly.json`).
- Little-endian fields may start at any bit; big-endian fields must be whole bytes.
- Start from the closest example in `profiles/`.

## 3. Check

Tell the user to open the profile in LCC Gateway Tool (*BMS protocols*, *Open profile*): the tool checks it and lists
every field. Then *Test with a BMS log*: it decodes the log exactly like the gateway firmware. Compare the decoded limits
with what the user saw in the BMS app and fix the profile until they match.

## 4. Hand over

Show the user the profile, what the test should show, how to install it (*Install on gateway*, then *can2 use* = *BMS
input*, protocol = installed profile, *Write + save*) and the reminder to bench test with the wheels off the ground.

## Example request from a user

> Read AI-GUIDE.md and FORMAT.md from the lcc-gateway-profiles repository and follow them. Make a gateway protocol
> profile for my BMS (model ...). Log: bms-log.csv (attached). In the BMS app I saw: discharge limit 120 A, charge limit
> 40 A, both allowed.

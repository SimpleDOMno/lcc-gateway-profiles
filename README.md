# LCC Gateway protocol profiles

Protocol profiles teach the **LCC Gen4 BMS Gateway** a new battery management system (BMS) without a firmware update.
The gateway sits on the CAN bus of a **Sevcon / BorgWarner Gen4** motor controller in place of the BMS node the controller
expects (node 2), reads a real BMS on its second CAN port and passes the BMS current limits to the controller.

A profile is a small JSON file: in which CAN frame and at which bits the BMS sends its limits and permissions, and which
request frames it needs. You check it, test it against a recorded BMS log and install it over CAN with
[LCC Gateway Tool](https://lccnorge.no/lcc-gateway-tool-demo-english). It survives firmware updates.

This repository holds the format, the example profiles and a guide for AI assistants that write profiles.

| File | What it is |
|---|---|
| [FORMAT.md](FORMAT.md) | The `lcc-gateway-profile/1` format, every key explained |
| [AI-GUIDE.md](AI-GUIDE.md) | Rules for an AI assistant (Claude, ChatGPT and others) that writes a profile from your BMS log |
| [profiles/jk-pylon.json](profiles/jk-pylon.json) | JK BMS with the inverter CAN protocol PYLON (also Pylontech, Seplos, REC, Victron-type 0x351) |
| [profiles/daly.json](profiles/daly.json) | Daly Smart BMS with CAN (29-bit request / reply) |
| [profiles/orion-6b1.json](profiles/orion-6b1.json) | Orion BMS 2 with a custom CAN message 0x6B1 |
| [profiles/bench-test-can2-500k.json](profiles/bench-test-can2-500k.json) | Bench test: Pylon frames in, a test frame out |

## Workflow

1. **Record the BMS.** In LCC Gateway Tool open *BMS logger*, speed *Auto*, run it for a minute and *Save log* (CSV or
   Vector ASC). The logger only listens. Note what the BMS app shows at the same time (limits, current, charge or
   discharge allowed).
2. **Write the profile.** *BMS protocols* page, *New from template* or start from an example here. Every CAN id, byte
   position and scale must come from the log or the BMS document.
3. **Test it.** *Test with a BMS log* decodes the log exactly like the gateway firmware and lists the limits and
   permissions over time. Fix the profile until they match what the BMS app showed.
4. **Install it.** Connected over CAN: *Install on gateway* (written and CRC-checked). Set *can2 use* to *BMS input* and
   the BMS protocol to the installed profile, *Write + save*.
5. **Bench test** with the driven wheels off the ground.

The gateway never sends more than the configured maxima (`dis_max_a` / `chg_max_a`), raises the limits at a set rate
(200 A/s by default), cuts them at once and fades to 0 A when the BMS goes silent.

## Contributing a profile

Pull requests with new profiles are welcome. Please include the BMS model and firmware, where the layout comes from
(protocol document or log) and the result of *Test with a BMS log*. Never put personal data, vehicle data or raw logs
into a profile.

Protocols with checksums, rolling counters or values spread over several frames need a firmware extension:
[contact LCC](https://lccnorge.no/lcc-gateway-tool-demo-english#wpforms-form-225).

## Links

- Demo of LCC Gateway Tool in the browser: https://lccnorge.no/lcc-gateway-tool-demo-english
- Manuals: https://lccnorge.no/support/manuals/

Sevcon and BorgWarner are trademarks of their owners. LCC Norge AS is not affiliated with them.
The gateway sets the current limits of a traction controller: installation and service only by persons trained on
high-voltage vehicle systems.

Licence: MIT, see [LICENSE](LICENSE).

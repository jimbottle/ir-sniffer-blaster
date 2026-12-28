# Validation checklist

Status as of hardware bring-up. Ticked items were confirmed on the real board;
unticked items genuinely haven't been exercised yet.

## Build & connectivity

- [x] `esphome run` compiles with no errors.
- [x] Device joins WiFi (2.4GHz); web server (removed 2026-12-28) reachable at
      `http://ir-blaster-livingroom.local/` (DHCP; address held by lease reuse,
      router reservation pending — `home-assistant-pi-6sf`).
- [x] Adopted in Home Assistant. *(Corrected 2026-08-07 — this was stale, not pending.
      Evidence is the **ESPHome integration config entry**: `core.config_entries` pins
      "IR Blaster (Living Room)" to `host: 192.168.0.6`, recorded at
      `home-assistant-pi/CHANGELOG.md:1446` and `:1468`. That is the integration record
      itself, so it settles adoption directly.
      The existence of `button.ir_blaster_living_room_fan_power` is **corroborating, not
      dispositive** — an earlier draft of this line said HA "only" creates such entities
      from the ESPHome integration, which is false: template helpers and MQTT discovery
      create `button.*` entities too.)*
- [x] **HA can DELIVER an action to the device over the encrypted API.** *(R15 — CLOSED
      2026-08-07 by owner observation: pressing `button.ir_blaster_living_room_fan_power`
      from HA toggled the fan, and it has been in that state for some time. The owner also
      confirmed nothing had been changed or flashed beforehand, so this is the standing
      production firmware.
      **⚠️ 2026-08-18: the fan actuation cited here NO LONGER REPRODUCES** (regressed
      2026-08-17 ~23:48, `ir-sniffer-blaster-54y`). **This hop itself still holds** and is now
      on stronger evidence than R15 had: a `button.press` confirmed device-side, the board
      logging its own 38 kHz transmission decoding as `Symphony 0xD81` on 42/42 presses.
      What broke is downstream, past the emitter. Matches `docs/bangle-integration.md`'s
      R15 row.
      **This was an evidence gap, not a fault.** Adoption proves HA enumerated the device;
      it does not prove a command arrives, and **no HA-side artefact can settle it** —
      ESPHome buttons are stateless, so `button.*` state is HA's own locally-generated
      `last_pressed`, and `automation.last_triggered` only says the automation started.
      Three revisions of `docs/bangle-integration.md` cited one of those and were wrong.
      What closed it is the one thing none of them had: a human watching the fan.)*
- [x] OTA update succeeds (a second `esphome run` over the network). *(PASS 2026-08-09 —
      exercised **twice**, 27.48 s then 11.17 s, both reporting `OTA successful`. The boot
      banner also reports `Bootloader rollback: supported`, confirming the dual-partition
      layout: a failed OTA writes the inactive slot and leaves the running firmware
      intact. No brick risk on this board.)*

## Receive (sniff)

- [x] Receiver: a remote press produces a **decoded and/or raw** line in the ESPHome
      log. *(PASS 2026-08-09, R1 — the first observation of this path ever. It produced
      **both**: a 120-entry raw array and a clean decode, `Received Symphony: data=0xD81,
      nbits=12`.
      **It only works with `inverted: true`.** Run 1 with the previously-documented
      `inverted: false` returned every timing sign-flipped (0/24 matching the known-good
      array) and decoded as nothing. Run 2 with `true` matched 24/24 and decoded first
      press. `README.md` and `docs/troubleshooting.md` both asserted `false` in bold; both
      are corrected.)*
- [x] **Round trip: a capture replays and actuates the device (R1).** *(PASS 2026-08-09.
      `on_raw` → `transmit_raw` on-device, no HA in the loop: the fan toggled ~3 s after
      the capture with no second press. The board also heard its own replay and decoded it
      as the same `Symphony data=0xD81, nbits=12` — so the retransmission is faithful, not
      merely plausible.)*
      **⚠️ REGRESSED 2026-08-17 ~23:48 local — the fan has not responded to the blaster since, and is under diagnosis as `ir-sniffer-blaster-54y`.** The pass above remains true for its date; it is NOT current status.

## Transmit (blast)

- [x] Transmitter: a captured code, fired from a button, actuates the real device.
      (The `Fan Power` button toggled the fan, over the network via REST.)
      **⚠️ REGRESSED 2026-08-17 ~23:48 local — the fan has not responded to the blaster since, and is under diagnosis as `ir-sniffer-blaster-54y`.** The pass above remains true for its date; it is NOT current status.
      **⚠️ WHICH REST is unrecorded, and it matters (R12).** This device exposes two:
      ESPHome's own `web_server` on port 80, and Home Assistant's API. If it was the
      former — the likelier reading, since `web_server` is configured and needs no
      credentials — then this line proves the emitter works but says **nothing** about
      the HA path, and it is not evidence for R15. Whoever ran it should say which, or
      it should be re-run deliberately through HA.
- [ ] `send_raw_ir` service transmits a known raw array successfully. *(Not yet fired —
      transmit was proven via the `transmit_raw` button, not the HA service.)*

## Acceptance criteria (from the project brief)

- [x] Board boots, joins WiFi, and is reachable (HA + web server + OTA). *(All confirmed
      2026-08-09 — HA adoption and OTA both closed above.)*
- [x] Receiver: pressing any 38 kHz remote at the device prints decoded and raw IR to
      the ESPHome log. *(PASS 2026-08-09 — both forms; requires `inverted: true`. See
      Receive above.)*
- [x] Transmitter: a captured code can be replayed and the target device responds.
      *(**⚠️ REGRESSED 2026-08-17 ~23:48 local — the fan has not responded to the blaster since; under diagnosis as `ir-sniffer-blaster-54y`.** True for its date; NOT current status.)*
- [x] A generic service exists to transmit arbitrary raw IR timing arrays programmatically.
      (`send_raw_ir` is defined and the config validates; not yet fired end-to-end — see above.)

# Roadmap

A draft: challenge it when a milestone starts. v0.2 is the "finished" line,
everything after it is a bonus.

| Version | Content | Done when |
|---|---|---|
| v0.1 | Simulator, UDP receiver, decoder, CLI | The CLI shows live simulated telemetry, and broken packets never crash it |
| v0.2 | Live window with one alert | Telemetry is visible in the UI and a bad value raises an alert |
| v0.3 | Storage and queries | Past telemetry survives a restart and can be searched |
| v0.4 | Real orbit data | The app shows which satellite passes over Cologne, and when |
| v0.5 | Failure simulation, monitoring, hardening | Simulated failures are detected and shown |

## v0.1
UDP comes first, because one datagram carries one packet and needs no framing.

Concepts, in order:
1. Bytes, hex, endianness, signed numbers, scaling
2. Slices, ownership and borrowing, compared with C++
3. `Result`, `Option`, and errors versus panics
4. Packet design: header, length, sequence number, checksum
5. Unit tests: what deserves one, edge cases, malformed input
6. UDP sockets, datagrams, buffer sizes, timeouts
7. Detecting lost, duplicated and reordered packets
8. Crates, modules and a small CLI

Open decision: our own packet format, or the CCSDS Space Packet standard.

## v0.2
- First build one test screen in GPUI and in egui. Compare looks, memory, idle
  CPU and code, then decide in an ADR.
- Look: minimalist mission control. Black background, large thin headlines,
  grey secondary text, lots of space, color only for status.
- Signature effect: a field of small square dots that flicker slowly. Capped
  frame rate, paused when the window is hidden.
- Set budgets for memory, idle CPU and binary size, and measure them.

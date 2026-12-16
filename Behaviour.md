## Behaviour reference

| Power-on | RX5808 mode, 5865 MHz (register 0x01 default), gain 51, smoothing on, all registers at RTC6715 defaults; nothing is kept across power cycles |
| Modes | 0 = RX5808 (one channel), 1 = multi-channel (up to 8 slots), 2 = video (not implemented: the request is ignored), 3 = band scan (per-bin peak and mean across 5180-5945 MHz, read as 64-byte pages); 4 = update (Wi-Fi firmware update, entered with EXT UPDATE or four quick power-ons, not with MODE) |
| Mode switch | In place, no restart: applied in 0.03-0.8 ms |
| RSSI pin | The RX5808 curve ([RSSI curve](Hardware#rssi-curve)): ~0.4 V with no signal to ~1.19 V; 0 V in power-down. In multi-channel mode it follows the RSSI-pin slot (EXT RSSI\_PIN\_SLOT, default slot 1); a legacy 0x01 write retunes that slot |
| Gain | Fixed (index 51 by default; EXT GAIN overrides). The vendor AGC is off, so peaks aren't flattened. 51 keeps full sensitivity (within 1 dB of 60) and moves the clip point ~9 dB up |
| Readings | Each is band power around the channel from 256-sample 10-bit snapshots at 80 MS/s; RX5808 mode averages 4 snapshots per reading |
| Legacy register reads | Readings pause during a read's data bits: a ~5 ms gap per read at RotorHazard timing (hosts read right after a retune, so it doesn't affect lap timing). Extension block readouts don't pause readings |
| Bus robustness | Glitch filters on all three lines; frames under 25 clocks and all-ones frames are ignored; a stuck SELECT can't stall the receiver |
| USB console | 115200 baud (USB Serial/JTAG). `?` configuration, `T` statistics, `L` bus log, `B` reboot to the loader, `W` Wi-Fi update mode, `Y 0|1|3` mode, `K p v` scan parameter; more in `src/rx_bench.c` |

## What's verified

Bench tests on a XIAO ESP32-C5 driven by a XIAO ESP32-C6 test host, with a  
VTX on R3:

*   **Legacy bus:** 18/18 checks: FPVRaceOne's exact timing, 250 kHz, 32-clock  
    frames up to 4 MHz, back-to-back frames 1.5 µs apart, RotorHazard-style  
    read-back, power-down/wake, shared bus.
*   **Extension:** 29/29 checks: identify, INFO/PEAKS/REGS readout with CRC at  
    0.25-4 MHz, in-place mode switch, peak-hold, re-arm, gain and options, and  
    legacy reads while hopping.
*   **Unmodified FPVRaceOne** tunes the C5, follows its RSSI and times laps.
*   **60-minute soak:** modes switched every 30 s, 4 MHz readouts and legacy  
    reads throughout: no CRC, sequence, bus or register errors, no restarts.
*   **Separation:** in multi-channel mode the VTX channel reads ~30 dB above  
    the other seven RaceBand channels.
*   **Near/far:** a DJI O4 4 in from the receiver on an adjacent channel  
    costs a far quad about 2 dB (multi-channel mode) or under 1.5 dB (RX5808  
    mode, like a real RX5808); nothing on a distant channel.
*   **Noise floor:** the same on all eight RaceBand channels (within  
    0.5 dB) across power cycles.

The full test history is in the  
[development log](Development-Log).

## Limitations

*   **No video yet.** Video and full-range RSSI can't share the C5's capture  
    hardware, so video will be its own mode (6-bit composite through a  
    resistor ladder, after [C5VRX](https://github.com/Twotoz/C5VRX)).
*   **Antenna:** needed for RX5808 sensitivity; without it the receiver only  
    sees a 25 mW quad within about 2-3 ft (see [Lap timers](Lap-Timers#lap-timers-antenna-or-no-antenna)).
*   **Overload:** with the antenna, a nearby VTX clips the C5's input (at  
    25 mW within about 5 cm; at 600 mW across most of a room), ~4 dB later  
    than an RX5808 saturates. A second quad 4 in away on an adjacent channel  
    costs the timed quad about 2 dB.
*   **RSSI curve accuracy:** matched to two RX5808 modules on one channel  
    (R3); thresholds still need calibrating per receiver, as with an RX5808.
*   **No Wi-Fi while receiving:** the radio is used as the receiver. Wi-Fi  
    runs only in update mode, which stops receiving.
*   **Undocumented hardware paths:** the firmware uses undocumented ESP32-C5  
    PHY and debug-capture features, so it is pinned to ESP-IDF 6.0.2.

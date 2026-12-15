## Lap timers: antenna or no antenna

The antenna decides how far out the receiver starts to see a quad. Both  
setups use the same firmware and settings (default gain 51); only the  
host's thresholds differ.

|   | With the antenna | Without the antenna |
| --- | --- | --- |
| Sensitivity | Like an RX5808 | 30-40 dB lower |
| Sees a 25 mW quad from | Across a house, like an RX5808 | About 2-3 ft (0.6-0.9 m) |
| Sees a 600 mW quad from | Across a house; clipped across most of a room | Beyond 10 ft (3 m) |
| Near the gate at race power | Clipped, like a saturated RX5808 | Still rising, never clipped on the bench: the peak is the pass |
| Best for | Drop-in RX5808 behaviour, scanners | Gates the quads fly close to; ignoring quads elsewhere |

**Without the antenna** (bench, 2026-10-23): a Mach 3 VTX on R1 held at a  
series of distances, aimed at the receivers side by side. RSSI-pin  
voltages; the FPVRaceOne is an RX5808 lap timer, which has no antenna by  
design (its readings converted at ~9.6 mV per count):

| VTX distance | C5, 25 mW | C5, 600 mW | FPVRaceOne, 25 mW | FPVRaceOne, 600 mW |
| --- | --- | --- | --- | --- |
| 10 ft or more | 0.37 V (no signal) | 0.65 V (at 10 ft) | 0.51-0.85 V | 1.06 V (saturated) |
| 24 in | 0.50 V | 0.82 V | 0.95 V | 1.08 V (saturated) |
| 12 in | 0.63 V |   | 1.05 V (saturated) |   |
| 6 in | 0.70 V | 0.98 V | 1.05 V (saturated) | 1.08 V (saturated) |
| 2 in | 0.77 V | 0.94 V | 1.08 V (saturated) | 1.08 V (saturated) |

**With the antenna** (bench, 2026-10-18, 25 mW, RSSI-pin voltages):

| VTX position | RX5808 (FPVScanner, with antenna) | C5 with antenna |
| --- | --- | --- |
| Another room | 0.41-0.50 V | 0.51 V |
| Half way | 0.70-0.85 V | 0.65-0.82 V |
| About 1-2 m | 1.0-1.08 V (saturating) | 1.06-1.19 V |
| About 5 cm | 1.08 V (saturated) | 1.19 V (clipped) |

At 600 mW with the antenna, the C5 clipped across most of a room, and  
through a thick wall at 30 ft it still read only 12-16 dB below clip.

**Why a lap timer might leave it off.** An RX5808 at race power  
saturates metres before the gate, so its RSSI is flat across the pass;  
a timer that stamps the first sample of the maximum (FPVRaceOne, for  
example) then stamps early by about half the plateau. On the bench the  
FPVRaceOne was flat from 12 in at 25 mW and from 10 ft at 600 mW. Without  
the antenna the C5 is still climbing as the quad goes through (at 600 mW,  
+330 mV from 10 ft to 6 in), so the maximum is the pass itself, and quads  
in the pits or across the field stay at the floor.

**What changes for the host:**

*   **Lower thresholds.** The swing is smaller: ~0.37 V to ~0.77 V at  
    25 mW, ~0.65 V (10 ft) to ~0.98 V (6 in) at 600 mW. Within a couple of  
    inches the reading can dip slightly (0.94 V at 2 in against 0.98 V at  
    6 in). Run the host's calibration (FPVRaceOne's calibration wizard,  
    RotorHazard's enter/exit tuning) with the antenna off and the VTXs at  
    race power.
*   **Gate geometry.** At 25 mW the quads must pass within about 2 ft of the  
    receiver; at race power the reading starts rising from 10 ft or more.  
    Mount it at the gate, close to the flight line.
*   Everything else is unchanged: tuning, both modes, the bus extension.

**A second quad close by** (with the antenna): a DJI O4 transmitting  
4 in from the receiver on an adjacent channel (52 MHz from the timed  
quad's) lowered the timed quad's reading by about 2 dB in multi-channel  
mode, and by under 1.5 dB in RX5808 mode, about what it did to the  
FPVRaceOne next to it. On a distant channel it cost nothing. At 4 in it  
lifts the floor of the other slots by about 2 dB. Lowering the gain  
doesn't help: the overload happens ahead of the gain stage.

These are bench numbers from one house; the exact distances depend on VTX  
power, antenna orientation and the gate. Track tests are still to come.

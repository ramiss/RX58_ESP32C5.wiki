## Flashing

Each [release](https://github.com/ramiss/RX58_ESP32C5/releases) carries  
`RX58_ESP32C5-merged.bin`: bootloader, partition table and app in one file,  
flashed at offset 0 (a local build's `firmware.factory.bin` is the same  
thing).

**Windows:** download the  
[RX58\_ESP32C5 Flasher](https://github.com/ramiss/RX58_ESP32C5-Flasher/releases/latest/download/RX58_ESP32C5-Flasher.exe),  
a portable app that flashes any release straight from GitHub (or a local  
`.bin`). A new board needs BOOT held while plugging it in the first time; a  
running receiver is updated without touching it.

**Any platform, with** [**esptool**](https://github.com/espressif/esptool) **5:**

1.  Unplug the XIAO, hold **BOOT**, plug it in, release BOOT.
2.  Flash:

```plaintext
esptool --chip esp32c5 --port COM7 --before no-reset --after no-reset write-flash 0x0 RX58_ESP32C5-merged.bin
```

1.  Unplug and replug (or press RESET) to start the firmware.

**Updating a running receiver:** send the single character `B` on its USB  
serial port; it reboots into the ROM loader ("download\_boot=requested"),  
then flash as in step 2. `.\tools\pio.ps1 run -t upload` does all of this  
for you.

\> **Don't let esptool reset a running receiver.** With this firmware  
\> running, esptool's default DTR/RTS reset leaves the XIAO's USB dead until  
\> it is unplugged. Always pass `--before no-reset` (enter the loader with  
\> `B` or the BOOT button instead), and open the serial port with DTR and  
\> RTS low.

\> **Flash the merged image, not the app image alone.** After a Wi-Fi  
\> update the receiver runs from its second firmware slot, so writing  
\> `RX58_ESP32C5-firmware.bin` at 0x10000 by hand changes nothing. The  
\> merged image (and the flasher, and `pio run -t upload`) resets the slot  
\> choice.

### Updating over Wi-Fi

From firmware 0.10 a receiver can be updated from a phone or PC while it  
stays in the host. Boards with 0.9 or older need one USB flash first (0.10  
changed the flash layout).

1.  **Enter update mode**, either way:
    *   **From a host that supports it** (EXT UPDATE, see the  
        [datasheet](Datasheet#75-firmware-update-mode)).
    *   **Any host:** power the receiver on four times in a row, each  
        within 5 s of the last: cycle the host's power or the receiver's  
        USB cable (about a second off, a second on), or press the XIAO's  
        RESET button four times, about a second apart.
2.  **Join the Wi-Fi network** `RX58-XXXX` with password `rx58update`.  
    Most phones then open the update page by themselves; if not, browse to  
    **http://192.168.4.1**.
3.  **Drop in** `RX58_ESP32C5-firmware.bin` from the  
    [release](https://github.com/ramiss/RX58_ESP32C5/releases) you want  
    (not the merged image). The page checks the file, saves it and the  
    receiver restarts into the new firmware.

The receiver stops receiving while it is in update mode; the RSSI pin sits  
at its no-signal level. It goes back to normal by itself after an update,  
from the page's **Leave update mode** button, or after 10 minutes with no  
upload. If the new firmware fails to start, the receiver goes back to the  
previous one on its next power-on.

### Updating from the host, over the bus

From firmware 0.12 a host that has the image itself (for example, FPV  
Scanner Plus, which gets it from its phone app) can write it to the receiver  
over the same 3 wires, with no Wi-Fi. This needs support in the host:  
[datasheet 7.6](Datasheet#76-firmware-update-over-the-bus).

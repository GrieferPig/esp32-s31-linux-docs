# Feature support

The standard [full board configuration](../get-started/build-configuration.md)
includes optional buses, audio, storage, and networking drivers.

## Availability labels

| Label | Meaning |
|---|---|
| 🟢 Included | The default build selects this support; runtime setup may still be required |
| 🟡 Implemented | A driver or protocol path exists |
| 🟠 WIP | Integration remains incomplete |
| 🔴 Absent | No ESP32-S31 implementation is provided in this repository |

These labels describe the [build configuration](https://github.com/GrieferPig/esp32-s31-linux/blob/main/Makefile)
and driver support.

## System

| Feature | Availability | Notes |
|---|---|---|
| Linux, Sv32 MMU, and flash XIP | 🟢 Included | Configured for 16 MiB flash and 16 MiB PSRAM |
| Dual-core SMP | 🟢 Included | Both HP harts are configured to run Linux |
| Persistent root filesystem | 🟢 Included | SquashFS with a JFFS2 writable layer |
| Removable storage and swap | 🟢 Included | FAT/VFAT, built-in ext4, SD/MMC, USB storage, and swap |
| Runtime overlays | 🟢 Included | Peripheral selection, pin routing, and saved settings |
| CPU frequency scaling | 🟢 Included | Shared 80, 160, 240, and 320 MHz policy |
| CPU idle | 🟢 Included | Firmware-assisted WFI |
| LP firmware and mailbox | 🟡 Implemented | remoteproc, PING/PONG, timer and GPIO diagnostics |
| Suspend-to-idle | 🟡 Implemented | The LP timer-wake diagnostic polls on the HP CPU |
| Timed deep sleep | 🟡 Implemented | Timed wake follows the cold-boot path |
| Normal poweroff | 🟡 Implemented | Does not arm timed wake; restart through external reset or a power cycle |
| Suspend-to-RAM and LP GPIO wake | 🟡 Implemented | Timer/GPIO wake paths exist |

Linux, LP firmware, and OpenSBI use matching sleep protocol definitions. See [Power management](../api-guides/power-management.md)
for commands and wake-source settings. Source references:
[Linux sleep structure](https://github.com/GrieferPig/linux-esp32-s31/blob/v6.18-esp32-s31/include/linux/soc/espressif/esp32s31-lp-protocol.h),
[OpenSBI validation](https://github.com/GrieferPig/opensbi-esp32-s31/blob/v1.9-esp32-s31/platform/generic/espressif/esp32s31/services.c).

## Radio

| Feature | Availability | Notes |
|---|---|---|
| Wi-Fi station | 🟢 Included | Single-station mac80211/cfg80211, `iw`, and `wpa_supplicant` |
| Bluetooth | 🟢 Included | BTstack with direct HCI; an alternate Linux HCI frontend exists |
| AP, AP+station, and protected AP | 🔴 Absent | These modes are not exposed by the current SoftMAC frontend |
| Software monitor | 🟠 WIP | Uses the station-filtered receive path; not full promiscuous capture |
| Enterprise authentication | 🟠 WIP | No firmware EAP vendor interface is exposed |
| Active Wi-Fi suspend/recovery | 🔴 Absent | A running interface vetoes suspend with `EBUSY`; active-link replay/reassociation is not implemented |

The supplied root filesystem uses BTstack. Trying BlueZ also requires selecting
the Linux HCI frontend and changing the rootfs package/post-build settings:
the current post-build script removes BlueZ, D-Bus, and related library files.
Selecting a BlueZ package alone is insufficient. See the [post-build removal rules](https://github.com/GrieferPig/esp32-s31-linux/blob/main/buildroot-external/board/esp32-s31/post-build.sh).

For the available setup paths, see
[Wi-Fi and Bluetooth](../api-reference/radio/index.md) and
[Advanced Wi-Fi](../api-guides/wifi-advanced.md).

## Peripherals

| Feature | Availability | Notes |
|---|---|---|
| GPIO and UART0 console | 🟢 Included | GPIO character device and the UART0 console |
| Optional UARTs | 🟡 Implemented | UART1/2 routes and UART3 DMA; the supplied UART3 HIL cases use internal loopback |
| I2C0/I2C1 | 🟡 Implemented | Long-transfer batching exists |
| GPSPI2/GPSPI3 host | 🟡 Implemented | 8-bit words; data-lane settings depend on the controller and selected device |
| GPSPI target | 🟡 Implemented | DMA transfers up to 4096 bytes |
| I2S/TDM | 🟡 Implemented | Playback/capture and configurable framing; supplied overlays consume external BCLK/WS |
| SD/MMC | 🟡 Implemented | Slot wiring and bus width selected by overlay |
| Ethernet | 🟡 Implemented | Requires matching external PHY configuration and wiring |
| USB gadget | 🟡 Implemented | The standard kernel includes ACM/ECM configfs support; select a function at runtime; outside the standard HIL suite |
| USB host | 🟢 Included | Host controller and storage support are selected by default |
| AHB/AXI GDMA | 🟡 Implemented | Both providers are built in and used by the corresponding peripheral drivers |
| Timers, PWM, and pulse counter | 🟡 Implemented | Timer 1 in each timer group is reserved for CPU idle |
| Analog and sensor blocks | 🟡 Implemented | ADC/DAC/touch/comparator through IIO; temperature through hwmon |
| Watchdog, NVMEM, RNG, and crypto | 🟡 Implemented | Integrated with their Linux subsystems |
| TWAI/CAN | 🟡 Implemented | SocketCAN binding and overlays exist |
| RMT | 🔴 Absent | No ESP32-S31 driver or device-tree node in the repository |

See [Using peripherals](../user-guides/peripherals.md) for setup,
[Peripheral reference](../api-reference/peripherals/index.md) for API settings
and transfer limits, and [Modules and boards](../hw-reference/modules-and-boards.md)
for default GPIO assignments. The [overlay catalog](overlay-catalog.md) lists
the controller selections.

## ESP32-P4 rev1.3

These results apply to the Waveshare ESP32-P4-WIFI6-DEV-KIT with a 5-inch Raspberry Pi Touch Display 2. Run `make TARGET=esp32p4 p4-linux` to build Linux and Buildroot, then use `p4-fit` for the native U-Boot image. The P4 image has no ESP-IDF dependency. Cold-boot tests use a hardware reset on EN.

| Feature | Board verification |
|---|---|
| U-Boot, Linux and Buildroot | Repeated EN resets reached a dual-hart Linux shell on the default USB Serial/JTAG console. File, pipe and tmpfs checks passed. A 16 KiB console transfer matched byte-for-byte. The rebuilt SPL and U-Boot proper booted with a 65,281-byte DTB in the verified 64 KiB PSRAM handoff |
| I²C1, MIPI DSI and GT911 | Earlier tests verified the 720×1280 RGB565 framebuffer, scanout interrupts, GT911 and backlight on GPIO7/GPIO8. On two later EN boots, the I3C block in legacy mode returned a write-address NACK for a read of the panel MCU ID at 0x45, before sending the register number. GT911 and ES8311 answered on the same pins, and a prior passing image also reproduced the failure. The framebuffer and touch probes deferred on those boots while their suppliers were unavailable. A standalone ESP-IDF reference also received an address NACK at 0x45 on two EN boots using hardware I²C1 at 100 kHz. GT911 and ES8311 acknowledged on the same GPIO7/GPIO8 bus, and the ES8311 ID register returned 0x83. After the board was powered again, 0x45 bound to the panel controller driver, the framebuffer read back all 1,843,200 bytes, the backlight changed and restored, and the scanout IRQ advanced by 120 in two seconds. After a further EN reset GT911 registered, but configuration and touch-register transactions returned timeouts, and a six-second sample produced no input events. |
| I²C0 | Routed GPIO7/GPIO8 to HP I²C0 in a test DT. Read the GT911 ID through 32 combined transfers and both ES8311 ID registers. An empty address returned ENXIO and the next GT911 transfer passed. IRQ44 delivered 36 interrupts |
| LP I²C | At 100 kHz on GPIO7/GPIO8, two EN resets passed 32 GT911 reads, both ES8311 ID registers, NACK recovery, and 15-, 16-, 17-, 32- and 40-byte GT911 reads. A full 16-byte FIFO required the hardware NACK setting for STOP. The standard DT selects HP I²C1 |
| microSD and USB 2.0 high-speed host | Detected the microSD card and a USB flash drive on a hub. Two independent 1 MiB reads from each device produced matching hashes. The 4-bit microSD card negotiated 40 MHz and high-speed mode on two EN boots. The same 32 MiB buffered workload rose from 9.11 to 17.79–17.80 MiB/s versus the 20 MHz image, with 4 KiB random-read median latency moving from 0.99 to 0.77 ms. Two 16 MiB read hashes matched the 20 MHz baseline. Slot 1 still clocked at 400 kHz during enumeration and at 20 MHz afterward. The high-speed USB comparison used the same flash drive and hub with buffer DMA and descriptor DMA. Buffered 32 MiB reads at 128 KiB per request measured 12.07 and 12.09 MiB/s, with matching 16 MiB hashes. Both modes generated about 8,000 USB host interrupts per second while idle. Under buffer DMA, unbinding the external hub reduced the two-second interrupt count from 16,298 to zero. Rebinding restored the drive and a matching read test. |
| USB 2.0 full-speed device | The debug connector operated as a fixed-role CDC ACM gadget in a test DT. Windows enumerated COM12 and transferred 8,193 bytes in each direction with identical hashes on two EN resets and after gadget unbind/rebind. Restoring the default DT brought back USB Serial/JTAG and passed high-speed host storage again. Full-speed host role remains untested |
| RMII Ethernet | The combined default image negotiated 100 Mbps full duplex and obtained an IPv4 DHCP lease on two EN boots. All 32 requests with 1,472-byte payloads returned on each boot. Reading 3 MiB each from microSD and USB during a separate 70-packet run also passed with zero RX/TX errors or drops. EMAC now has a dedicated 64 KiB SRAM pool. JTAG read RX/TX ring bases 0x4ff04000/0x4ff05000 and frame buffers 0x4ff08000/0x4ff0c000. The generic reserved-memory warning compares the CPU alias with the DMA aperture; these readbacks confirm the translation. An earlier image also passed IPv6 and PTP clock checks. |
| I²S and ES8311 | I²S0, I²S1 and I²S2 each passed 48 kHz microphone capture and full-duplex codec digital loopback with 47,872 frames in each direction. The board defaults to I²S0. I²S1 and I²S2 used the same codec pins in separate test DTs. Speaker output remains untested |
| Timer-group watchdogs, PCNT and AHB GDMA | Armed, serviced and disarmed both watchdogs. PCNT counted edges on the SDIO pins. AHB GDMA transferred audio and passed byte comparisons for one 1 KiB copy in SRAM and one in PSRAM. Two runs of kernel dmatest each completed 16 randomized copies with zero failures |
| AXI GDMA | All three channel pairs copied 1 KiB in coherent SRAM and in PSRAM and filled 1 KiB of PSRAM. Byte comparisons and all three RX interrupts passed. Kernel dmatest passed 16 randomized PSRAM copies. Peripheral-triggered transfers remain unverified |
| 2D-DMA | Both channel pairs passed linear and strided DMAengine transfers in SRAM and PSRAM after two EN resets. The 32 KiB PSRAM copy and destination gap checks matched byte-for-byte, with four RX completions per pair. Kernel dmatest passed 16 randomized copies |
| GPSPI2 and GPSPI3 | Both PIO masters passed 72 exact transfers per EN reset on the P6 GPIO21 matrix loopback, with two EN resets per controller. Tests covered all four SPI modes, 100 kHz to 2 MHz, and lengths of 1 to 127 bytes. Each run delivered 96 SPI interrupts. External devices and DMA are untested |
| LP-SPI | The master passed 72 exact GPIO3 LP matrix loopback transfers on each of two EN resets, using four SPI modes and rates from 100 kHz to 2 MHz. Each run delivered 96 LP-SPI interrupts. LP I²C repeated its variable-length read and NACK recovery tests after the LP pin-mux changes |
| HP UART1 through UART4 | All four PIO ports passed 5,702 bytes each through a GPIO3 matrix loopback, from 1,200 to 921,600 baud. The test checked termios readback, byte equality and elapsed wire time. UART4 repeated the test after a second EN reset. The default console remained USB Serial/JTAG |
| LP UART | Two EN resets each passed 5,605 exact bytes on the GPIO3 LP matrix loopback at 9,600, 115,200 and 921,600 baud. Termios readback and transfer time matched the requested baud rates. JTAG confirmed the XTAL/2 source and GPIO3 route. The HP UART4 regression also passed |
| On-chip temperature sensor | hwmon reported about 37.8°C. Lowering the alarm threshold triggered one hardware interrupt, and restoring the threshold cleared the alarm |
| LEDC PWM | A device-tree test routed channel 0 to GPIO3 and measured about 999 Hz through PCNT. Tests covered 25%, 75%, 0%, 100% and disabled output. The default board leaves the output pin available |
| Motor-control PWM | Both groups produced 1 kHz at 25% duty. Hardware capture returned a 1 ms period and 250 μs on time. Disabling the paired output preserved the waveform |
| RMT pulse transceiver | The bundled LIRC driver returned all five pulses at their exact programmed durations over a GPIO3 loopback. The board leaves the pin available by default |
| AES and SHA | All 13 hardware known-answer cases passed. Tests covered seven SHA variants, interleaved hash state, and AES-128/256 ECB, CBC and CTR |
| TWAI Classic CAN | All three controllers returned standard, extended and remote frames over a GPIO3 self-test route at 500, 125 and 10 kbit/s. Each reported 9 TX, 9 RX and zero errors. External CAN transceivers and wiring remain untested |
| RSA and ECC | RSA-2048/4096 matched independent encryption vectors and decrypted them successfully. P-256 ECDH generated the expected public keys and shared secret and rejected invalid peer points |
| Timer-group counters | All four 54-bit timer channels passed exact maximum loads, range checks, 1 MHz up-counts and 500 kHz down-counts across wraparound. Both watchdogs still passed their ioctl test. All four timer IRQs delivered one-shot events and 80 ms periodic events through the Counter character device. The event captured the current count, and disarming stopped further events. |
| RTC counter | Read the single 48-bit counter after an EN reset. Three successive samples measured about 125.4 kHz on the default RC slow clock. JTAG confirmed both hardware snapshot registers and the enabled register clock |
| LP SAR ADC | Four ADC1 header inputs appeared in IIO after two EN resets. With the eFuse offset loaded through the shared analog I2C master, GPIO23 weak pull-down produced 27–37 counts, and weak pull-up produced 4095. Rebinding reloaded the offset, with 42–55 pull-down counts. The temperature-sensor threshold alarm also passed. ADC2 and calibrated voltage conversion remain unverified |
| HP SAR ADC | On two EN resets, 1-, 3- and 4-channel ADC1 configurations each captured more than 2,000 IIO scans at about 1 kHz through AHB DMA. GPIO23 produced 0–24 counts with weak pull-down and 4095 with weak pull-up. Both runs reported 66 RX interrupts. LP one-shot reads resumed when the HP buffer stopped. |
| Pixel Processing Accelerator | Native V4L2 RGB565 passed 90° rotation up to 640×480, combined horizontal and vertical mirroring, and 2× and 1.5× scaling after two EN resets. Both 2D-DMA pairs still passed linear and strided copies between SRM runs. RGB565 rectangle fill passed in a register-level test on both DMA channels. The 720×1280 V4L2 test ran out of contiguous PSRAM when allocating its second frame. Blending remains unverified. |
| UHCI UART DMA | The UART4 opt-in DT assigns AHB GDMA pair 2 to UHCI and retains LP ADC one-shot reads. The GPIO3 loopback transferred 22,099 bytes per direction per open at 1,200–921,600 baud, including a 16,397-byte burst across the RX ring. Two opens on the final test produced 38 RX and 34 TX DMA interrupts. The standard board DT keeps the HP ADC buffer. External UART peers and DMA on UART0–3 remain unverified. |
| I3C master | The optional GPIO4/5 DT registered a pure I3C bus and received three hardware responses to RSTDAA, DISEC and ENTDAA on an empty bus. On GPIO7/8 in legacy mode, two EN resets each passed 32 GT911 combined reads, both ES8311 IDs, FIFO reads through 128 bytes and recovery after an address NACK. Each run recorded 43 transfer interrupts after probe. Native target enumeration and SDR data remain unverified. |
| PARLIO | The DMAengine frame driver passed GPIO-matrix loopback on two EN boots with the opt-in device tree. Userspace verified 1-, 2-, and 4-bit buses at 1 MHz, up to 4,096 bytes per frame, TX-only operation, recovery after an RX clock timeout, and unbind/rebind with an open descriptor. SDMMC handled interrupts on CPU1, and the frame tests also passed after migrating PARLIO TX to CPU1. With the default device tree restored, HP ADC1 and both storage devices passed again. External peers and 8- or 16-bit wiring remain unverified. |
| JPEG decoder | The default kernel exposes JPEG OUTPUT and GREY CAPTURE through V4L2 mem2mem. On two EN boots the test verified 16×16, 32×24, 320×240 and 1024×1024 baseline grayscale frames pixel by pixel, including an unaligned start-of-scan offset. A deliberate coded-frame size mismatch returned an empty error buffer, and the next frame on the same queues passed. Parallel userspace tests passed for JPEG and the PPA node. The register-level module verifies both 2D-DMA pairs, JPEG DONE and DMA EOF interrupts, and output guard bytes. Color decoding and encoding remain pending. |
| ESP-Hosted C6 | Function 1 never became ready during the failing probe. The card accepted IOE=0x02 and returned IOR=0x00. An independent ESP-IDF host reproduced these values at 1-bit, 400 kHz. A GPIO-driven read-only CMD52 on the same wires returned a CRC-valid R5 shortly after reinitialization, then timed out 41–62 ms after reinitialization across two runs without writing IOE. At 62 ms, CMD5 also timed out over GPIO and the MMC controller. GPIO54 remained high at the P4 pad and idle clock edges were visible. C6-side firmware state and supply voltage remain unverified. The schematic exposes C6 BOOT and UART on P2. After the board was powered again, Linux enumerated the two functions as 0092:6666 and 0092:7777, but the default ESP-Hosted driver timed out probing both. A subsequent EN reset got timeouts and CRC errors during card initialization, and a controller rescan left no SDIO function enumerated. A runtime test used legacy ESP-Hosted-FG at 47a14ad with the timer API updated for Linux 6.18. After a controller rescan, FG bound function 1, read IOE=0x02 and IOR=0x02, and sent OPEN_DATA_PATH successfully. A later read showed INTx=0x02 with zero packet length, status, and credit token. The FG INIT event, control device, network ports, and Bluetooth HCI did not appear. The default NG module was restored and returned EINVAL on both functions on the same enumerated card. Wi-Fi and Bluetooth with a Windows peer remain unverified. |

### P4 Ethernet transmit performance

The eight-entry SRAM transmit ring inherited a completion threshold of 25 frames. The queue could stop before a descriptor requested an interrupt, leaving reclamation to the 5 ms timer. The P4 driver now requests a completion interrupt every four frames. The timer still handles short bursts, and the SRAM ring size stays the same.

On one EN boot, a 4–25–4 comparison looped 4,096 frames with 1,500-byte payloads through the local MAC at each setting. All payloads matched, with no duplicates. At 25 frames the benchmark measured 15.39 Mbps and 16.78 ms p95 latency. At four frames it measured 39.22–39.35 Mbps and 3.35 ms p95 latency. This is a local send-and-receive workload on the same MAC.

An 8 MiB TCP transfer to the Windows Wi-Fi peer over the same routed path rose from 13.17 to 46.91 Mbps in a 25-to-4 comparison. The reverse transfer rose from 33.31 to 43.23 Mbps. Transmit CPU usage across both cores increased from 3.53% to 22.22%, and the minimum available memory during transmit changed from 7,972 to 7,924 KiB. A separate run with automatic settings measured 31.41 Mbps transmit and 44.50 Mbps receive. The Ethernet RX/TX error and drop counters showed no increment during the controlled comparison.

After two EN boots, the default TCP and MTU-sized ping tests passed. On the second boot, simultaneous 64 MiB buffered reads from microSD and USB measured 15.25 and 8.40 MiB/s while all 100 Ethernet gateway pings returned with no counter increases. Separate 16 MiB read hashes matched the storage baselines.

### P4 storage performance and USB autosuspend

A 256 MiB buffered microSD read at 40 MHz with 128 KiB requests sustained 18.04 MiB/s and used 42.64% of the two cores combined. Available memory went from 8,944 KiB to 7,420 KiB at its lowest and returned to 8,908 KiB after releasing the read buffer and discarding cached pages. The same 256 MiB benchmark on the runtime-PM image measured 18.05 MiB/s and 43.45% combined CPU with USB active, versus 18.12 MiB/s and 29.79% with USB suspended. An independent suspended-host run measured 18.12 MiB/s and 29.65%.

The high-speed USB controller uses bus suspend and clock gating. The controller's partial-power-down restore reported device mode during host resume and disconnected the external hub. The P4 clock-gating path kept the hub and flash drive attached. With both devices suspended, the host interrupt count stayed flat in two-second samples, compared with about 8,000 interrupts per second with the bus active.

USB storage autosuspend is opt-in. To reproduce the test for the drive on port `1-1.3` with block device `sda`, check the USB device path and the SCSI device behind `/sys/class/block/sda/device`. Set the SCSI device's `power/autosuspend_delay_ms` to 2000 and set both devices' `power/control` to `auto`. Wait for the root hub, external hub, USB device and SCSI disk to report `suspended` in `power/runtime_status`, sample the host IRQ counter in `/proc/interrupts`, then reopen the disk and read 4 KiB. Repeat through three idle and read cycles and compare the bytes. Set both controls to `on` for the active-bus latency baseline. On each of two EN cold boots, three wake cycles returned identical 4 KiB samples. Opening the device and reading took 2.7–3.4 ms with the bus active and 136–148 ms after suspend. A 16 MiB USB read and two 16 MiB microSD reads matched their baseline SHA-256 hashes. When the hub started suspended, reading 3 MiB from each device while pinging the Ethernet gateway returned all 70 replies without increasing the Ethernet error or drop counters. The default storage policy keeps the disk active.
A heavier test running two storage hash pipelines with Ethernet traffic hit a no-MMU allocation failure. The failing bFLT process needed an order-7 contiguous allocation and the buddy allocator had no 512 KiB block despite about 7.4 MiB free. A separate 64 MiB microSD read reproduced the same order-7 failure when starting a BusyBox applet, with about 9.1 MiB free. With USB suspended, a 64 MiB read at 256 KiB per call measured 18.00 MiB/s and about 39.5% aggregate CPU with buffered pread, versus 18.19 MiB/s and about 17.8% with a splice pipe drained to /dev/null. The block counts differed by one request and throughput was close to the 40 MHz four-bit bus limit.


The Waveshare Touch Display 2 device tree had 900 KiB reserved for firmware rotation and 3 MiB reserved for an OV5647 camera buffer pool. The native DSI driver scans the portrait framebuffer directly and the board has no OV5647. Removing those unused reservations raised boot-time available RAM from 18,364 to 22,336 KiB. The active framebuffer, USB and Ethernet DMA pools, and SD clock configuration remained in use.

On each of two EN cold boots, the board read microSD four times for 64 MiB per pass and started 32 BusyBox applets. It then computed SHA-256 over 16 MiB from microSD and USB in parallel while pinging the Ethernet gateway. Both digests matched their existing baselines and all 80 pings returned on each boot. The second run verified no change in interface error and drop counters. The same workload reproduced an order-7 bFLT allocation failure with the previous DTB. Reducing pageblock size or enabling the allocator's defrag policy also reproduced the failure. With the panel inactive on both test boots, 64 MiB USB buffered reads measured 11.77 MiB/s with the old DTB and 12.02 MiB/s after reclaiming RAM. The panel's previous intermittent 0x45 NACK also occurred with each DTB.

## Testing

The project includes host tests and board/peer test programs. The HIL
`usb-drive` case covers host storage; it does not cover gadget functions or
all USB device classes. See [HIL testing](../contribute/testing-hil.md) for
commands, fixture setup, and result collection.

### Flash and persistent storage

The compact layout gives persist 2120 KiB and Linux/rootfs 6 MiB each, with no
HIL scratch partition. Only matched slot-wise updates of the same layout
preserve persist; back up externally before changing the layout.

NOR programming and JFFS2 failures can affect saved settings or startup.
When reporting a failure, include
the boot log, image identity and triggering operation, including any
`esp32s31-flash: ROM ... failed` or
`S31 overlay: failed to mount persist as JFFS2` message.

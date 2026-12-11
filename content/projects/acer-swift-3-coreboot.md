---
title: "Acer Swift 3 Coreboot"
date: 2026-12-11
categories: 
  - "projects"
tags: 
  - "bootguard"
  - "coreboot"
  - "edk2"
---

# Porting coreboot to the Acer Swift 3 (SF314-52)

Porting coreboot to the Acer Swift 3 SF314-52 (based on Pegatron SU4EA board) was a new project I took on recently because I had this laptop laying around doing nothing. The schematics are readily available online, it made it quite a bit easier for finding the debug ports, power switch and memory pinout. This post will describe how I went about porting it for my 8GB Hynix model, and your mileage may vary for different RAM sizes, I haven't tested. The two biggest hurdles were memory training and me ripping the pads on the reset jumper.

## 1. Bench Setup

This machine has Intel Boot Guard disabled (RDMSR 0x13a = 0x0), so [deguard](https://github.com/coreboot/deguard) wasn't needed.


* **SPI Flashing:** Soldered a FlashcatUSB Pro SPI directly to the 8 MB main BIOS chip (a GigaDevice `GD25Q64(B)`), then pulled and a good dump. I have patched flashrom to add the FlashcatUSB Pro programmer.
* **Power & Serial Automation:** Wired a CH347F to both the `JRST3102` jumper to GPIO pins 4 and 7 and the `PCH_UATR0_DEBUG_TX` test point found on the SU4EA schematic to UART0.

From the dump and schematic, I mapped out `board.fmd`:
```fmd
FLASH 8M {
	SI_DESC@0x0 0x1000
	SI_ME@0x1000 0x1ff000
	SI_BIOS@0x200000 0x600000 {
		EC@0x0 0x20000
		SMMSTORE@0x20000 0x40000
		RW_MRC_CACHE@0x100000 0x10000
		FMAP@0x110000 0x1000
		COREBOOT(CBFS)@0x111000 0x4ef000
	}
}
```

Because the EC firmware lives on the main SPI flash, the EC region at the start of `SI_BIOS` has to be preserved (or reimplemented in an open source manner at a later date).

## 2. Bootblock: Getting Signs of Life

The first milestone was getting a response over UART. This should have been fairly quick, but in my infinite wisdom, I decided to try wiring it up while being incredibly sleep deprived, which resulted in swapping the ground and RX pins on the CH347F. Thankfully the CH347 survived, and the next day after sleeping the issue was fixed. Difficulty getting proper output continued, so I overwrote the boot block to just create a ~1khz square wave on the UART pins, and that worked, but this showed my soldering job was leaving much to be desired, so the soldering was corrected, and low and behold, proper bootblock coreboot output!


```
[NOTE ]  coreboot-26.09-1007-gffc63addaacd Thu Dec 10 10:16:34 UTC 2026 x86_32 bootblock starting (log level: 8)...
[DEBUG]  CPU: Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz
[DEBUG]  CPU: ID 806ea, Kabylake Y0, ucode: 000000f5
[DEBUG]  CPU: AES supported, TXT NOT supported, VT supported
[DEBUG]  MCH: device id 5914 (rev 08) is Kabylake-R ULT
[DEBUG]  PCH: device id 9d4e (rev 21) is Kabylake-U iHDCP 2.2 Premium
[DEBUG]  IGD: device id 5917 (rev 07) is Kaby Lake-R ULT GT2
[WARN ]  PMC: Duplicate GPE DW register values detected; using default GPE route from MISCCFG register
[DEBUG]  Starting cbfs_boot_device
[DEBUG]  Starting cbfs_boot_device
[DEBUG]  FMAP: Found "FLASH" version 1.1 at 0x310000.
[DEBUG]  FMAP: base = 0x0 size = 0x800000 #areas = 6
[DEBUG]  FMAP: area COREBOOT found @ 311000 (5173248 bytes)
[INFO ]  Booting from COREBOOT region
[INFO ]  CBFS: mcache @0xfef04e00 built for 14 files, used 0x300 of 0x4000 bytes
[INFO ]  CBFS: Found 'fallback/romstage' @0x67dc0 size 0xf130 in mcache @0xfef04e8c
[DEBUG]  BS: bootblock times (exec / console): total (unknown) / 114 ms
```

On the SF314-52, the debug header routes to LPSS UART0 on `GPP_C8` and `GPP_C9`. By configuring those two pads to `NF1` in `bootblock_mainboard_early_init()`, coreboot's earliest stage could transmit over my precariously attached wires to the CH347F. Seeing the bootblock banner scroll across `/dev/ttyACM*` confirmed the SPI layout, CPU reset vector, and serial wiring were all solid.

## 3. Romstage: pain

Getting through `romstage`, specifically Intel FSP-M memory initialization was by far the hardest part of the port for me. 
I had no prior experience with any setup, so this portion leaned heavily on clanker support.

This laptop has soldered ram: 4×1GB (512M×16) Hynix chips per channel across two channel. Because they are soldered, theres no SMBus SPD EEPROM for FSP-M to get, so we have to feed routing information to FSP-M in `romstage.c`.

Here is where i spent many hours staring at:
```
[EMERG]  FspMemoryInit error, status=0x80000007
```
Several thigns had to be fixed before memory training would stop failing:

* **Synthetic SPD in CBFS:** I had to extract and bundle the 512-byte Hynix DDR4 SPD (`HMA851S6AFR6N-UH`) into CBFS and point `MemorySpdPtr00` and `MemorySpdPtr10` to it.

* **VREF & Interleaving:** Page 4 of the schematic confirmed the DQ pins are **non-interleaved** (`DqPinsInterleaved = 0`). Page 19 showed a trace routing trick: `DDR1_VREF_DQ` is repurposed to drive `VREF_CA` for Channel B, which required setting `CaVrefConfig = 2`.

* **RCOMP Values:** Setting `RcompResistor` (`{ 200, 81, 100 }`) and `RcompTarget` (`{ 100, 40, 20, 20, 26 }`) to match the board's termination resistors.

* **Untangling Byte Swaps:** To simplify PCB layout, Pegatron swapped DQS byte lanes on both channels (labeled `20161101 SWAP` on schematic pages 16 and 17). Tracing every lane from the CPU ballout to the DRAM packages gave me the exact `DqsMapCpu2DramCh0` (`{ 1, 0, 3, 2, 5, 4, 6, 7 }`), `DqsMapCpu2DramCh1` (`{ 2, 3, 1, 0, 6, 4, 5, 7 }`), and `DqByteMap` arrays.

Once those arrays matched the copper on the board, FSP-M trained both channels and handed off to `ramstage`.

```
[SPEW ]  FspMemoryInit, status=0x00000000
[DEBUG]  2 DIMMs found
[DEBUG]  SMM Memory Map
[DEBUG]  SMRAM       : 0x7b000000 0x800000
[DEBUG]   Subregion 0: 0x7b000000 0x200000
[DEBUG]   Subregion 2: 0x7b200000 0x200000
[DEBUG]   Subregion 3: 0x7b400000 0x400000
[DEBUG]  top_of_ram = 0x7b000000
[DEBUG]  Normal boot
[DEBUG]  Starting cbfs_boot_device
[INFO ]  CBFS: Found 'fallback/postcar' @0x11f040 size 0x5c84 in mcache @0xfef05078
[DEBUG]  Loading module at 0x7abcd000 with entry 0x7abcd031. filesize: 0x58c8 memsize: 0xbc18
[DEBUG]  Processing 223 relocs. Offset value of 0x78bcd000
[DEBUG]  BS: romstage times (exec / console): total (unknown) / 302 ms
```

## 4. Ramstage & FSP-S: Getting Linux running

With RAM working, `ramstage` was about wiring up the rest of the silicon without breaking what already worked:

* **Keeping Serial Alive:** In `devicetree.cb`, setting `PchSerialIoIndexUart0` to `PchSerialIoSkipInit` stops FSP-S from resetting the UART0 controller mid-boot.

* **PCIe, SATA & USB:** Using schematic pages 23 and 24, I enabled the three active PCIe root ports with their exact `ClkReq` numbers—M.2 SSD1 (RP5, `ClkReq1`), Intel 7265 WLAN (RP9, `ClkReq4`), and M.2 SSD2 (RP11, `ClkReq2`)—along with SATA ports 1 and 2 and the 10 USB 2.0 / 4 USB 3.0 ports.

* **GPIOs & CFR Menu:** I generated the base `gpio.h` from the stock firmware using `intelp2m`, then configured coreboot's CFR in `cfr.c` so I could toggle various hardware features in the Setup menu.

After configuring the PCIe root port for SATA, Linux was bootable under EDK2, but the UEFI menu was displayed upside down, and trackpad did not function.

## 5. IT8987E EC & ACPI

Now all that was left was polishing the features you want on a laptop, such as functioning lid switch, battery reporting, etc.

Decompiling the stock DSDT showed that the IT8987E communicates with the host via an H2RAM MMIO window at `0xFEFF0000`, rather than standard legacy EC I/O ports alone.

To add lid switch, battery reporting and AC adapter detection, I did the following:

1. Open the LPC generic decode windows (`gen1_dec`–`gen4_dec`) in `devicetree.cb` and an LPC MMIO window at `0xFEFF0000` in `mainboard.c`.

2. Probe the IT8987E SuperIO interface at `0x25e`/`0x25f` and program its SMFI logical device (`LDN 0x0f`) to map H2RAM to `0xFEFF0000`.

3. Route `GPP_E16` (`EXT_SCI#`) to `_GPE 0x50` via `gpe0_dw2 = GPP_E`, and port the stock EC mailbox methods (`RR_M`, `WR_M`, `RP_N`) and query handlers (`_Q81`, `_QA0`–`_QA5`) into `acpi/ec.asl` for working battery, AC, and lid events.

4. Define the Synaptics `SYNA7DB5` touchpad on I2C1 (`0x2c`) with its interrupt on `GPP_D13`. No other configuration was required to get touchpad working.

5. Pass the VBT to GOP to fix display being upside down.

## 6. Source

available on github: [virtfunc/sf314-52-coreboot](https://github.com/virtfunc/sf314-52-coreboot)

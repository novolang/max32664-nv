# Changelog

## 0.1.3 — 2026-11-30

### Changed

- `count24`, `word16` and `bootloader_page_size` read through `bytes.read_u24_be` and `bytes.read_u16_be` in place of shifting and or-ing the bytes; `count24` and `word16` keep their public names and signatures. No signature and no answer changed. The package needs novo 0.26.7 or later, whose readers over a `DevBytes` link smaller than the shifts: the image of `examples/hr_reader.nv`, flash total, before and after, is 17,060 and 17,044 bytes on nrf52840-dk, 18,524 and 18,508 on nrf54lm20-dk and 9,828 and 9,828 on nrf52-qemu.

## 0.1.2 — 2026-11-29

The package asks for devices-nv ^0.4.1, which holds the interrupt-level read that the package wrote for itself.

### Changed

- `mfio_level_of` reads the line with `dev_bus.wiring_irq_level`.  No signature and no answer changed.
- `count24` and `word16` keep their bodies: `bytes.read_u24_be` and `bytes.read_u16_be` over a `DevBytes` make the image of `examples/hr_reader.nv` 116 bytes larger on nrf52840-dk and on nrf54lm20-dk and 12 larger on nrf52-qemu than the two helpers do.  `Max32664Port` has no `read_regs` and `write_reg`, so `RegPort` does not apply.
- Image size of `examples/hr_reader.nv`, flash total, before and after: 17,060 bytes on nrf52840-dk, 18,524 on nrf54lm20-dk and 9,828 on nrf52-qemu, equal in each.

## 0.1.1 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.3), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed; the suite passes without an edit.

The device program builds for the boards its README names, flash nrf52840-dk 17,480 B before and 17,484 B after; nrf54lm20-dk 18,960 B before and 18,964 B after; nrf52-qemu 10,096 B before and 10,100 B after.

## 0.1.0

The first release: a driver for the MAX32664 biometric sensor hub of Maxim
(Analog Devices), the A variant (MaximFast firmware, MAX30101 sensor), on an I2C
bus.

- `Max32664`, the type a board's device table builds from the board's I2C bus,
  timer and GPIO handles, the wiring (RSTN is `en`, MFIO is `irq`) and a
  `Max32664Config`, implementing devices-nv's `HeartRate` and `Identifiable`.
  `Max32664Port` is the trait a test or a program implements to run the module's
  functions over its own bus.
- The command protocol of the User Guide (UG6806 Rev 0): the family and index
  frame, the status byte of Table 4 as its own value, the 2 ms and 45 ms waits, a
  retry of a busy hub, and a check of the count of bytes the bus returned.
- The RSTN and MFIO sequences into application and bootloader mode, with MFIO
  released as the interrupt in application mode, and a poll of the mode read for
  up to 1.7 s while the firmware initialises.
- The sensor hub status bits, the device mode, the sensor hub, algorithm and
  bootloader versions, the bootloader page size and the microcontroller type.
- The output mode and FIFO threshold, the MAX30101 and automatic gain control
  and algorithm enables, MAX30101 register reads and writes, and the start and
  stop of sampling in the order of the guide's trace.
- The output FIFO of the A variant: the four LED counts and the report (heart
  rate in 0.1 bpm, confidence, SpO2 in 0.1 per cent, state), the extended report
  of the 10.x firmware, one sample per transaction, decoded against the guide's
  trace, and `HeartRate`'s drain with time stamps.
- The device program `examples/hr_reader.nv`, a heart rate and SpO2 reader.
  Built for the nRF52840-DK it is 21,192 B of flash and for the nRF54LM20-DK
  22,576 B; before the Nordic buses landed, with the reading path left out, it
  was 13,872 B and 15,088 B.

### Known

- Hardware verification: NOT VERIFIED. No board on the bench carries the hub.
  The nRF52840 DK drives I2C with TWIM0 and the nRF54LM20 DK with TWIM22, so
  the device program's images carry the reading path; a reply from the hub over
  either bus is NOT VERIFIED.
- The B, C and D variants are NOT IMPLEMENTED; `config_ok` refuses them. Their
  names and algorithms are from the titles of Analog Devices' application notes,
  which could not be fetched.
- Not implemented: flashing the application through the bootloader, the
  algorithm tuning commands (families 0x50 and 0x51), the sample counter output
  modes, the external accelerometer, the other sensors' commands, the register
  dump, the sleep modes and the async forms.
- The extended report layout is from SparkFun's library and is not in User Guide
  Rev 0; the order of the LED fields against the MAX30101's slots and the read of
  a single sample from the A firmware's FIFO are NOT VERIFIED on a part.
- `devices-nv` is the registry range `^0.3.3`, the first release with the
  `HeartRate` trait. `embedded-hal-nv` is the registry range `^0.3.2`.
- The `[tier]` of the manifest is `embedded`, the strictest, so the module also
  checks at `rt` and `system`.

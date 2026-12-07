# TWRP 3.7.1 (twrp-12.1) for Samsung Galaxy A6+ SM-A605G (a6plte)

- Base: stock A605GDXU9CWH5 recovery (Android 10, 32-bit userspace, msm8953/SDM450).
- Kernel: prebuilt stock recovery kernel 3.18.124 (`prebuilt/Image.gz-dtb`, Image.gz with appended DTBs).
- Boot image: header v0, base 0x80000000, page 2048, kernel 0x8000, ramdisk 0x2000000, tags 0x1e00000,
  `SEANDROIDENFORCE` footer added by the workflow.
- Build: Actions > "Build TWRP a6plte (SM-A605G)" > Run workflow. Images are published to the `builds` branch.

Notes
- The phone must show KG STATUS other than "Checking"/"Prenormal" and OEM unlock enabled, or Odin refuses custom binaries.
- Encrypted /data (stock Samsung encryption) can't be decrypted; format data to use internal storage.
- Recovery partition size still to be confirmed from the PIT (BOARD_RECOVERYIMAGE_PARTITION_SIZE).

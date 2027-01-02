# Remora flasher

Static ESP Web Tools page for the Waveshare ESP32-S3-Touch-AMOLED-2.06 watch. MIT. No secrets.

The watch project, formerly called Keithpod, is now **Remora**, from Symbia Labs. This repository was `Daddymean/keithpod-flasher`. GitHub redirects the old repository URL.

Served as GitHub Pages at `https://daddymean.github.io/remora-flasher/`. The previous Pages address no longer works.

Firmware v0.5.0 in `remora-waveshare_amoled206-factory.bin` shows Remora on the watch, advertises the Bluetooth name `Remora`, and uses the `Remora-setup` Wi-Fi network. Clips go to the Remora Companion Android app over Bluetooth LE (LE Secure Connections pairing with a 6-digit code on the watch; records stay AES-encrypted with the device secret and are deleted on the watch only after the phone confirms their SHA-256). The phone sets the clock, so Wi-Fi stays off by default. The AMOLED sleeps after 8 s and wakes on wrist raise, touch, or PWR.

The previous image, `keithpod-waveshare_amoled206-factory.bin`, is kept unchanged.

## Flash

The web flasher has no backup feature. Back up the watch from a computer before installing.

1. Back up NVS (settings, device secret, and pairing). Connect the watch by USB-C and run:

   ```
   python -m esptool --chip esp32s3 read_flash 0x9000 0x5000 remora-nvs-backup.bin
   ```

   The file should be 20,480 bytes. Keep it. Reading flash does not erase it.
2. Wait for the fixed web flasher before using it. Check that the live [manifest](https://daddymean.github.io/remora-flasher/manifest.json) lists two parts, at offsets `0` and `57344` (`0xE000`). The previous web flasher wrote the single merged image and erased NVS even if you chose not to erase. If the live manifest still lists only the merged image, do not use the web flasher. Once the two parts are live, open the flasher page in desktop Chrome or Edge.
3. Click **Connect**, pick the watch's port, then **Install**. If no port appears, hold **BOOT**, tap **PWR**, release **BOOT**, then Connect again.
4. Leave **Erase device** unchecked to preserve NVS. The two manifest parts skip the NVS partition from `0x9000` to `0xDFFF`. Do not write either merged factory image directly at offset `0` to an existing watch. Erasing forgets the device secret and the paired phone, and clips already on the card or the phone can no longer be decrypted.
5. Pair in Remora Companion: tap **Pair watch** and enter the 6-digit code on the watch. The app selects the watch by Bluetooth service UUID, so it still pairs with a watch that advertises `Keithpod`.

Rebuild the binary from `firmware/keithpod`:

```
pio run -e waveshare_amoled206
```

The PlatformIO post-script writes `remora-waveshare_amoled206-factory.bin` and refreshes the version in `manifest.json`. If it rewrites the manifest paths to the merged image, restore the split parts before publishing. Regenerate both parts from the new merged image:

```
head -c 36864 remora-waveshare_amoled206-factory.bin > remora-waveshare_amoled206-part1-0x0000.bin
tail -c +57345 remora-waveshare_amoled206-factory.bin > remora-waveshare_amoled206-part2-0xE000.bin
sha256sum keithpod-waveshare_amoled206-factory.bin remora-waveshare_amoled206-factory.bin remora-waveshare_amoled206-part1-0x0000.bin remora-waveshare_amoled206-part2-0xE000.bin > SHA256SUMS
```

Never commit `include/secrets.h` or any real Wi-Fi password, server URL, or device secret.

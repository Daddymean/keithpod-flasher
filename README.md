# Remora flasher

Static ESP Web Tools page for the Waveshare ESP32-S3-Touch-AMOLED-2.06 watch. MIT. No secrets.

The watch project, formerly called Keithpod, is now **Remora**, from Symbia Labs. This repository was `Daddymean/keithpod-flasher`. GitHub redirects the old repository URL.

Served as GitHub Pages. After the repository rename, the page is `https://daddymean.github.io/remora-flasher/`. GitHub redirects the previous address `https://daddymean.github.io/keithpod-flasher/` after a repository rename.

Firmware v0.5.0 in `remora-waveshare_amoled206-factory.bin` shows Remora on the watch, advertises the Bluetooth name `Remora`, and uses the `Remora-setup` Wi-Fi network. Clips go to the Remora Companion Android app over Bluetooth LE (LE Secure Connections pairing with a 6-digit code on the watch; records stay AES-encrypted with the device secret and are deleted on the watch only after the phone confirms their SHA-256). The phone sets the clock, so Wi-Fi stays off by default. The AMOLED sleeps after 8 s and wakes on wrist raise, touch, or PWR.

The previous image, `keithpod-waveshare_amoled206-factory.bin`, is kept unchanged.

## Flash

The web flasher has no backup feature. Back up the watch from a computer before installing.

1. Back up NVS (settings, device secret, and pairing). Connect the watch by USB-C and run:

   ```
   python -m esptool --chip esp32s3 read_flash 0x9000 0x5000 remora-nvs-backup.bin
   ```

   The file should be 20,480 bytes. Keep it. Reading flash does not erase it.
2. Open the flasher page in desktop Chrome or Edge.
3. Click **Connect**, pick the watch's port, then **Install**. If no port appears, hold **BOOT**, tap **PWR**, release **BOOT**, then Connect again.
4. When updating a watch that is already set up, choose **not** to erase. Erasing forgets the device secret and the paired phone, and clips already on the card or the phone can no longer be decrypted.
5. Pair in Remora Companion: tap **Pair watch** and enter the 6-digit code on the watch. The app selects the watch by Bluetooth service UUID, so it still pairs with a watch that advertises `Keithpod`.

Rebuild the binary from `firmware/keithpod`:

```
pio run -e waveshare_amoled206
```

The PlatformIO post-script writes `remora-waveshare_amoled206-factory.bin` and refreshes the version in `manifest.json`. Never commit `include/secrets.h` or any real Wi-Fi password, server URL, or device secret.

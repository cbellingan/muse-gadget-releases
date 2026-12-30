# Muse Gadget OTA Releases (`waveshare_s3_216`)

Public release artifact repository for signed Wi-Fi OTA firmware binaries and manifests targeting the **Waveshare ESP32-S3-Touch-AMOLED-2.16** (`s3-216`) Muse Gadget.

- **Artifacts only:** This repository hosts clean-source signed `.bin` images and signed `manifest.json` files under GitHub Releases. Source code, private keys, and personal device assets are never stored here.
- **Identity & Privacy:** Release binaries contain no baked personal avatars, no Wi-Fi credentials, and no SDK tokens. Per-device pairing (NVS) and custom runtime pose images (LittleFS `/files/poses/`) are preserved across OTA updates.
- **Upstream Attribution:** Built from the Apache-2.0 licensed [`meta/muse-gadget-sdk`](https://github.com/meta/muse-gadget-sdk) with custom runtime sensor, UI, connectivity, and OTA extensions. See [LICENSE](LICENSE).

## Public Verification Keys

All official OTA releases are verified with two independent layers:
1. **Ed25519 Manifest Signature** — verified before any flash write begins.
2. **ESP-IDF RSA-3072-PSS App Signature** — verified by `esp_ota_end()` before switching boot slots.

| Role | Key ID | Algorithm | Public Key File | SPKI SHA-256 Fingerprint |
|---|---|---|---|---|
| Manifest signing | `k1` | Ed25519 | [`keys/ota_manifest_ed25519_k1.pub.pem`](keys/ota_manifest_ed25519_k1.pub.pem) | `2ae39323e43e0198023ee90fb7d2ec1ce1cf9b79d0b55afdcf3db632180bf291` |
| App binary signing | `rsa1` | RSA-3072-PSS (ESP-IDF SBv2) | [`keys/ota_app_rsa3072_rsa1.pub.pem`](keys/ota_app_rsa3072_rsa1.pub.pem) | `81c91190b83e8940cece1bf022bad18fc0afda848cfc059dfd9ac1a674337671` |

- Raw Ed25519 `k1` public key (hex): `9678b7fa51ac723029261d03d77139352304554f9de88aab0004a55f95218285`

## Release Asset Layout

Each GitHub Release tag (`vX.Y.Z`) publishes:
- `muse-gadget-s3-216-vX.Y.Z.bin` — signed ESP32-S3 firmware image (clean-source, no baked personal avatar)
- `manifest.json` — release metadata (`version`, `release_seq`, `board_id`, `device_model_id`, `sha256`, `size`, `min_bootloader_ver`, `channel`, `target_devices`, `key_id`, `changelog`)
- `manifest.json.sig` — Ed25519 signature over canonical `manifest.json`

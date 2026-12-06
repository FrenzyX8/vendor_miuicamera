# Leica Universal 5.0 (Beta 8.3) for Redmi Note 8 (ginkgo)

Unified device + vendor repository for Xiaomi Leica Camera 5.0 (`Beta 8.3`), adapted for Redmi Note 8 (`ginkgo`) on ArrowOS 13.1 / AOSP Android 13.

## Integration

1. Ensure Git LFS is installed, then clone this repository into `vendor/xiaomi/miuicamera` (branch `5.0-leica-ginkgo`):

   ```bash
   git lfs install
   git clone https://codeberg.org/hirokixd/vendor_xiaomi_miuicamera.git -b 5.0-leica-ginkgo vendor/xiaomi/miuicamera
   ```

2. Inherit `config.mk` in `device/xiaomi/ginkgo/device.mk`:

   ```makefile
   # Camera
   $(call inherit-product, vendor/xiaomi/miuicamera/config.mk)
   ```

3. Include `BoardConfig.mk` in `device/xiaomi/ginkgo/BoardConfig.mk`:

   ```makefile
   # Camera
   -include vendor/xiaomi/miuicamera/BoardConfig.mk
   ```

## Included Components

- **Apps & RRO**: `MiuiCamera.apk`, `MiuiExtraPhoto.apk`, `MiuiCameraOverlayGinkgo`
- **Native / JNI / Shim**: `libgui_shim_miuicamera`, `libcamera_algoup_jni.xiaomi.so`, `libcamera_jpegutil_jni.xiaomi.so`, `libcamera_mianode_jni.xiaomi.so`, gallery/bokeh/refocus/SNPE libraries, LUT PNGs & Leica fonts
- **Configs & Sepolicy**: `ginkgo.xml` device features, privapp permissions, hidden API allowlist, `system.prop`, private & vendor sepolicy

## Based on

- ItzDFPlayer

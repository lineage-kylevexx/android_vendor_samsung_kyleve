# Proprietary blobs for Samsung GT-S7390 (kylevess)

LineageOS 16.0 vendor tree for `kylevess`, installed to
`vendor/samsung/kylevess` and mapped as `vendor/samsung/kylevess` in the
device tree. This is a non-Treble device, so `$(TARGET_COPY_OUT_VENDOR)`
resolves to `/system/vendor`.

## Blob provenance

Most files are taken from the stock GT-S7390 system dump:

  * S7390XXUANI1 (Android 4.1.2, JZO54K):
    * all blobs under `proprietary/vendor/` except the nine listed below
    * `proprietary/etc/asound.conf`, `proprietary/etc/gps.conf`
    * `proprietary/usr/lib/alsa-lib/*`, `proprietary/usr/share/alsa/*`

Nine blobs differ between stock and the kylevess LineageOS 11 (Android 4.4.4)
system, and the LOS11 versions are used here (matching the upstream kylevess
cm-11.0 vendor baseline):

  * `lib/libBrcmOMX_Component.so`
  * `lib/libFraunhoferAAC.so`
  * `lib/libat.so`
  * `lib/libbrcm_ril.so`
  * `lib/libcontrolcsc.so`
  * `lib/libkeystore_client.so`
  * `lib/libvcdecoder_jni.so`
  * `lib/hw/audio.primary.hawaii.so`
  * `lib/egl/libGLES_hawaii.so`

Files present in stock but not installed from the vendor tree:

  * `bin/rild`, `lib/libril.so` (built from `hardware/ril` and
    `hardware/samsung`)
  * `bin/macloader` (built from `hardware/samsung/macloader`)
  * `lib/libstagefrighthw.so` (built from the device tree)
  * `lib/hw/lights.hawaii.so` (built from the device tree `liblights/`)
  * `etc/wifi/wpa_supplicant.conf` (installed by the `wpa_supplicant.conf`
    package)
  * `usr/keylayout/*.kl` (installed from
    `device/samsung/kylevess/keylayouts/`)

Additional stock files needed by the vendor libraries or the platform:

  * `lib/libstlport.so`
  * `lib/libbrcmwmadec.so`, `lib/libexifa.so`,
    `lib/libSoundAlive_VSP_ver312a.so`, `lib/libvtqinit.so`
  * `usr/idc/sec_touchscreen.idc`,
    `usr/idc/Vendor_0001_Product_0001_Version_0100.idc`
  * `usr/keychars/bcm_keypad_v2.kcm`

Post-processing applied to the vendor files:

  * `lib/libBrcmOMX_Core.so`: OMX component directory `/system/lib` ->
    `/vendor/lib`
  * `etc/gps/glconfig.xml`: glgps state moved to `/data/gps/`, certificate
    path `/system/vendor/etc/gps/gps.cer`

The vendor makefile (`kylevess-vendor.mk`) is generated from
`device/samsung/kylevess/proprietary-files.txt` by
`device/samsung/kylevess/setup-makefiles.sh`.

### Other resources

  - Device tree: `android_device_samsung_kylevess`
  - Kernel: `android_kernel_samsung_kylevexx` (kylevexx `cm-13.0` base,
    `lineage-16.0` branch)
  - Upstream kylevess vendor baseline: SiniTurk `android_vendor_samsung_kyleve`
    (`cm-11.0`)

### Credits (sort by alphabetical order)

  - Pawitp
  - SiniTurk
  - The CyanogenMod Team
  - The LineageOS Team
  - Zim555

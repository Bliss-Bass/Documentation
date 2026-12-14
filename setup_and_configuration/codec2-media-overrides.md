---
label: Codec2 and media overrides
icon: video
---

# Codec2 and media overrides (Bass: Lineout)

How Bass picks video decoders, what the boot defaults are, and which GRUB /
runtime knobs change them. Applies to **Bass: Lineout** (`vendor/ax86-lite`) on
`x86_64_tablet`.

| | |
|---|---|
| **Product** | Bass: Lineout |
| **Init** | `device/generic/x86_64_tablet/init.sh` (`init_hal_media`) |
| **Vendor notes** | `vendor/ax86-lite/OVERRIDES.md`, `tools/codec2-smoke/PROPS.md` |
| **Smoke** | `vendor/ax86-lite/tools/codec2-smoke/` |

Related GRUB / HWC / gralloc flags: [Configuration through Command Line Parameters](Configuration-through-Command-Line-Parameters.md).

---

## Stack overview

Bass runs two Codec2 HALs side by side on Intel iGPU (`i915` / `xe`):

| Store | Process / service | Role |
|-------|-------------------|------|
| `IComponentStore/default` | `android.hardware.media.c2-service.intel` (`hardware-intel-media-c2-hal`) | Celadon MediaSDK / oneVPL (`c2.intel.*`) |
| `IComponentStore/ffmpeg` | `android.hardware.media.c2-ffmpeg-service` (`android-hardware-media-c2-hal`) | stagefright-plugins ffmpeg Codec2 (`c2.ffmpeg.*`) |
| `IComponentStore/software` | AOSP swcodec | `c2.android.*` fallback |

MediaCodec picks by **rank** (lower wins), then by what each store advertises.
Intel traits default to rank **0** unless XML overrides them. Include order in
`media_codecs.xml` alone does **not** change preference.

On non-Intel GPUs (AMD, virtio, ...) Intel C2 stays disabled unless forced;
ffmpeg Codec2 remains the vendor path.

---

## Automatic selection at boot

`init_hal_media` runs after the GPU is known. Cmdline values always win when set.

### Gralloc / HWC (Intel default)

| GPU | Default `GRALLOC` | Default `HWC` |
|-----|-------------------|---------------|
| `i915` / `xe` | `minigbm_gbm_mesa` | `drm_minigbm_celadon` |

Override with `GRALLOC=` / `HWC=` on the kernel line.

### ffmpeg Codec2 pixel format (`debug.ffmpeg-codec2.pixel_format`)

| Condition | Value |
|-----------|--------|
| Cmdline `FFMPEG_CODEC2_PIXEL_FORMAT=` | That value |
| Intel `i915` / `xe` | `RGBX_8888` (VPP; avoids iHD tiled-into-linear scramble on `YUV_420`) |
| AMD + minigbm / minigbm_gbm_mesa | `YUV_420` |
| virtio / nouveau / radeon | `RGBX_8888` |
| Other | `RGB_565` |

### ffmpeg encoder (`debug.ffmpeg-codec2.encoder`)

| Condition | Value |
|-----------|--------|
| `FFMPEG_CODEC2_ENCODER=vaapi\|software` | That value |
| `FFMPEG_HWACCEL_DISABLE=1` | `software` |
| `i915` / `xe` / `amdgpu` and vainfo has H264 **Enc** | `vaapi` |
| Else | `software` |

### ffmpeg hwcodecs (`debug.ffmpeg-codec2.hwcodecs`)

Tokens match ffmpeg-codec2: `H264`, `HEVC`, `VP80`, `VP90`, `AV10`.

| Condition | Value |
|-----------|--------|
| `FFMPEG_CODEC2_HWCODECS=` | That comma list |
| `FFMPEG_HWACCEL_DISABLE=1` | empty (no VAAPI codecs advertised) |
| `i915` / `xe` / `amdgpu` | Built from vainfo **VLD** profiles |
| Else | unset |

Example Skylake (no VP9/AV1 in vainfo): `H264,HEVC,VP80`.
Example Jasper Lake with VP9 decode: may include `VP90` but not `AV10`.

### Intel MediaSDK modifiers (i915 / xe only)

| Prop | Boot default | Cmdline override |
|------|--------------|------------------|
| `debug.minigbm.hwcodec_modifier` | `y_tiled` | `MINIGBM_HWCODEC_MODIFIER=` |
| `debug.mediasdk.drm_modifier` | `from_gralloc` | `MEDIASDK_DRM_MODIFIER=` |

`y_tiled` + `from_gralloc` is the scramble-safe pair: minigbm publishes Y_TILED
meta on the R8-spoofed NV12 BO; MediaSDK imports that modifier for VA DRM_PRIME.

### Intel C2 start policy

| Condition | Behavior |
|-----------|----------|
| `INTEL_C2=0` | Never start Intel C2 |
| `INTEL_C2=1` | Always start (even off Intel GPU) |
| Default on `i915` / `xe` | Start `hardware-intel-media-c2-hal` |
| Default elsewhere | Leave disabled |

Before start on Intel, init **filters** `/vendor/etc/mfx_c2_store.conf` to
codecs that have a matching vainfo entrypoint, and bind-mounts the result from
`/dev/mfx_c2_store.filtered.conf`. Unsupported lines (for example
`c2.intel.vp9.decoder` / `c2.intel.av1.decoder` on Skylake) are dropped so
MediaCodec falls through to `c2.ffmpeg.*`.

| Component | Kept when vainfo has |
|-----------|----------------------|
| `c2.intel.avc.decoder` | H264 VLD |
| `c2.intel.avc.encoder` | H264 Enc |
| `c2.intel.hevc.decoder` | HEVC VLD |
| `c2.intel.hevc.encoder` | HEVC Enc |
| `c2.intel.vp9.decoder` | VP9 VLD |
| `c2.intel.vp9.encoder` | VP9 Enc |
| `c2.intel.av1.decoder` | AV1 VLD |
| `c2.intel.mp2.decoder` | MPEG2 VLD |

### Codec ranks (`media_codecs.xml`)

Default image (Intel-first):

| Family | Rank |
|--------|------|
| `c2.intel.*` | `256` |
| `c2.ffmpeg.*` | `272` |

With `PREFER_FFMPEG=1` (bind of `media_codecs_prefer_ffmpeg.xml`):

| Family | Rank |
|--------|------|
| `c2.ffmpeg.*` | `100` |
| `c2.intel.*` | `512` |

`ro.vendor.media.prefer_ffmpeg=1` is set when the prefer bind succeeds.

---

## Kernel command-line flags

Append to the GRUB / Boot Config kernel line.

### Decoder preference and Intel HAL

| Flag | Effect |
|------|--------|
| `PREFER_FFMPEG=1` | Bind-mount prefer XML (ffmpeg ranks ahead of Intel). Intel HAL still starts unless `INTEL_C2=0`. |
| `INTEL_C2=0` | Do not start Intel MediaSDK C2 |
| `INTEL_C2=1` | Force-start Intel C2 even off i915/xe |

### ffmpeg Codec2

| Flag | Sets | Notes |
|------|------|-------|
| `FFMPEG_CODEC2_PIXEL_FORMAT=` | `debug.ffmpeg-codec2.pixel_format` | e.g. `RGBX_8888`, `YUV_420`, `RGB_565` |
| `FFMPEG_CODEC2_ENCODER=` | `debug.ffmpeg-codec2.encoder` | `vaapi` or `software` |
| `FFMPEG_CODEC2_HWCODECS=` | `debug.ffmpeg-codec2.hwcodecs` | e.g. `H264,HEVC,VP90` |
| `FFMPEG_CODEC2_DRM=0\|1` | `debug.ffmpeg-codec2.hwaccel.drm` | DRM-prime path; product default follows init |
| `FFMPEG_HWACCEL_DISABLE=1` | `media.sf.hwaccel=0`, encoder software, empty hwcodecs | Soft decode path |
| `FFMPEG_CODEC_LOG=1` | `debug.ffmpeg.loglevel=verbose` | Verbose ffmpeg logs |
| `FFMPEG_CODEC2_DEINTERLACE=` | `debug.ffmpeg-codec2.deinterlace` | `auto`, `software`, `none` |
| `FFMPEG_CODEC2_DEINTERLACE_VAAPI=` | `debug.ffmpeg-codec2.deinterlace.vaapi` | `default`, `bob`, `weave`, ... |

### Intel / minigbm video buffers

| Flag | Sets | Values |
|------|------|--------|
| `MINIGBM_HWCODEC_MODIFIER=` | `debug.minigbm.hwcodec_modifier` | `linear`, `y_tiled`, `4_tiled`, `auto` |
| `MEDIASDK_DRM_MODIFIER=` | `debug.mediasdk.drm_modifier` | `from_gralloc`, `linear`, `y_tiled`, `4_tiled` |

### Legacy BlissOS flags (ignored or unused on Lineout)

These appear in older docs and may still parse on classic BlissOS trees. Bass:
Lineout does **not** use them for the current Codec2 path:

- `CODEC2_LEVEL`
- `FFMPEG_OMX_CODEC` (OMX ffmpeg not shipped)
- `FFMPEG_CODEC2_PREFER` (use `PREFER_FFMPEG=1` instead)
- `OMX_NO_YUV420`

---

## Runtime properties (`setprop`)

Useful for live matrix tests without reboot. Prefer a new MediaCodec session
(force-stop the player) after changes. Bounce the HAL when noted.

### minigbm

| Prop | Values | Default (Intel) | Restart |
|------|--------|-----------------|---------|
| `debug.minigbm.hwcodec_modifier` | `linear`, `y_tiled`, `4_tiled`, `auto` | `y_tiled` | Kill minigbm allocator + Intel C2 |

### MediaSDK Intel C2

| Prop | Values | Default (Intel) | Restart |
|------|--------|-----------------|---------|
| `debug.mediasdk.drm_modifier` | `from_gralloc`, `linear`, `y_tiled`, `4_tiled` | `from_gralloc` | Read per surface; bounce Intel C2 after minigbm change |

### ffmpeg Codec2

| Prop | Values | Notes |
|------|--------|-------|
| `debug.ffmpeg-codec2.pixel_format` | `RGBX_8888`, `YUV_420`, `YUV_420_P010`, `BGRA_8888`, `RGB_565`, ... | Next decode session |
| `debug.ffmpeg-codec2.hwaccel.drm` | `0` / `1` | DRM-prime vs VPP-ish |
| `debug.ffmpeg-codec2.encoder` | `software` / `vaapi` | Encode only |
| `debug.ffmpeg-codec2.hwcodecs` | `H264,HEVC,VP80,VP90,AV10` | Which codecs use VAAPI |
| `debug.ffmpeg-codec2.rank.video` | uint | HAL trait rank (XML ranks usually dominate) |
| `debug.ffmpeg-codec2.rank.audio` | uint | Audio trait rank |
| `media.sf.hwaccel` | `0` / `1` | Stagefright hwaccel gate |

Kill sticky ffmpeg state:

```sh
adb shell kill -9 $(pidof android.hardware.media.c2-ffmpeg-service)
adb shell start android-hardware-media-c2-hal
```

### Prefer-ffmpeg without reboot

Do **not** stop Intel C2. It owns `IComponentStore/default`; without it
MediaCodecList can stall and every clip returns `NO_COMPONENT`.

```sh
adb root
adb shell mount --bind /vendor/etc/media_codecs_prefer_ffmpeg.xml /vendor/etc/media_codecs.xml
adb shell 'kill -9 $(pidof media.swcodec mediaserver media.extractor)'
# test...
adb shell umount /vendor/etc/media_codecs.xml
adb shell 'kill -9 $(pidof media.swcodec mediaserver media.extractor)'
```

---

## Suggested prop matrix (scramble check)

| minigbm | mediasdk | Expect on Gen9+ Intel |
|---------|----------|------------------------|
| `y_tiled` | `from_gralloc` | **Boot default** - clean Glimpse / Firefox |
| `linear` | `from_gralloc` or `linear` | Scramble (iHD tiled write + LINEAR meta) |
| `linear` | `y_tiled` | Scramble (VA modifier ≠ BO) |
| `4_tiled` | `from_gralloc` / `4_tiled` | Probe Tile4; Mesa may fall back |

Automated sweep: `vendor/ax86-lite/tools/codec2-smoke/run-prop-matrix.sh`.

---

## Smoke testing

```sh
cd vendor/ax86-lite/tools/codec2-smoke
./va_codec2_checks.sh <serial>
./run-codec2-smoke.sh <serial> inventory
./run-codec2-smoke.sh <serial> matrix intel
./run-codec2-smoke.sh <serial> matrix ffmpeg
```

`matrix ffmpeg` keeps Intel C2 running, bind-mounts the prefer XML, refreshes
MediaCodecList, and force-stops Glimpse between clips. See
`tools/codec2-smoke/NOTES.md` for known device results (Skylake VP9/AV1 via
ffmpeg after store filter; Jasper Lake VP9 on Intel, AV1 via ffmpeg).

---

## Troubleshooting cheatsheet

| Symptom | Likely cause | What to check |
|---------|--------------|---------------|
| All clips `NO_COMPONENT` after prefer-ffmpeg | Intel C2 was stopped | `service list \| grep IComponentStore` needs `default` + `ffmpeg` |
| VP9/AV1 black on old Skylake / Gen9 | Intel advertised codecs vainfo lacks | Filtered `mfx_c2_store.conf`; expect `c2.ffmpeg.vp9` / `.av1` |
| Prefer-ffmpeg still picks Intel | Rank 0 Intel traits, old prefer XML | Need ranked prefer XML (device patch 0055+) |
| Green / striped ffmpeg video on Intel | `YUV_420` zero-copy scramble | `debug.ffmpeg-codec2.pixel_format=RGBX_8888` |
| Intel C2 crash-loop on Jasper Lake (no AVX) | `libmfx-gen` built with global `-mavx2` | oneVPL patches 0003/0004; rebuild ISO |
| AV1 `Invalid data` after VAAPI fail | ffmpeg tried VAAPI then soft-reinit | Ensure `hwcodecs` omits `AV10` when vainfo has no AV1 |

Verify ranks and ads:

```sh
adb shell dumpsys media.player | grep -A15 "Media type 'video/x-vnd.on2.vp9'"
adb shell dumpsys media.player | grep -A15 "Media type 'video/av01'"
adb shell getprop | grep -E 'ffmpeg-codec2|minigbm.hwcodec|mediasdk.drm|prefer_ffmpeg'
adb shell cat /vendor/etc/mfx_c2_store.conf
adb shell vainfo 2>&1 | grep VAProfile
```

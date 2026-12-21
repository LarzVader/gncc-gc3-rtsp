# GC3: vendor soft_ps day/night + working mic — findings and patches

Tested on a **GNCC GC3**, board `K301A0_V1.1`, SoC Anyka AK3918EV330, sensor
SmartSens **SC2331**, firmware built from the current tree. Two of your open
points in `docs/gc3-findings.md` are addressed: how the stock firmware does
day/night, and whether the mic works.

## 1. How stock does day/night (no LED peek)

The stock `anyka_ipc` never switches the IR LED off to sample ambient light. It
uses the ISP's "software photosensor" (`soft_ps`). Recovered by unpacking the
vendor binary (it is UPX-packed with a mangled header; dumped from memory) and
reading the `ir_switch` thread:

- Init once: `ak_vpss_set_soft_ps_param(0, &param)`.
- Every second: `ak_vpss_get_soft_ps_level(0, chan, &level)`, act on `level`.
- Debug reads `ak_vpss_get_ev()` and `ak_vpss_get_rgb_dis()` and logs
  `cur_ev=... cur_dis=...`.
- Backdoor: `/mnt/force_day.txt`, `/mnt/force_night.txt`.

The mechanism: under IR light the RGB dispersion is flat, real daylight restores
it, so the ISP distinguishes day from night **with the LED left on** — no dark
frame. That is exactly the ~5 s peek that trips motion detection.

### Recovered signatures (from `libplat_vpss.so`)

```c
int ak_vpss_set_soft_ps_param(int dev_id, const void *param12); /* dev<=1 */
int ak_vpss_get_soft_ps_level(int dev_id, int chan, int *level); /* chan<=1 */
/* both return 0 on success; level 0=day, non-zero=night */
```

### The 12 soft_ps parameters stock passes on the SC2331

```
{ 8249440, 2500376, 2000, 6000, 10, 10, 10, 2000, 1024, 0, 1024, 0 }
```
Stock logs these as `day_to_night_lum = 8249440, night_to_day_lum = 2500376,
awb_night_dis_max = 6000`. `set_soft_ps_param` validates several fields non-zero
(offsets 0,4,0xc,0x10,0x14,0x18,0x20…), consistent with a 12×int32 struct.

## 2. Oscillation and the fix

Feeding the level straight through flaps every ~5 s at dusk: going to night
turns the IR LED on, which changes what soft_ps measures, which flips it back.
`0018` adds two guards, both tunable from `ipcd.conf` (no rebuild to retune):

- `ir_softps_confirm` (default 6 polls ≈ 3 s): a run of confirmations before a
  switch.
- `ir_softps_hold_s` (default 60 s): a lock-out after a switch, so the LED's
  effect settles into the measurement before reacting again.

With `hold_s=60, confirm=6` the flapping is gone on the GC3. It is opt-in
(`ir_softps=1`); without it behaviour is unchanged, and on any SDK failure it
reverts to the LED-peek method automatically.

## 3. Mic works (`0019`)

With `audio_in_enable=1` the GC3 mic captures and the RTSP stream carries G.711
audio (confirmed in VLC). `0019` just flips the default on; still switchable at
runtime. Note the speaker path is separate and still fails on the GC3:
`ak_ao_open` returns `0x6000005`, so two-way talk is untested — mic-in is fine.

## Patches

- `0018-soft-ps-day-night.patch` — soft_ps detection + anti-oscillation + config.
- `0019-audio-on-by-default.patch` — mic on by default.

Both apply on top of `0001`–`0017` and pass `make syntax`; the build was made
with the `arm-anykav500-linux-uclibcgnueabi` toolchain against the stock vendor
libs and runs on real GC3 hardware.

## Notes / open

- `soft_ps` interaction with the night-mono chroma patch (`0010`, sets `uv_a=0`)
  was not isolated; with the guards above it behaves well regardless, but if the
  ISP measures chroma after that block, disabling `0010` under `ir_softps` might
  let the thresholds work even tighter. Untested.
- Nothing from the vendor binary or its libraries is included here — only the
  recovered constants, the two signatures, and own code.

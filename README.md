# kmod-lantiq-tdm-pcm

> **Note:** this module was written by an AI coding agent under the direction of the openDECTcell maintainers; only smaller
> parts have been reviewed by a human. It is provided without any warranty, is purely experimental and has been tested only on
> the hardware named below.

Linux kernel module that runs the Lantiq VR9 **TDM/PCM block** as a PCM
**slave** transport (bit clock and frame sync from the peer) and exposes
it as **`/dev/tdm-pcm0`** with the interface of `kmod-lantiq-ssc-pcm`
(`src/include/uapi/ssc_pcm.h`, uapi version 3, unchanged). Target:
OpenWrt 25.12.x, Linux 6.12, `lantiq/xrx200`; developed on the FRITZ!Box
7362 SL, whose DECT chip is the peer. Generic: nothing DECT-specific.
Without a device tree node it registers itself on `avm,fritz7362sl` and
`avm,fritz7490` or `avm,fritz7490-micron` (same block and pads; on the 7490 an FPGA drives
the bus clock once openDECTcell has configured it; run there with openDECTcell 2026-12-14).

Status (2026-11-01): receive and transmit work on the 7362 SL, frame
aligned to FSC, **loss-free during NAND reads** (ubihealthd) on either
CPU, and over 15 minutes with ubihealthd running .
Still lossy: a kernel console line printed at 115200 Bd can stall both
CPUs for one line (~6 ms). With the console log level at 4
(`system.@system[0].conloglevel`, set on the test box) only error-level
messages still reach the console.

## Interface
- `SSC_PCM_IOC_INFO` reports name `lantiq-tdm-pcm`, default `slots = 8`
  (16-bit slots), `frame_bytes = 16`.
- `CONFIG`: `slots` 1..16 (one TDM channel per 16-bit slot, time slots
  2k and 2k+1), `frames_per_block` (block ≤ 4096 bytes), `n_desc` 2..16
  (default 32 frames × 16 blocks = 64 ms, enough for a 30 ms reader
  blackout).
- `STEP` 1 clock gate, 2 pin mux, 3 framing, 4 engine; 0 undoes all.
- `read()`: whole blocks with the `ssc_pcm_block` header; frames start at
  bit 0 after FSC, bytes in wire order (MSB first).
- `write()`: whole frames, same order; the idle frame (`TX_IDLE`, zeros
  by default) when none are queued.
- `STATS`: `overruns` and `tx_underruns` both carry the **estimated
  number of lost frames** (the block has no overflow flag); `rx_irqs`,
  `polls` count engine runs.
- `REGS`: CFG, STAT, RX_STAT, TX_STAT, CH_EN, CH_MODE, FREQ, RX_IEN.

## Module parameters
`pcm_cfg` (default 0x0101: two-frame buffers, offsets 1/1), `use_irq`
(0: per-CPU timers only), `poll_us` (100), `poll_all_cpus` (1),
`poll_fast_us` (0; with `use_irq`, the other CPUs' timer period),
`tx_lead` (1), `tx_open_drain` (0), `dcl_code` (0 = detect), `rx_depth`
(0 = from the buffer mode), `align_start` (0; see below), `realign_us`
(300), `align_trace` (0), `keep_running` (0; see below). The interrupt
mode needs `pcm_cfg=0x4101` (one-frame buffer) and is not loss-free under
NAND reads.

## Channel alignment at start (`align_start`)
The block starts when CFG and CH_EN are written, with no regard to FSC.
Landing inside a frame starts the channels whose time slots are still to
come one frame earlier than the rest, and with two-word buffers that stays
for the run, both ways. **Observed on the 7490** (2026-12-14, 15 slots, an
FPGA register channel spread over words 0-2): in 3 of 24 starts a word of
the frame was one frame off its neighbours, at changing channel borders.
The 7362 SL's measurement above (whole frames 0xFF/0x00) could not show it.
A late read does the same at run time: when the two-word buffers overflow,
channels already read keep a word their still full neighbours drop.

`align_start=1` (polling mode only) starts the timers first, then, under
the engine lock, enables the block, polls `RX_STAT` until channel 0 (the
first time slot) gets a word, drops one receive word from each channel
that had one before, and hands over to the engine at once, before anything
can overflow. With it, a read gap of `realign_us` (300 µs, above the
250 µs the buffers hold; 0: never) or a counted loss starts the channels
over the same way. The kernel log and debugfs `stats` report the channels
found (`rx_early`) and the restarts (`realigns`); `align_trace=1` records
the status registers through each start in debugfs `align_trace`. Off by
default: the 7362 SL runs as before.

**Observed on the 7490** (2026-12-14, receive only): 19 of 20 starts
aligned throughout; 60 s with `ubihealthd` running without a misaligned
frame (at `realign_us=200`, which restarted ~33 times a second needlessly,
hence 300). A restart can itself land a frame off (1 case); a check by
content belongs to the user of the frames (openDECTcell's `-A`).
**Transmit is not aligned**: `TX_STAT` reads 0xFFFFFFFF throughout on the
VR9 and shows nothing; `tx_early` stays 0.

## A bus that must not stop (`keep_running`)
Closing the device normally stops the engine (step 0). With
`keep_running=1` a running engine keeps running after the last close: it
sends the idle frame (`TX_IDLE`) in every frame and drops what it
receives. The next opener finds it at step 4 (`INFO.step`), with the
geometry it had (`INFO.slots`, `STATS.block_bytes`), and can read, write
and set the idle frame at once; blocks received while nobody had the
device open are dropped at the open. Step 0 or unloading the module
stops it. Off by default: the 7362 SL runs as before.

For the FRITZ!Box 7490, whose FPGA takes the box's WLAN coprocessor (the
WASP, booted by https://github.com/OKDaG/avm-wasp) down once the frames
stop: booted again it runs at best with 2.4 GHz, never with 5 GHz, until
the box reboots (*observed* 2026-12-16; openDECTcell
`docs/models/7490-DECT-analysis.md` §5b). The engine's timers keep
running with it (`poll_us`).

## debugfs (`/sys/kernel/debug/tdm-pcm/`)
`stats`, `pins` (pin registers, PMU gate), `peek` (one register),
`scope` (pad sampler; `tools/scope-decode.py`), `bench` (bus latency).

## Build
`tools/build.sh [sdk]` (an OpenWrt 25.12.6 lantiq-xrx200 SDK copy in
`build/`), or out of tree against the SDK's kernel.
Package `kmod-lantiq-tdm-pcm`, no autoload. Test tool:
`tools/tdm-pcm-test`. Hardware facts: `docs/hardware.md`; test card:
`docs/hardware-test.md`.

Licence: GPL-2.0-only (uapi header: GPL-2.0 WITH Linux-syscall-note, from
kmod-lantiq-ssc-pcm). No code from AVM's GPL drop.

## Provenance

The hardware facts in `docs/` come from public sources (data sheets, the kernel's own drivers, the vendor's published GPL
source drops) and from observing the hardware; where a fact comes from the clean-room record of the openDECTcell project it is
labelled `[CR ...]` or `A-nnnn`, see [opendectcell's clean-room-process.md](https://github.com/openDECTcell/opendectcell/blob/main/docs/clean-room-process.md).
No vendor firmware, binaries or kernel modules are in this repository.

A mechanical line comparison of the code against the kernel tree of the vendor's 7362 SL GPL drop (2026-11-08) found no copied code: at most a few percent of lines match anything, and those are generic kernel idioms; the register header matches none.

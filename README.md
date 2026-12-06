# veldr-encoder

Minimal static video encoder for Linux remote program windows in `veldr` (H.264 via NVENC / VA-API, VP8 via libvpx), built inside Docker from SHA-256-pinned FFmpeg, libvpx, libva, libdrm, and nv-codec-headers sources, linked statically except for the C library (shared, so that the machine's VA-API drivers can be loaded):

- `linux-amd64`, `linux-arm64`: glibc 2.28 and later (built on AlmaLinux 8).
- `linux-amd64-musl`, `linux-arm64-musl`: musl 1.2.5 and later (built on Alpine 3.22), with VA-API drivers from `/usr/lib/dri`. NVIDIA's driver does not run on musl, so these never encode with NVENC.

## Usage

```bash
encoder -w W -h H -kinds avc1,vp8 [-quality Q] [-device /dev/dri/renderDN]
```

It opens the first encoder that works for the kinds, in order: for `avc1` NVENC (on the NVIDIA GPUs `CUDA_VISIBLE_DEVICES` names), then VA-API on the render node `-device` names, else on the first render node that encodes H.264; for `vp8` libvpx on the CPU. It answers `ok <encoder> <coded width> <coded height>` (or `error <message>`), then reads frames from stdin (`[u32 flags][W×H×4 BGRX]`, flags 1 asks for a key frame) and writes each frame's packet to stdout (`[u32 size][u32 flags][data]`, flags 1 = key frame), little-endian, until stdin ends. An encoder of an earlier release ignores `-device`.

## Build

```bash
./build.sh                                          # all four platforms
FFMPEG_PLATFORMS="linux-amd64 linux-arm64-musl" ./build.sh
```

Release archives are written to `dist/release/veldr-encoder-<platform>.tar.gz` alongside `SHA256SUMS`.
See [licenses/README.md](licenses/README.md) for third-party component versions and licenses.

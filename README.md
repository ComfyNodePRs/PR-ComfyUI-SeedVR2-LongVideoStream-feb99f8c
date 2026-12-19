<div align="center">

# SeedVR2 Long Video Stream

[![简体中文](https://img.shields.io/badge/简体中文-README-blue)](README.zh-CN.md)

**Upscale long videos with SeedVR2 in ComfyUI — without keeping the whole video in memory.**

</div>

## What is this?

A single ComfyUI custom node for upscaling videos with SeedVR2. It processes the video in overlapping windows, saves each finished window to disk, then blends the overlaps into one smooth final MP4.

You can feed it either a native ComfyUI **VIDEO** (recommended for long clips) or a VHS-processed **IMAGE** frame batch. The node uses the SeedVR2 model and VAE you load with ComfyUI's normal loaders; it does not bundle model weights.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/zyd232/ComfyUI-SeedVR2-LongVideoStream.git
```

Restart ComfyUI. Search for **SeedVR2 Long Video Stream** in the node menu; it lives under `SeedVR2 / Long Video`.

**Requirements**

- A ComfyUI version that includes the native SeedVR2 nodes (developed and tested on 0.48.0).
- SeedVR2 model and VAE weights, loaded through `UNETLoader` and `VAELoader`.
- FFmpeg with `libx264` for the default encoder. The node looks for `SEEDVR2_FFMPEG`, then `PATH`, then the FFmpeg bundled with `imageio-ffmpeg`.
- Video Helper Suite (VHS) only if you want to use the IMAGE input route.

## Quick start

### Option A — native VIDEO (recommended for long videos)

1. Add `Load Video`, `UNETLoader` (choose a SeedVR2 model), `VAELoader` (choose the matching SeedVR2 VAE), and `SeedVR2 Long Video Stream`.
2. Connect them:

| From | To the node's input |
|---|---|
| `Load Video` → `VIDEO` | `video` |
| `UNETLoader` → `MODEL` | `model` |
| `VAELoader` → `VAE` | `vae` |

3. Keep `multiplier` at `2.0` for a 2× upscale and the other defaults, then press **Queue**.
4. The finished file is written to `ComfyUI/output/video/SeedVR2LongVideo_00001.mp4` (the number increases with each run).

The video is read from its file one window at a time. You do not need VHS for this route, and the original audio is carried over to the final MP4.

### Option B — VHS IMAGE frames

Connect a VHS Load Video node's `IMAGE` output to this node's `images` input. Optionally connect its `AUDIO` output to `audio`, and set `fps` on this node (IMAGE batches carry no frame-rate metadata).

This route accepts VHS frames, including frames already processed by VHS. Keep in mind that VHS has already loaded the whole batch into RAM before this node starts, so the VIDEO route is better for very long clips.

## Example workflow

[Open the native VIDEO example JSON](workflows/SeedVR2_LongVideo_Stream_VIDEO.json) and drag it onto the ComfyUI canvas (or load it from the Workflows menu). It shows the recommended long-video route with numbered nodes, notes, tested default settings, and a `PreviewAny` node that displays the result report. `images` and `audio` outputs are intentionally left unconnected.

The example stores the tested filenames (`man_in_the_rain.mp4`, `SeedVR\seedvr2_7b_sharp_int8_convrot.safetensors`, `seedvr2_ema_vae_fp16.safetensors`). If your files have different names, simply choose your video and matching SeedVR2 model/VAE from the dropdowns after loading.

## Outputs

| Output | Type | What you get |
|---|---|---|
| `video` | `VIDEO` | The finished MP4 as a native file-backed video. Always available; can go straight into compatible downstream nodes. |
| `images` | `IMAGE` | All finished frames as an RGB float32 tensor. Decoded only when you connect this output to a downstream node. |
| `audio` | `AUDIO` | Audio decoded from the final MP4. Decoded only when connected. Empty if there is no audio. |
| `video_path` | `STRING` | Full path of the final MP4. |
| `report` | `STRING` | Frame count, size, windows processed, elapsed time, encoder. |

If `images` or `audio` is not connected, it is left empty and costs no extra memory. See the long-video notes below before connecting `images`.

## Settings

| Setting | Default | What it means |
|---|---:|---|
| `multiplier` | 2.0 | Output scale: 2.0 doubles width and height. |
| `window_frames` | 49 | How many frames each outer pass handles (about 2 seconds at 24fps). Lower it if you run out of memory. Must be 4n+1, such as 17, 25, 33, 41 or 49. |
| `overlap_frames` | 8 | Neighboring passes share this many frames, which are blended for a smoother transition. Larger values cost more time; `0` turns blending off. Use a multiple of 4 and at most half of `window_frames`. |
| `seed` | 959948902156062 | Random seed. Keep it fixed to reproduce the same run. |
| `color_correction_method` | `wavelet` | Choose `wavelet`, `lab`, `adain`, or `none`. Try another if colors shift. |
| `inner_overlap` | 3 | Overlap between SeedVR2's own internal chunks. Higher values can improve temporal consistency but take longer; lower it if VRAM is tight. |
| `encoder` | `libx264` | `libx264` is the compatible CPU encoder; `h264_nvenc` uses NVIDIA hardware encoding. |
| `crf` | 16 | Quality setting for the encoded final video. Lower is higher quality and larger. |
| `fps` | 24.0 | Output frame rate for IMAGE input only. VIDEO input uses its own detected frame rate. |
| `filename_prefix` | `video/SeedVR2LongVideo` | Output name, relative to ComfyUI's `output` folder. |
| `tile_size`, `tile_overlap`, `temporal_size`, `temporal_overlap` | 512, 128, 64, 8 | VAE tiling controls. Normally leave these alone; lower them if VAE memory runs out. |

## Long videos and memory

**Reading the video is bounded by the window, not the clip length.** The node holds roughly the current window while SeedVR2 works on it, writes finished frames to temporary files, and frees the window before moving on. The final MP4 is assembled from those files without re-encoding the finished video. GPU memory still depends on the model, output resolution, and chunk sizes; `window_frames`, `inner_overlap`, and the VAE tile settings are the knobs to lower if VRAM runs out.

**Connecting `images` is different.** Standard ComfyUI IMAGE nodes expect the entire batch at once, so connecting `images` makes the plugin decode the whole finished video into RAM as float32. Downstream nodes may then make more copies. Raw size before those copies:

| Output size | One frame | 1 minute at 24fps |
|---|---:|---:|
| 1920×1080 | about 23.7 MiB | about 33 GiB |
| 2560×1440 | about 42.2 MiB | about 59 GiB |
| 3840×2160 | about 94.9 MiB | about 133 GiB |

**Suggestions**

- For long videos, save, play, mux, or transcode from the finished file or the `video` output. Leave `images`, `audio`, and nodes such as `GetVideoComponents` disconnected; otherwise they load the whole video or audio back into memory.
- Only connect `images` for short clips, or when you have plenty of RAM for the full tensor plus downstream copies.
- For per-frame effects on a long video, process it in smaller windows with a separate window reader, writing each processed window to disk. The `images` output is an all-at-once convenience output, not a streaming frame feed.
- The connected `audio` output is decoded as stereo 44.1kHz float32 PCM (about 1.2 GiB per hour). Leave it disconnected unless a downstream node needs audio samples.

## Good to know

- Output is H.264 MP4 with the input frame rate. VIDEO input keeps its original audio when compatible, otherwise the audio is converted to AAC in the MP4. IMAGE input adds audio only when you connect the optional `audio` input.
- Adjacent windows are blended with raised-cosine weights. This smooths transitions but cannot guarantee an invisible seam; check fast-motion shots. If you see ghosting around a transition, try a smaller `overlap_frames`, or a different `window_frames`/`seed`.
- Fixed seed is used for every window. Temporary working files live under `output/_seedvr2_longvideo_work/` and are cleaned automatically. There is no resume-after-failure support yet.
- Tested on Windows with ComfyUI 0.48.0, an RTX 4090 24GB, the 7B sharp int8 model and a 1280×720 → 2560×1440 three-window clip. Very long clips have not yet been stress-tested for peak RAM; the bounded behavior comes from processing one window at a time and writing it to disk.

## License

Released under the [GNU General Public License v3.0](LICENSE).

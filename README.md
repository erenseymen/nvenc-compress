# nvenc-compress

A Bash script that compresses a video to a maximum file size with NVIDIA NVENC
hardware encoding. Only the main video stream is re-encoded; audio, subtitles,
cover art and other streams are copied (or the audio is re-encoded with `-a`).

## Features
- Hits a size limit: the result is under the target and, by default, within 4% of it
- Picks the best working NVENC encoder (AV1, HEVC, H.264) by test-encoding on your GPU
- Multipass VBR with spatial/temporal AQ, preset p7 and GPU decoding
- Built-in progress bar with percentage, fps, speed and ETA (no `ffpb` needed)
- Handles file names with any characters, cover art, 10-bit sources and webm input
- Falls back to MKV when the container cannot hold one of the copied streams
- Cleans up partial files on errors and Ctrl+C

## How the size is hit
1. The size of everything except the video (audio, subtitles, cover art) is measured
   from the input with a stream copy, so the video gets exactly the remaining budget.
2. The first bitrate is set a little low, because NVENC's VBR mode overshoots by a few percent.
3. After each encode the real video stream size and the real overhead (other streams
   plus container) are measured from the output. The next bitrate is solved from those
   numbers: proportionally after the first attempt, by the secant method after that.
4. It stops when the file lands between `target - tolerance` and the target. The largest
   result under the target is kept. Usually that takes one or two encodes.

## Requirements
- Linux, Bash 5+
- An NVIDIA GPU with NVENC and the proprietary driver
- [ffmpeg](https://ffmpeg.org/) built with NVENC (`ffmpeg`, `ffprobe`), and `awk`

## Installation

```bash
chmod +x nvenc-compress
```

## Usage

```bash
./nvenc-compress [options] <input_video> <target_size>
```

| Option       | Meaning                                                                 |
|--------------|-------------------------------------------------------------------------|
| `-o FILE`    | Output file (default: `<input>_<size>MB.<ext>`; webm/avi/... become `.mkv`) |
| `-c CODEC`   | `auto` (default), `av1`, `hevc` or `h264`                               |
| `-a BITRATE` | Re-encode audio at this bitrate (e.g. `96k`): AAC in MP4/MOV, Opus otherwise |
| `-n N`       | Maximum encode attempts (default 3)                                     |
| `-t PERCENT` | Accepted undershoot below the target (default 4)                        |
| `-p PRESET`  | NVENC preset `p1` (fastest) to `p7` (best, default)                     |
| `-d`         | Decode on the CPU instead of the GPU                                    |
| `-f`         | Encode even if the input is already under the target                    |
| `-y`         | Overwrite the output file                                               |

The target is in MB (1 MB = 1,000,000 bytes) by default, which is how most
upload limits are counted, so the result fits under both interpretations.
Add `MiB` for binary units (1 MiB = 1024 × 1024 bytes): `50`, `50MB`, `49.5MiB`.

**Examples:**
```bash
./nvenc-compress my_video.mp4 50
./nvenc-compress -a 96k -o small.mp4 lecture.mkv 25MiB
```

Exit codes: `0` success, `1` error, `2` every attempt was over the target
(the smallest result is kept), `130` interrupted.

## License
MIT

# nvenc-compress

A Bash script to compress video files to a target maximum size using NVIDIA GPU (NVENC) hardware encoding. The script preserves the original audio stream and provides color-coded output for easy status tracking.

## Features
- Compresses video files to a specified maximum size (in MB)
- Uses NVIDIA NVENC hardware encoder (HEVC or H.264)
- Preserves original audio (no re-encoding)
- Detects and uses `ffpb` (ffmpeg progress bar) if available
- Provides detailed, color-coded status and error messages
- Automatically falls back to MKV output if the original format fails

## Requirements
- Bash (Linux/macOS)
- NVIDIA GPU with NVENC support
- [ffmpeg](https://ffmpeg.org/)
- [ffpb](https://github.com/althonos/ffpb) (Optional but highly recommended. Shows progress bar for ffmpeg process.)

## Installation
Clone this repository and make the script executable:

```bash
chmod +x nvenc-compress
```

## Usage

```bash
./nvenc-compress <input_video_file> <target_size_mb>
```

- `<input_video_file>`: Path to the video file you want to compress
- `<target_size_mb>`: Maximum target size for the output video in Megabytes (MB)

**Example:**
```bash
./nvenc-compress my_video.mp4 50
```

## How It Works
1. Checks for required dependencies and NVENC encoder availability
2. Calculates the target bitrate based on video duration and desired output size
3. Runs ffmpeg (or ffpb) with NVENC encoder and calculated bitrate
4. Preserves original audio and all streams
5. Provides final size feedback and error handling

## License
MIT

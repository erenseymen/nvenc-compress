# nvenc-compress

Single Bash script (`nvenc-compress`) + README. No build step.

## Testing
- `shellcheck nvenc-compress` - must be clean before committing
- Make test inputs with lavfi in the scratchpad, e.g. `ffmpeg -f lavfi -i "testsrc2=s=1280x720:r=30:d=30,noise=alls=20:allf=t" -f lavfi -i sine=d=30 -c:v libx264 -crf 18 -c:a aac in.mp4`; cover art (attached_pic), subtitles, 10-bit VP9 webm and a `'` in the filename are the cases that broke things
- Progress bar needs a TTY: `script -q -c "stty cols 100 rows 40; ./nvenc-compress -y in.mp4 10" /dev/null`; piped runs print every 10% instead
- Never write test outputs into ~/Videos; use `-o` or copies in the scratchpad

## Environment
- GPU is an RTX 2060: hevc_nvenc/h264_nvenc work, av1_nvenc does not (auto picks HEVC)
- NVENC VBR overshoots the requested bitrate by ~1-5% (`FIRST_OVERSHOOT`)

## Gotchas
- `calc` (awk) must wrap the expression in parentheses: `printf f, a > b` redirects to a file named `b`
- Locale is Turkish: `EPOCHREALTIME` uses a comma, strip with `${EPOCHREALTIME//[.,]/}`
- `set -o pipefail` + `grep -q` makes the producer die with SIGPIPE and the pipeline fail; use `grep ... >/dev/null`
- ffmpeg `-progress` `out_time` stalls on streams that end early (subtitles, cover art): progress uses the frame count; `total_size` lags due to muxer interleaving, so it is useless for size prediction
- Target size is decimal MB (10^6) by default; `MiB` suffix for 2^20

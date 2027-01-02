---
title: "Finding and Fixing Videos That Stutter on a Firestick with Jellyfin"
date: "2027-01-02T08:45:00+00:00"
description: "Why a 720p video with a modest average bitrate can still stutter on a Firestick, and two small Python scripts that check a whole Jellyfin library and convert only the files that need it."
tags: ["jellyfin", "homelab", "ffmpeg", "python"]
---

This one is a step away from databases and into the homelab. I run Jellyfin at home and watch it on a Fire TV Stick 4K Max. One series was playing badly, and one episode was much worse than the others. This post covers what was wrong with it, and the two scripts that came out of fixing it.

<!--more-->

The scripts are on [GitHub](https://github.com/statefulops/firestick-tools). They need Python 3.8 or newer and ffmpeg, with no Python packages to install.

## The file looked fine

The obvious first step is to ask `ffprobe` what the file is:

```shell
ffprobe -v error -show_entries format=duration,bit_rate:stream=codec_name,width,height -of compact episode.mkv
```

It was 720p H.264 at 25 fps, averaging about 4.4 Mbps with its audio. A Firestick should play that without any effort. Every episode in the series had the same specification, yet one was far worse than the rest.

The problem is that an average hides a lot. Anyone who has looked at a database that is "fine on average" will recognise this one.

## Look at the peaks, not the average

`ffprobe` can list the size and timestamp of every packet without decoding the video, so you can add up the bitrate for each second:

```shell
ffprobe -v error -select_streams v:0 \
  -show_entries packet=pts_time,size -of csv=p=0 episode.mkv |
  awk -F, '{ mb[int($1)] += $2 * 8 / 1e6 }
    END { for (s in mb) printf "%6.1f Mbps at %d:%02d\n", mb[s], s/60, s%60 }' |
  sort -rn | head -5
```

The worst episode jumped to 48 Mbps 16 seconds in, and to 30 Mbps again just before the two-minute mark. That is more than ten times its average, with single frames of around 500 KB. Two other episodes had spikes of a similar size, but this one had two of them within the first two minutes.

Checking the packet timestamps across the series turned up a second problem. Four of the seven files had damage, with between half a second and three seconds of video and audio missing. No amount of converting brings that back.

## The fix

Re-encoding with a hard cap on the bitrate sorted out the bad episode:

```shell
ffmpeg -i episode.mkv -map 0:v:0 -map 0:a:0 \
  -c:v libx264 -preset fast -profile:v high -level:v 4.0 -pix_fmt yuv420p \
  -crf 18 -maxrate 6M -bufsize 6M -g 50 -bf 2 -refs 3 \
  -c:a aac -b:a 192k -ac 2 \
  -movflags +faststart episode.mp4
```

The important options are:

- **`-crf 18`** sets the quality, so simple scenes still use very little.
- **`-maxrate` and `-bufsize`** limit how far it can jump. This is what removes the spikes.
- **`-g 50`** puts a keyframe at least every two seconds at 25 fps, which makes skipping quicker.
- **`-movflags +faststart`** puts the index at the front of the file, so playback can start sooner.

| | Before | After |
| --- | --- | --- |
| Worst one-second peak | 48 Mbps | 8.6 Mbps |
| Longest gap between keyframes | 10 seconds | 2 seconds |
| Audio | AC3 | AAC |

The new version played without a problem. I changed several things at once, so I can't prove it was the spikes alone, but they are the most likely cause. The file had no damage, and nothing else about it stood out from the rest of the series.

## Checking a whole library

Doing that by hand for one episode is fine. Doing it for a whole library isn't, so `firestick_check.py` does it for you:

```shell
git clone https://github.com/statefulops/firestick-tools.git
cd firestick-tools

python3 firestick_check.py /path/to/TV
```

This is the output from a few test clips:

```text
[1/4] CONVERT  S01E02.avi
           - avi container is not one Jellyfin plays directly
           - mpeg4 video is an older format, likely to be transcoded
[2/4] OK       S01E01.mp4
[3/4] DAMAGED  S01E04.mkv
           - video missing: 3.08s at 0:19
[4/4] CHECK    S01E03.mkv
           - bitrate jumps to 102 Mbps at 0:15 (average 9.79), may stutter there

OK: 1  CHECK: 1  CONVERT: 1  DAMAGED: 1
```

It looks at two things:

1. **The format:** codec, resolution, bit depth, frame rate, interlacing, audio and subtitles, to work out whether Jellyfin is likely to transcode it.
2. **The packets:** bitrate peaks, missing sections, truncated files and faulty timing.

It only reads your files, and writes the results to a CSV with the worst first. Results are cached, so you can stop it and carry on later. That matters, because the full check reads every byte. Use `--quick` to check the formats alone.

One lesson came from running it on real files. A gap in the video doesn't always mean damage, because some files simply hold a still picture while the sound carries on. The script only reports damage when the video and audio go missing at the same moment.

## Converting only what needs it

`firestick_convert.py` takes that report and works through the files that need attention. Preview it first:

```shell
python3 firestick_convert.py firestick_report.csv --out /path/to/converted --dry-run
```

Re-encoding is slow and always loses a little quality, so it does as little as possible:

- If only the audio is a problem, such as DTS, the video is copied untouched.
- HDR and Dolby Vision files are left alone.
- 4K video isn't re-encoded unless you ask for it to be shrunk to 1080p.
- Damaged files are skipped, because they need a better copy.

## Swapping files without losing the originals

Adding `--replace` puts each converted file into the library and moves the original somewhere else:

```shell
python3 firestick_convert.py firestick_report.csv --out /path/to/converted \
  --replace --originals /path/to/TV-originals
```

This part needs the most care. It's the same problem as any change to data you can't easily recreate, so the order of the steps matters:

1. Copy the new file into the library under a temporary name.
2. Check that it all arrived and can be read.
3. Move the original to the `--originals` folder.
4. Rename the new file into place.

If steps 3 or 4 fail, the original goes back where it came from. Nothing is overwritten, and the script never deletes an original. You do that yourself once you've watched an episode or two.

{{< callout type="warning" title="Try one show first" >}}
Keep the originals folder outside your Jellyfin library, and convert one small show before pointing this at everything. It isn't a replacement for a backup.
{{< /callout >}}

Once a batch is done, rescan the library and play something. Jellyfin's **Dashboard → Active Devices** shows whether it is using Direct Play or still transcoding.

## Limitations

- **It's a prediction.** The script only sees the files. It knows nothing about your Wi-Fi, your Jellyfin settings or your TV.
- **The device limits are cautious estimates.** They are in a table called `MODELS` at the top of `firestick_check.py`, and are easy to change. Use `--model hd` for a Firestick that isn't 4K.
- **Conversion is done on the CPU.** It uses x264 and doesn't support hardware encoding, so a big library will take a while.

If you find a file it gets wrong, please raise an issue on [GitHub](https://github.com/statefulops/firestick-tools/issues).

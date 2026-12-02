---
layout: post
title: "Video Conversion with FFmpeg"
categories: ["Linux"]
date: 2026-12-02
---

Recently I came across [VidCom](https://seja-arctic-fox.github.io/) for video conversion. After using it for a couple of days, I found out that it is "just" a small wrapper over [FFmpeg](https://ffmpeg.org/) and in the end I was just able to directly call ffmpeg to convert all videos in a directory and store all in a new subdirectory `converted/`:

```bash
mkdir -p converted; for i in *; do ffmpeg -nostdin -v 16 -y -progress pipe:1 -stats_period 1.0 -i "$i" -map 0:v:0 -map 0:a? -map 0:s? -c:v libsvtav1 -preset 3 -crf 35 -svtav1-params tune=0:enable-qm=1:scm=2:tile-columns=1:fast-decode=2 -pix_fmt yuv420p10le -c:a aac -q:a 1 -c:s mov_text "converted/${i%.*}.mp4"; done
```

This way is more handy if you want to do this remotely over SSH. It also allows to tinker and fix parameters if needed.

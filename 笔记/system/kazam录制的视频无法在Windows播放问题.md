---
title: kazam录制的视频无法在Windows播放问题
tags: [kazam, ffmpeg, 视频转换, Windows]
created: 2024-01-15
---

# kazam录制的视频无法在Windows播放问题

```shell
ffmpeg -i in.avi -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a copy -movflags +faststart out.mp4
# 或者
ffmpeg -i input.avi -c:v libx264 -crf 20 -pix_fmt yuv422p output.mp4
ffmpeg -i output.mp4 -pix_fmt yuv420p -c:a copy -movflags +faststart output1.mp4
```

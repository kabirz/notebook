---
title: Web Camera
tags: [yolo, 摄像头, fastapi, flask]
created: 2026-03-19
---

# Web Camera

## 使用FastAPI打开摄像头

```python
import cv2
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


def generate_frames():
    camera = cv2.VideoCapture(0)
    while True:
        success, frame = camera.read()
        frame = cv2.flip(frame, 1)
        if not success:
            break
        ret, buffer = cv2.imencode('.jpg', frame)
        frame = buffer.tobytes()
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')


@app.get('/video_feed')
def video_feed():
    return StreamingResponse(generate_frames(), media_type='multipart/x-mixed-replace; boundary=frame')
```

保存为`main.py`, 使用`uvicorn`执行：

```shell
uvicorn --host 0.0.0.0 main:app --reload
```

## 使用Flask打开摄像头

参考：[利用Flask+Python+OpenCV实现摄像头读取图像帧网页视频流](https://blog.csdn.net/qq_33952811/article/details/119140307)

> 关联笔记：[[coco数据集的使用]] | [[darknet]] | [[face数据集]] | [[yolo darnet]] | [[yolov3源码分析]] | [[yolo相关文章]]

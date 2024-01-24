[OpenCV的VideoCapture类的get、set参数列表](https://blog.csdn.net/weixin_47965042/article/details/113359922)

```python
#!/usr/bin/env python
# coding=utf-8
import os
import numpy
from PIL import Image, ImageDraw
import cv2

cap = cv2.VideoCapture(0)
fps = cap.get(cv2.CAP_PROP_FPS)
size = (int(cap.get(cv2.CAP_PROP_FRAME_WIDTH)), int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)))
fourcc = cv2.VideoWriter_fourcc('M', 'J', 'P', 'G')
video = cv2.VideoWriter("aaa.avi", fourcc, fps, size)
print(cap.isOpened())

# classifier = cv2.CascadeClassifier("D:/opencv/sources/data/haarcascades/haarcascade_frontalface_alt.xml")

count = 0
while count > -1:
    ret, frame = cap.read()  # 读取帧
    if ret:
        cv2.imshow('frame', frame)  # 显示帧
        video.write(frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        # 点击关闭或按q退出
        break

video.release()
cap.release()
cv2.destroyAllWindows()


```
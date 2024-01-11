[easyocr官网](https://www.jaided.ai/easyocr/modelhub/)

EasyOCR 是一个python版的文字识别工具。目前支持80中语言的识别
***
安装easyocr库

`pip install easyocr`

基本用法：
```python
import easyocr
ocr = easyocr.Reader(['ch_sim','en']) 
result = ocr .readtext('1.jpg')
print(result)
```

***
首次运行，会自动下载默认模型，等待时间较长，如果下载失败，请在官网内下载默认模型

识别模型：

![image](https://githubfast.com/zlovesweet/daydayupup/assets/132911387/a90e91d1-d2cf-4f03-bad7-ef349b4bc4ef)

检测模型：

![image](https://githubfast.com/zlovesweet/daydayupup/assets/132911387/7cbd9237-49ac-4d18-853d-26a0bb8a9e11)

***





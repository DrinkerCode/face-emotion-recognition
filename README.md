# face_emotion_recognition · 人脸情绪识别研究

> FER2013 数据集上的人脸情绪识别研究代码

## 简介
人脸情绪识别的实验研究代码：基于 FER2013 数据集的深度学习模型训练、评估与推理脚本。

## 功能与内容
- 数据预处理与增强
- 模型训练与评估脚本
- 推理与可视化

## 技术栈
Python、PyTorch、OpenCV

## 目录结构
```text
face-emotion-recognition/
├── dataset_analysis/
├── datasSource/
├── images/
├── models/
├── tests/
├── video/
├── .gitattributes
├── .gitignore
├── combined_train.py
├── CONTRIBUTING.md
├── data_preprocessing.py
├── enhance_video_recognition.py
├── gui_app.py
├── LICENSE
├── model.py
├── PROJECT_OVERVIEW.md
├── README.md
├── RELEASE_NOTES.md
└── ...
```

## 运行说明
pip install -r requirements.txt 后按脚本说明运行

## 备注
已剔除虚拟环境、模型权重与数据集。
本仓库由本地项目整理后上传：已剔除 node_modules、虚拟环境、构建产物、模型权重、数据库等大文件，敏感配置（.env、API Key、口令）已移除或脱敏。

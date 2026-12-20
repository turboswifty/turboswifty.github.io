---
layout: page
permalink: /publications/index.html
title: Research & Projects
---

# Research & Projects

## Multimodal remote sensing

For land-cover mapping, a hyperspectral sensor measures how materials reflect light across many wavelengths. LiDAR adds height and shape, while synthetic aperture radar (SAR) provides information about surface structure. I’m interested in how to combine these signals when training examples are scarce for some classes or a pixel spans more than one material.

My [AM³Net reading notes](/blogs/#am3net) explore how different sensors can help each other during training.

## Computer vision

### Retinal disease screening

**March–May 2025** · Service outsourcing innovation competition

A pair of fundus photographs shows both eyes of one patient. Our model uses two DenseNet-121 branches to extract features from the left and right images, then combines them to predict seven disease or abnormality categories, including glaucoma and cataracts.

### Classroom video analysis

**January–May 2024** · [Source code on GitHub](https://github.com/turboswifty/Student-Detection)

I worked on a system that estimates the proportion of students looking up during a class. It receives live video through Nginx, detects students with YOLO and logs their classified head positions over time.

### Driver monitoring

**Started October 2023** · School innovation program

The system verifies a driver’s identity and detects signs of distraction, including closed eyes and phone use. The deployment target was an ARM processor.

## Conversational AI

### 心语智友 · A voice companion with a customizable persona
{: #companion}

**October 2024 – July 2026** · [Source code on GitHub](https://github.com/xs-H/Chatbot)

Our team built a software companion that can take on a chosen character. We combined language model fine-tuning and retrieval-augmented generation with speech recognition and synthesis.

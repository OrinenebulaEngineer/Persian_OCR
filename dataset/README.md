# Datasets

In this section, we introduce  OCR datasets and briefly describe their tasks and applications.

# Persian Arabic Dataset

In this section, we introduce Persian and Arabic OCR datasets and briefly describe their tasks and applications

## Persian OCR Dataset Summary

| Dataset                            | Type                              | Samples / Size                                 | Year |
| ---------------------------------- | --------------------------------- | ---------------------------------------------- | ---- |
| Persian OCR Garshasp 70C           | Synthetic / Scene & Document Text | 2.6M image-text pairs (14 splits)              | 2025 |
| Persian-OCR-230K                   | Synthetic / Printed               | 230K samples                                   | 2025 |
| Persian-OCR-QA                     | Document QA                       | 10 samples                                     | 2024 |
| Parsynth-OCR-200K                  | Synthetic                         | ~4M samples                                    | 2023 |
| Shotor                             | Synthetic                         | ~120K samples                                  | 2022 |
| IDPL-PFOD                          | Scene Text / Detection            | 30,138 images containing real Farsi text lines | 2021 |
| Arshasb                            | Document                          | 7K public / 33K full                           | 2020 |
| IranShahr                          | Handwritten                       | 19,583 images / 503 Iranian city names         | 2018 |
| Khayyam                            | Handwritten                       | 3,600 words, 400 texts                         | 2017 |
| Sadri Persian Handwritten Database | Handwritten                       | 3,500 forms / 500 writers                      | 2007 |

## Khayyam Offline Persian Handwriting Dataset

A Persian handwritten text dataset designed for offline handwriting recognition tasks.
The dataset contains handwritten Persian sentences written by different writers and can be used for OCR, handwriting recognition, and text recognition research.

### Sample

![Khayyam Dataset Sample](assets/images/khayyam.png)

### Source

- GitHub Repository: https://github.com/pouryajafarzadeh/Khayyam-Offline-Persian-Handwriting-Dataset

## Arshasb

A Persian document OCR dataset designed for document text recognition and layout-aware OCR tasks.
The dataset contains full Persian text pages with precise word-level position annotations, enabling both OCR and document understanding research.

Unlike line-level OCR datasets, Arshasb preserves semantic word ordering and page structure, making it useful for integrating OCR with NLP and layout analysis models.

### Sample

![Arshasb Sample](assets/images/arshasb.png)

### Dataset Information

- Language: Persian
- Task: Document OCR / Layout Analysis / Word Detection
- Data Type: Full-page document images
- Annotation Level: Word-level bounding positions
- Public Version: 7,000 pages
- Full Version: 33,000 pages
- Content: Public and news texts
- License: MIT

### Key Features

- Full-page Persian document images
- Precise word-level location annotations
- Preserved contextual word ordering
- Suitable for OCR + NLP joint modeling
- Useful for document layout understanding and text localization

### Source

- GitHub Repository: https://github.com/persiandataset/Arshasb

## IDPL-PFOD

A Persian dataset designed for object detection and text localization tasks in natural scene images.
The dataset contains annotated Persian visual objects and text regions for training object detection, scene text detection, and localization models.

It is suitable for computer vision tasks involving Persian scene understanding, OCR preprocessing, and text region detection.

### Sample

![IDPL-PFOD Sample](assets/images/idpl-pfod.png)

### Dataset Information

- Language: Persian
- Task: Object Detection / Text Detection / Localization
- Data Type: Natural scene images
- Annotation: Bounding boxes
- Application: Scene text detection and Persian visual object detection

### Key Features

- Persian scene images
- Bounding box annotations
- Suitable for OCR pipelines as detection backbone training
- Can be used for text localization before recognition

### Source

- GitHub Repository: https://github.com/FtmsdtHosseini/IDPL-PFOD

## Persian OCR Garshasp 70C

A large-scale synthetic Persian OCR dataset designed for text recognition and image-to-text tasks.
The dataset contains approximately 2.6 million Persian image-text pairs generated programmatically with multiple fonts, distortions, and noisy backgrounds to simulate real-world OCR scenarios.

It is suitable for OCR pretraining, scene text recognition, and robustness experiments before fine-tuning on real-world Persian datasets.

### Sample

![Persian OCR Garshasp Sample](assets/images/persian-ocr-garshasp-70c.png)

### Dataset Information

- Language: Persian (Farsi)
- Task: Image-to-Text / OCR
- Data Type: Synthetic text images
- Format: Parquet
- Number of Samples: ~2.6M
- Image Resolution: 48 × 640 (RGB)
- Max Text Length: 70 characters
- Number of Styles: 13 rendering and distortion styles
- Dataset Size: 25.9 GB
- License: CC BY 4.0

### Key Features

- Multiple font families and Persian fonts
- Geometric distortions (sine, parabolic, curved text)
- Blur, shadows, darkness, and noisy backgrounds
- Complex background simulation for scene text OCR
- Style-specific splits for robustness training

### Source

- Hugging Face: https://huggingface.co/datasets/AliShafiee2003/persian-ocr-garshasp-70c

## Persian-OCR-QA

A Persian OCR Question Answering dataset designed for document understanding and visual question answering tasks.
The dataset contains Persian document images همراه with question-answer pairs extracted from the documents.

### Sample

![Persian-OCR-QA Sample](assets/images/persian_ocr_qa.png)

### Source

- Hugging Face: https://huggingface.co/datasets/AUT-NLP/Persian-OCR-QA

## Parsynth-OCR-200K

A synthetic Persian OCR dataset designed for text recognition tasks.
The dataset contains generated Persian text images paired with corresponding ground-truth text labels, making it suitable for training and evaluating OCR and text recognition models.

This dataset is a preview subset of the larger ParsynthOCR dataset, which originally contains around 4 million samples.

### Sample

![Parsynth-OCR-200K Sample](assets/images/parsynth-ocr-200k.png)

### Dataset Information

- Language: Persian
- Task: OCR / Text Recognition
- Data Type: Synthetic text images
- Format: Parquet
- Number of Samples: 199,999
- Size: 568 MB

### Source

- Hugging Face: https://huggingface.co/datasets/hezarai/parsynth-ocr-200k

## Persian-OCR-230K

A large-scale Persian OCR dataset designed for image-to-text and text recognition tasks.
The dataset contains Persian text images paired with corresponding transcription labels, making it suitable for training OCR, scene text recognition, and document text extraction models.

### Sample

![Persian-OCR-230K Sample](assets/images/persian-ocr-230k.png)

### Dataset Information

- Language: Persian
- Task: Image-to-Text / OCR
- Data Type: Text images
- Format: CSV
- Number of Samples: 230,000
- Size: 1.82 GB
- License: MIT

### Source

- Hugging Face: https://huggingface.co/datasets/ordaktaktak/Persian-OCR-230k

## Sadri Persian Handwritten Database

A comprehensive Persian handwritten dataset designed for offline handwriting recognition tasks.
The dataset contains handwritten samples collected from 500 native Persian writers, balanced by gender, with multiple handwritten forms scanned and annotated for OCR research.

It includes a wide variety of handwritten components such as isolated digits, numeral strings, touching digits, dates, words, names, Persian letters, free texts, arithmetic symbols, and special characters.

### Sample

![Sadri Dataset Sample](assets/images/sadri-dataset.png)

### Dataset Information

- Language: Persian
- Task: Offline Handwriting Recognition / OCR
- Data Type: Handwritten text
- Number of Writers: 500
- Gender Distribution: 250 male / 250 female
- Number of Forms: 3,500 handwritten forms
- Scan Resolution: 300 DPI
- Formats: True color, grayscale, binary
- Splits: Train / Validation / Test

### Key Features

- Large writer diversity
- Multiple handwriting categories
- Rich writer metadata (age, gender, handedness, education)
- Suitable for writer identification and handwriting recognition
- Standard benchmark for Persian handwritten OCR

### Source

- Official Website: https://users.encs.concordia.ca/~j_sadri/Persian_Handwritten_Database.htm

## IranShahr

A Persian handwritten dataset designed for offline handwriting recognition and OCR tasks.
The dataset contains handwritten Persian text samples collected from multiple writers and is suitable for training and evaluating handwriting recognition models.

It can be used for Persian OCR research, writer-independent recognition, and handwritten text analysis.

### Sample

![IranShahr Sample](assets/images/iranshahr.png)

### Dataset Information

- Language: Persian
- Task: Offline Handwriting Recognition / OCR
- Data Type: Handwritten text images
- Application: Persian handwritten text recognition

### Key Features

- Persian handwritten samples
- Multiple writers
- Suitable for writer-independent OCR experiments
- Benchmark for handwritten Persian text recognition

### Source

- GitHub Repository: https://github.com/DarjaGFX/IranShahr

## Shotor

A large-scale synthetic Persian OCR dataset designed for word-level text recognition tasks.
The dataset contains approximately 120,000 generated Persian word images paired with their corresponding text labels.

It is suitable for training deep learning OCR models, especially recurrent and transformer-based text recognition systems for Persian script.

### Sample

![Shotor Sample](assets/images/shotor.png)

### Dataset Information

- Language: Persian
- Task: Word-level OCR / Text Recognition
- Data Type: Synthetic text images
- Number of Samples: ~120000
- Image Size: 40 × 100
- Application: OCR pretraining and Persian text recognition

### Key Features

- Large-scale synthetic Persian word dataset
- Word-level labeled images
- Suitable for CNN, RNN, CRNN, Transformer OCR models
- Useful for OCR pretraining before fine-tuning on real datasets

### Source

- GitHub Repository: https://github.com/amirabbasasadi/Shotor

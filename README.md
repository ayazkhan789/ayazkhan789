[![Muhammad Ayaz · Fire and smoke segmentation, medical AI, and disaster response with vision-language models](./research-banner.svg)](https://ayazkhan789.github.io/Muhammad-Ayaz/)

<p align="center">
  <a href="https://ayazkhan789.github.io/Muhammad-Ayaz/"><strong>Website</strong></a> &nbsp;·&nbsp;
  <a href="https://ayazkhan789.github.io/Muhammad-Ayaz/assets/pdf/Muhammad_Ayaz_CV.pdf"><strong>CV</strong></a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=wyPwGqgAAAAJ&amp;hl=en"><strong>Google Scholar</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/muhammad-ayaz-5717921b6/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:ayaz81878@gmail.com"><strong>Email</strong></a>
</p>

**Hi, I’m Ayaz! 👋** I’m an M.Eng. student and research assistant in the [Graphics Realization Lab (GRLab)](https://grlab.cau.ac.kr/) at [Chung-Ang University](https://www.cau.ac.kr/) in Seoul, South Korea. My research spans **medical AI**, **weakly supervised segmentation**, and **disaster response**. I study how vision-language models (VLMs) use visual evidence to answer medical questions and assess disaster scenes.

## Master’s research · VLMs for disaster response

**Can a model understand a disaster scene and still recommend the wrong response?** My thesis evaluates what a VLM sees in an image and how it applies a response policy to those observations.

<details>
<summary><strong>Explore the benchmark and thesis</strong></summary>

Imagine a photograph of a flooded street. A model might miss that water covers the road, or it might recognize the flooding and still apply the wrong response rule. My benchmark uses visual attributes to evaluate perception and policy reasoning separately.

*Separating Perception from Policy: A Benchmark and Attribute-Based Vision-Language Framework for Disaster Response Assessment*

Supervised by [Prof. SangHyun Seo](https://scholar.google.com/citations?user=k1SL428AAAAJ&hl=en) and [Dr. Salman Khan](https://scholar.google.com/citations?user=0kXugtIAAAAJ&hl=en).

Before joining GRLab, I worked at the Digital Image Processing Laboratory at Islamia College University in Peshawar, Pakistan.

</details>

## First-author papers

| Research | Venue |
| :--- | :--- |
| **[MedVLM](https://doi.org/10.1109/MCE.2024.3522521)** · Medical image question answering and report generation on consumer devices | IEEE Consumer Electronics Magazine, 2025 |
| **[BoXFire](https://doi.org/10.1016/j.aei.2026.104671)** · Learning fire and smoke masks from bounding boxes | Advanced Engineering Informatics, 2026 |
| **[Box-Supervised Fire and Smoke Segmentation in Real-World Scenarios](https://grlab.cau.ac.kr/?page_id=42)** | MITA 2025 · 🏆 [Best Paper Award](https://news.cau.ac.kr/cms/FR_CON/BoardView.do?BBS_SEQ=8874&BOARD_CATEGORY_NO=&BOARD_SEQ=1&CONTENTS_NO=&MENU_ID=10&P_TAB_NO=1&SITE_NO=5&TAB_NO=) |

<details>
<summary><strong>Explore MedVLM</strong> · From a medical image to a written answer</summary>

MedVLM combines Florence-2 and LLaMA-2 using low-rank adaptation (LoRA). We evaluated how well it answers questions and writes reports based on X-rays, CT scans, and MRI scans. Radiologists rated 74% of the generated reports as high quality.

[Read the paper on IEEE Xplore](https://ieeexplore.ieee.org/document/10816095) · [Citation on DBLP](https://dblp.org/rec/journals/cem/AyazMSKSE25)

</details>

<details>
<summary><strong>Explore BoXFire</strong> · From bounding boxes to segmentation masks</summary>

Drawing a rectangle around smoke is easier than tracing its edges. BoXFire uses the geometry of these boxes to estimate masks and refine boundaries. Across five benchmarks, it achieved 3–7% higher mean average precision than competing box-supervised methods.

[Project repository](https://github.com/ayazkhan789/BoxFire) · [Compare predictions](https://github.com/ayazkhan789/BoxFire/blob/main/comaparsion_image.png) · [View the architecture](https://github.com/ayazkhan789/BoxFire/blob/main/boxfire.png) · [Browse example scenes](https://github.com/ayazkhan789/BoxFire/blob/main/View2.png)

</details>

## Co-authored papers and preprints

| Research | Venue |
| :--- | :--- |
| **[Medical Question Answering](https://doi.org/10.1016/j.cmpb.2026.109541)** · A survey of how multimodal models and LLMs answer medical questions | Computer Methods and Programs in Biomedicine, 2026 |
| **[Privacy-Preserving Action Recognition](https://arxiv.org/abs/2608.04501)** · How video models can recognize actions while protecting identity | arXiv preprint, 2026 |
| **[WVES](https://doi.org/10.1109/ICTechED69022.2026.11682833)** · Combining predictions from multiple models to assess student mental health | ICTechED 2026 |

[All publications and preprints →](https://ayazkhan789.github.io/Muhammad-Ayaz/publications/)

## Project notebooks

- [Semantic segmentation with SegFormer](https://github.com/ayazkhan789/segformer_segmentation_on_custom_dataset/blob/main/train_segformer_segmentation_on_custom_data.ipynb) · Train on a custom dataset.
- [Cone detection with YOLOv7](https://github.com/ayazkhan789/ConeDetection-/blob/main/yolov7Cone_ipynb.ipynb) · Detect track markers for Formula Student race cars.
- [Video anomaly detection](https://github.com/ayazkhan789/Anomaly-Detection-in-Video-Sequences-using-LSTM-with-CNN-Features/blob/main/CNN%20LSTM.ipynb) · Use an LSTM to track how visual features change over time.

[Browse all repositories →](https://github.com/ayazkhan789?tab=repositories)

## Languages and tools

<p>
  <a href="https://www.python.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/python/python-original.svg" width="34" height="34" alt="Python" title="Python"></a>
  <a href="https://isocpp.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/cplusplus/cplusplus-original.svg" width="34" height="34" alt="C++" title="C++"></a>
  <a href="https://learn.microsoft.com/dotnet/csharp/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/csharp/csharp-original.svg" width="34" height="34" alt="C#" title="C#"></a>
  <a href="https://pytorch.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/pytorch/pytorch-original.svg" width="34" height="34" alt="PyTorch" title="PyTorch"></a>
  <a href="https://www.tensorflow.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/tensorflow/tensorflow-original.svg" width="34" height="34" alt="TensorFlow" title="TensorFlow"></a>
  <a href="https://opencv.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/opencv/opencv-original.svg" width="34" height="34" alt="OpenCV" title="OpenCV"></a>
  <a href="https://scikit-learn.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/scikitlearn/scikitlearn-original.svg" width="34" height="34" alt="scikit-learn" title="scikit-learn"></a>
  <a href="https://numpy.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/numpy/numpy-original.svg" width="34" height="34" alt="NumPy" title="NumPy"></a>
  <a href="https://pandas.pydata.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/pandas/pandas-original.svg" width="34" height="34" alt="pandas" title="pandas"></a>
  <a href="https://seaborn.pydata.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/seaborn/seaborn-original.svg" width="34" height="34" alt="seaborn" title="seaborn"></a>
  <a href="https://www.mysql.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/mysql/mysql-original.svg" width="34" height="34" alt="MySQL" title="MySQL"></a>
  <a href="https://www.docker.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/docker/docker-original.svg" width="34" height="34" alt="Docker" title="Docker"></a>
  <a href="https://git-scm.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/git/git-original.svg" width="34" height="34" alt="Git" title="Git"></a>
</p>

I’m happy to discuss research collaborations in computer vision, medical AI, and multimodal reasoning. [ayaz81878@gmail.com](mailto:ayaz81878@gmail.com)

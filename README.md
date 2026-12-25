# TingShuo Dong · 董庭硕

**Artificial Intelligence undergraduate · Applied machine learning & software engineering**

I work on multimodal learning, information retrieval and computer vision, with an emphasis on reproducible evaluation and practical software. I publish selected models, datasets and interactive demos alongside their implementation and evaluation records.

人工智能专业本科生，关注多模态学习、信息检索与计算机视觉，重视实验可复现性和工程实现。这里展示我的公开代码、模型、数据集及交互演示。

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-TingshuoDong-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/TingshuoDong) [![Public repositories](https://img.shields.io/badge/GitHub-public%20repositories-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/dongtingshuo?tab=repositories)

## Technical stack / 技术栈

**Languages / 编程语言**  
![Python](https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-334155?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-334155?style=flat-square&logo=javascript&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-334155?style=flat-square&logo=swift&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square)

**Machine learning & computer vision / 人工智能与视觉**  
![PyTorch](https://img.shields.io/badge/PyTorch-334155?style=flat-square&logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-334155?style=flat-square&logo=huggingface&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-334155?style=flat-square&logo=scikitlearn&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-334155?style=flat-square&logo=numpy&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-334155?style=flat-square)

**Application development / 应用开发**  
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-334155?style=flat-square&logo=streamlit&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-334155?style=flat-square&logo=gradio&logoColor=white) ![Vue 3](https://img.shields.io/badge/Vue%203-334155?style=flat-square&logo=vuedotjs&logoColor=white) ![Qt](https://img.shields.io/badge/Qt-334155?style=flat-square&logo=qt&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-334155?style=flat-square&logo=swift&logoColor=white)

**Embedded systems / 嵌入式开发**  
![STM32](https://img.shields.io/badge/STM32-334155?style=flat-square&logo=stmicroelectronics&logoColor=white) ![PlatformIO](https://img.shields.io/badge/PlatformIO-334155?style=flat-square&logo=platformio&logoColor=white) ![LVGL](https://img.shields.io/badge/LVGL-334155?style=flat-square)

**Developer workflow / 开发与发布**  
![Git](https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-334155?style=flat-square&logo=githubactions&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-334155?style=flat-square&logo=huggingface&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-334155?style=flat-square&logo=kaggle&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-334155?style=flat-square) ![VS Code](https://img.shields.io/badge/VS%20Code-334155?style=flat-square)

## Public work / 公开项目

### AI, models & data / 人工智能与数据

| Project | Evidence and artifacts | Verification |
| :-- | :-- | :-- |
| [Multimodal VQA](https://github.com/dongtingshuo/multimodal-vqa) | BEiT-3: **74.22** official VQA v2 validation score; [BEiT-3](https://huggingface.co/TingshuoDong/beit3-base-vqa-v2) · [ViLT](https://huggingface.co/TingshuoDong/vilt-b32-vqa-v2) | [![CI](https://img.shields.io/github/actions/workflow/status/dongtingshuo/multimodal-vqa/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/dongtingshuo/multimodal-vqa/actions/workflows/ci.yml) [![CD BEiT-3](https://img.shields.io/github/actions/workflow/status/dongtingshuo/multimodal-vqa/publish-hf-beit3-base-vqa-v2.yml?branch=main&event=push&label=CD%20BEiT-3&style=flat-square)](https://github.com/dongtingshuo/multimodal-vqa/actions/workflows/publish-hf-beit3-base-vqa-v2.yml) [![CD ViLT](https://img.shields.io/github/actions/workflow/status/dongtingshuo/multimodal-vqa/publish-hf-vilt-b32-vqa-v2.yml?branch=main&event=push&label=CD%20ViLT&style=flat-square)](https://github.com/dongtingshuo/multimodal-vqa/actions/workflows/publish-hf-vilt-b32-vqa-v2.yml) |
| [Medical Image Segmentation](https://github.com/dongtingshuo/medical-image-segmentation) | U-Net++: **87.21% Dice** on validation; [model](https://huggingface.co/TingshuoDong/unetplusplus-efficientnet-b3-isic2017) (research use only) | [![CI](https://img.shields.io/github/actions/workflow/status/dongtingshuo/medical-image-segmentation/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/dongtingshuo/medical-image-segmentation/actions/workflows/ci.yml) [![CD model](https://img.shields.io/github/actions/workflow/status/dongtingshuo/medical-image-segmentation/publish-hf-unetplusplus-efficientnet-b3-isic2017.yml?branch=main&event=push&label=CD%20model&style=flat-square)](https://github.com/dongtingshuo/medical-image-segmentation/actions/workflows/publish-hf-unetplusplus-efficientnet-b3-isic2017.yml) |
| [Chinese Internet & ICT QA](https://github.com/dongtingshuo/chinese-internet-and-ict-reports-qa-dataset) | **2,355** source-grounded QA records; [dataset](https://huggingface.co/datasets/TingshuoDong/chinese-internet-and-ict-reports-qa-dataset) | [![Validation](https://img.shields.io/github/actions/workflow/status/dongtingshuo/chinese-internet-and-ict-reports-qa-dataset/validate-dataset.yml?branch=main&label=Validation&style=flat-square)](https://github.com/dongtingshuo/chinese-internet-and-ict-reports-qa-dataset/actions/workflows/validate-dataset.yml) [![CD dataset](https://img.shields.io/github/actions/workflow/status/dongtingshuo/chinese-internet-and-ict-reports-qa-dataset/publish-hf-dataset.yml?branch=main&event=push&label=CD%20dataset&style=flat-square)](https://github.com/dongtingshuo/chinese-internet-and-ict-reports-qa-dataset/actions/workflows/publish-hf-dataset.yml) |
| [ResearchFlow Agent](https://github.com/dongtingshuo/researchflow-agent) | Paper evidence, reproduction planning and verification; [evidence explorer](https://huggingface.co/spaces/TingshuoDong/researchflow-agent) | [![CI](https://img.shields.io/github/actions/workflow/status/dongtingshuo/researchflow-agent/tests.yml?branch=main&label=CI&style=flat-square)](https://github.com/dongtingshuo/researchflow-agent/actions/workflows/tests.yml) [![CD Space](https://img.shields.io/github/actions/workflow/status/dongtingshuo/researchflow-agent/publish-hf-space.yml?branch=main&event=push&label=CD%20Space&style=flat-square)](https://github.com/dongtingshuo/researchflow-agent/actions/workflows/publish-hf-space.yml) |

### Computer vision & applications / 视觉与应用

| Project | What it demonstrates | Verification |
| :-- | :-- | :-- |
| [Lens Power Mapping](https://github.com/dongtingshuo/lens-template-topography) | Hartmann-based optical analysis; [synthetic experiment](https://huggingface.co/spaces/TingshuoDong/lens-power-mapping) | [![CI](https://img.shields.io/github/actions/workflow/status/dongtingshuo/lens-template-topography/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/dongtingshuo/lens-template-topography/actions/workflows/ci.yml) [![CD Space](https://img.shields.io/github/actions/workflow/status/dongtingshuo/lens-template-topography/publish-hf-space.yml?branch=main&event=push&label=CD%20Space&style=flat-square)](https://github.com/dongtingshuo/lens-template-topography/actions/workflows/publish-hf-space.yml) |
| [Image Filter Studio](https://github.com/dongtingshuo/image-filter-qt) | Qt/OpenCV filters; [browser demo](https://huggingface.co/spaces/TingshuoDong/image-filter-studio) | [![CI](https://img.shields.io/github/actions/workflow/status/dongtingshuo/image-filter-qt/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/dongtingshuo/image-filter-qt/actions/workflows/ci.yml) [![CD Space](https://img.shields.io/github/actions/workflow/status/dongtingshuo/image-filter-qt/publish-hf-space.yml?branch=main&event=push&label=CD%20Space&style=flat-square)](https://github.com/dongtingshuo/image-filter-qt/actions/workflows/publish-hf-space.yml) |

<details>
<summary><strong>More public repositories / 更多公开项目</strong></summary>

| Area | Repositories |
| :-- | :-- |
| Computer vision | [Lens recognition](https://github.com/dongtingshuo/lens-recognition-qt) · [Face recognition](https://github.com/dongtingshuo/qt-opencv-face-recognition) |
| Software applications | [Simulation dashboard](https://github.com/dongtingshuo/vue-drone-mission-dashboard) · [Attendance system](https://github.com/dongtingshuo/student-attendance-system) · [Library management](https://github.com/dongtingshuo/library-management-system-c) |
| Embedded systems | [LVGL PlatformIO template](https://github.com/dongtingshuo/lvgl-platformio-template) · [STM32 9-DOF IMU (upstream materials, see notices)](https://github.com/dongtingshuo/stm32-9dof-imu) |
| Academic tooling | [Academic Word Codex Skill](https://github.com/dongtingshuo/academic-word-codex-skill) · [HUST Word template (fork)](https://github.com/dongtingshuo/hust-thesis-word) |
| Foundations | [C algorithm exercises](https://github.com/dongtingshuo/c-algorithm-exercises) |

</details>

> CI and CD badges reflect actual GitHub Actions runs. Published Hugging Face files are verified by download and SHA-256 checks. Online GPU demos are linked only when available. Project documentation records evaluation protocols and source attribution.

## Contribution Activity / 贡献记录

[![Contribution snake](https://github.com/dongtingshuo/dongtingshuo/actions/workflows/snake.yml/badge.svg?branch=main)](https://github.com/dongtingshuo/dongtingshuo/actions/workflows/snake.yml)
[![Docs](https://github.com/dongtingshuo/dongtingshuo/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/dongtingshuo/dongtingshuo/actions/workflows/docs.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dongtingshuo/dongtingshuo/main/assets/github-snake-smooth-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dongtingshuo/dongtingshuo/main/assets/github-snake-smooth.svg">
  <img alt="Animated snake eating my GitHub contribution graph" width="100%" src="https://raw.githubusercontent.com/dongtingshuo/dongtingshuo/main/assets/github-snake-smooth.svg">
</picture>

<!-- Generated daily by an MIT-licensed adaptation of https://github.com/dahan8473/snake-and-commits via GitHub Actions. -->

[Documentation source / 文档统一来源](docs/DOCUMENTATION_SOURCE.md)

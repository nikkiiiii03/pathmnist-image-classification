# PathMNIST Histopathology Image Classification

**A Comparative Study of SVM, MLP and CNN**

[English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

## English

### Overview

This portfolio compares support vector machines (SVMs), multilayer perceptrons (MLPs), and convolutional neural networks (CNNs) for nine-class classification of histopathology image patches. The implementation uses Python, scikit-learn, TensorFlow, Keras, and KerasTuner.

### Dataset

The official PathMNIST benchmark in MedMNIST contains 28 × 28 RGB patches across nine classes. The historical study used a subset with different data splits. A run on the official dataset would be a separate experiment. [Official PathMNIST metadata](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

### Workflow and model comparison

![High-level workflow from data validation and preprocessing to model selection, held-out evaluation, and error analysis](assets/diagrams/workflow.svg)

The workflow validates images and labels, normalizes pixels, and selects model settings on validation data before scoring a held-out test split. SVM and MLP use flattened pixel features. The CNN keeps the spatial layout and learns features with convolutions. The implementation supports SVM and MLP parameter searches and KerasTuner RandomSearch for CNNs.

Evaluation uses accuracy, macro and weighted F1, class-level precision and recall, and confusion matrices. Class-level results identify where errors concentrate across labels.

### Results and limitations

- **Software validation.** In prior local checks, 22 automated tests passed using synthetic data. They cover data checks, lightweight model fitting and tuning, and evaluation.
- **Historical results.** Detailed benchmark results and figures remain subject to publication review. Full historical reproduction and runs on official PathMNIST are pending.
- **Research scope.** The task is image-patch classification. Patient- and slide-level generalization remain unverified. Future work can compare models under a common training protocol across multiple seeds.

### Source Code Availability

This repository presents the technical methodology, project architecture, and selected results. The full implementation is not publicly available but may be provided for technical review upon request, subject to applicable permissions.

### References and Licensing

The official PathMNIST data is licensed under CC BY 4.0. Publication rights for the historical subset, results, and implementation require separate review. [Yang et al., MedMNIST v2 (2023)](https://doi.org/10.1038/s41597-022-01721-8) · [Official PathMNIST metadata](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

---

## 简体中文

### 项目概述

本作品集对比支持向量机（SVM）、多层感知机（MLP）与卷积神经网络（CNN）在组织病理图像块九分类任务中的表现。实现使用 Python、scikit-learn、TensorFlow、Keras 和 KerasTuner。

### 数据集

MedMNIST 的官方 PathMNIST 基准包含九类 28 × 28 RGB 图像块。历史研究使用数据划分不同的子集。在官方数据集上的运行属于独立实验。[官方 PathMNIST 元数据](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

### 工作流程与模型对比

流程先校验图像和标签、归一化像素，再用验证集选择模型设置，最后在独立留出的测试集上评估。SVM 和 MLP 使用展平的像素特征。CNN 保留图像空间结构，并通过卷积学习特征。实现支持 SVM 和 MLP 的参数搜索，以及通过 KerasTuner RandomSearch 搜索 CNN 参数。[流程图](assets/diagrams/workflow.svg)

评估使用准确率、宏平均 F1、加权 F1、各类别的精确率与召回率，以及混淆矩阵。各类别的结果用于定位错误集中的标签。

### 结果与局限

- **软件验证。** 此前在本地使用合成数据运行的 22 项自动化测试全部通过，覆盖数据校验、轻量模型训练与调参，以及评估流程。
- **历史结果。** 详细基准成绩与实验图表仍待公开授权审查。完整历史复现和官方 PathMNIST 实验仍待开展。
- **研究范围。** 任务是图像块分类。患者级和病理切片级泛化能力仍未验证。后续可在统一训练协议下使用多个随机种子比较模型。

### 源代码说明

本仓库主要展示项目技术方法、系统架构及部分实验成果。完整源代码暂不公开，在获得相关许可的情况下，可应请求提供技术审查。

### 参考资料与数据许可

官方 PathMNIST 数据采用 CC BY 4.0 许可。历史子集、实验结果和实现的公开权限需要单独审查。[Yang 等，MedMNIST v2（2023）](https://doi.org/10.1038/s41597-022-01721-8) · [官方 PathMNIST 元数据](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

---

## 繁體中文

### 專案概述

本作品集比較支援向量機（SVM）、多層感知器（MLP）與卷積神經網路（CNN）在組織病理影像區塊九分類任務中的表現。實作使用 Python、scikit-learn、TensorFlow、Keras 和 KerasTuner。

### 資料集

MedMNIST 的官方 PathMNIST 基準包含九類 28 × 28 RGB 影像區塊。歷史研究使用資料切分不同的子集。在官方資料集上的執行屬於獨立實驗。[官方 PathMNIST 中繼資料](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

### 工作流程與模型比較

流程先檢查影像和標籤、正規化像素，再以驗證集選擇模型設定，最後使用獨立保留的測試集評估。SVM 和 MLP 使用展平的像素特徵。CNN 保留影像空間結構，並透過卷積學習特徵。實作支援 SVM 和 MLP 的參數搜尋，以及透過 KerasTuner RandomSearch 搜尋 CNN 參數。[流程圖](assets/diagrams/workflow.svg)

評估採用準確率、宏平均 F1、加權 F1、各類別的精確率與召回率，以及混淆矩陣。各類別的結果用於辨識錯誤集中的標籤。

### 結果與限制

- **軟體驗證。** 先前在本機使用合成資料執行的 22 項自動化測試全數通過，涵蓋資料檢查、輕量模型訓練與調校，以及評估流程。
- **歷史結果。** 詳細基準成績與實驗圖表仍待公開授權審查。完整歷史重現及官方 PathMNIST 實驗仍待執行。
- **研究範圍。** 任務是影像區塊分類。病患層級及病理切片層級的泛化能力仍待驗證。後續可在統一的訓練協定下使用多個亂數種子比較模型。

### 原始碼說明

本儲存庫主要展示專案技術方法、系統架構及部分實驗成果。完整原始碼暫不公開，在取得相關授權的情況下，可應要求提供技術審查。

### 參考資料與資料授權

官方 PathMNIST 資料採 CC BY 4.0 授權。歷史子集、實驗結果及實作的公開權限須另行審查。[Yang 等，MedMNIST v2（2023）](https://doi.org/10.1038/s41597-022-01721-8) · [官方 PathMNIST 中繼資料](https://github.com/MedMNIST/MedMNIST/blob/main/medmnist/info.py)

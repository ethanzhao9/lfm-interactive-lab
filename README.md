# Light Field Imaging Interactive Tutorial

[中文](#中文) · [English](#english) · [在线教程 / Live Tutorial](https://ethanzhao9.github.io/lfm-interactive-lab/)

作者 / Author: **Ethan Zhao**

---

## 中文

这是一个面向科研人员、学生和初学者的光场成像原理交互教程。当前章节以传统微透镜阵列光场显微成像为主线，用同一个模拟状态连接 Raw Light Field 图像、角度视图、视差深度和数字重聚焦。

### 在线访问

https://ethanzhao9.github.io/lfm-interactive-lab/

### 教程内容

1. **Optical Ray Geometry**：理解空间位置与角度方向如何共同描述一条光线。
2. **Raw Light Field Image**：观察相机如何在二维传感器上记录“空间 × 角度”信息。
3. **Pixel Rearrangement**：从所有 microlenses 的相同角度像素中提取 angular views。
4. **Parallax and Depth**：通过两颗不同深度微球随观察角度产生的分离，理解深度信息如何编码在视差中。
5. **Digital Refocusing**：通过反向 shift、对齐与平均生成不同候选深度的重聚焦切片和 focal stack。

### 功能特点

- 中文与英文界面切换。
- 样品位置、空间采样、角度采样和成像参数可交互调整。
- Raw Light Field、angular views、深度视差和重聚焦结果来自同一模拟状态。
- 单文件 HTML，无外部运行依赖，可在线访问或离线打开。
- 当前重构是用于解释原理的 shift-and-sum 教学模型，不等同于真实仪器标定后的定量三维反卷积。

### 本地使用

下载 `index.html`，使用现代浏览器直接打开即可。

---

## English

This interactive tutorial introduces the principles of light field imaging for researchers, students, and beginners. The current chapter focuses on conventional microlens-array light field microscopy and uses one shared simulation state to connect the Raw Light Field image, angular views, depth-dependent parallax, and digital refocusing.

### Live tutorial

https://ethanzhao9.github.io/lfm-interactive-lab/

### Tutorial sections

1. **Optical Ray Geometry**: Understand how spatial position and propagation direction jointly describe a recorded ray.
2. **Raw Light Field Image**: See how a 2D camera sensor records spatial and angular information together.
3. **Pixel Rearrangement**: Extract angular views by collecting the same within-microlens pixel from every microlens.
4. **Parallax and Depth**: Use the angle-dependent separation of two beads at different depths to see how disparity encodes depth.
5. **Digital Refocusing**: Reverse-shift, align, and average angular views to generate refocused slices and a focal stack at candidate depths.

### Features

- Chinese and English interface switching.
- Interactive sample position, spatial sampling, angular sampling, and imaging parameters.
- Raw Light Field data, angular views, depth disparity, and refocusing results derived from one shared simulation state.
- A self-contained HTML file with no external runtime dependencies; it works online and offline.
- The reconstruction is an explanatory shift-and-sum teaching model, not a quantitatively calibrated 3D deconvolution of a physical instrument.

### Run locally

Download `index.html` and open it directly in a modern browser.

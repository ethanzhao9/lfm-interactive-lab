# Light-field Microscope Interactive Lab

一个面向科研人员和初学者的光场显微成像交互教程。

通过五个步骤直观理解：

1. 空间坐标与角度坐标如何共同描述一条光线；
2. Raw 光场图中的微图像阵列从何而来；
3. 如何通过 pixel rearrangement 得到 angular views；
4. 不同视角之间的视差如何编码深度；
5. 如何通过 shift-and-sum 数字重聚焦形成 focal stack。

## 在线访问

发布后可通过 GitHub Pages 直接访问：

https://ethanzhao9.github.io/lfm-interactive-lab/

## 说明

- 单文件 HTML，无外部依赖，可离线运行。
- 所有 Raw、angular views、EPI、重聚焦切片和 MIP 均来自同一模拟状态。
- 当前重构属于可解释的 shift-and-sum 教学模型，不是 wave-optics 3D deconvolution。

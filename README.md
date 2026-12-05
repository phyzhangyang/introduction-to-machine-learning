# 机器学习简介

张阳，河南师范大学。使用 Codex 辅助制作的交互式教学课件。

## 在线课程

- [课程首页](https://phyzhangyang.github.io/introduction-to-machine-learning/)
- [第一课：神经网络](https://phyzhangyang.github.io/introduction-to-machine-learning/lessons/01-neural-networks.html)

首页是多课程目录，目前第一课已完成，第二、第三课为主题待定的占位。

第一课以 Higgs 质量计算为例，从拟合、损失函数和梯度下降过渡到神经网络。数学字体、数据和交互均已嵌入课件 HTML，课件也可以单独离线打开。

## 文件结构

- `index.html`：课程目录首页。
- `lessons/01-neural-networks.html`：第一课的完整交互课件。
- `.nojekyll`：直接发布静态文件。

新增课程时，在 `lessons/` 中添加新的课件，并更新首页对应课程入口。更新已有课程时替换相应 HTML 文件。

## 本地修改与发布

默认只在本地修改；只有张阳明确要求同步网站时才上传。更新本地文件不会自动发布。

GitHub Pages 使用 `main` 分支根目录；向该分支推送后自动更新网站。

## 参考与声明

- [3Blue1Brown：神经网络图文](https://www.3blue1brown.com/lessons/neural-networks/)
- 第一课中的详细物理设置、数值来源与数学说明保存在各页讲者备注中。
- KaTeX 及其字体的许可说明随课件 HTML 保留。

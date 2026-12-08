# 机器学习简介

张阳，河南师范大学。使用 Codex 辅助制作的交互式教学课件。

## 课程入口

- [课程首页](https://phyzhangyang.github.io/introduction-to-machine-learning/)
- [第一课：神经网络](lessons/01-neural-networks.html)
- [第二课：反向传播（定稿）](lessons/02-backpropagation.html)
- [第三课：KAN（定稿）](lessons/03-kan.html)
- [第四课：符号回归（定稿）](lessons/04-symbolic-regression.html)

首页是多课程目录。第一课“神经网络”已完成；第二课“反向传播”已定稿，共18页；第三课“KAN”已定稿，共35页；第四课“符号回归”已定稿，共31页。

第一课以 Higgs 质量计算为例，从拟合、损失函数和梯度下降过渡到神经网络。数学字体、数据和交互均已嵌入课件 HTML，课件也可以单独离线打开。

## 文件结构

- `index.html`：课程目录首页。
- `lessons/01-neural-networks.html`：第一课的完整交互课件。
- `lessons/02-backpropagation.html`：第二课反向传播定稿，共18页，含链式法则、逐参数梯度、梯度互动、样本平均及训练中的梯度问题。
- `lessons/03-kan.html`：第三课 KAN 定稿，含 KA 表示、从零次到三次的样条基函数、递推构造与样条插值，以及 Higgs 拟合结果对比。
- `lessons/04-symbolic-regression.html`：第四课符号回归定稿，共31页，含表达式树、公式搜索与 Higgs 预测结果比较。
- `.nojekyll`：直接发布静态文件。

新增课程时，在 `lessons/` 中添加新的课件，并更新首页对应课程入口。更新已有课程时替换相应 HTML 文件。

## 本地修改与发布

默认只在本地修改；只有张阳明确要求同步网站时才上传。更新本地文件不会自动发布。

GitHub Pages 使用 `main` 分支根目录；向该分支推送后自动更新网站。

## 参考与声明

- [3Blue1Brown：神经网络图文](https://www.3blue1brown.com/lessons/neural-networks/)
- 第一课中的详细物理设置、数值来源与数学说明保存在各页讲者备注中。
- KaTeX 及其字体的许可说明随课件 HTML 保留。

第三课参考 [Hello, KAN!](https://kindxiaoming.github.io/pykan/intro.html)、[The Annotated KAN](https://alexzhang13.github.io/blog/2024/annotated-kan/) 与原始论文；技术示意图采用原生绘制，第3页背景图使用用户提供的素材，数值来自第一课的 FeynHiggs 数据。

第四课参考 [gplearn 教程](https://gplearn.readthedocs.io/en/stable/intro.html)、[PySR](https://pysr.ai/) 与 [FFX](https://github.com/ffx-org/ffx)。实际实验为自行实现的受限字典搜索，沿用第三课的点、划分和基线权重。

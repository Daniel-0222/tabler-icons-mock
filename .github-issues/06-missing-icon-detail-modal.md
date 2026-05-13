### 描述

点击图标后没有弹出详情弹窗，无法查看图标的详细信息或复制代码。

### 复现步骤

1. 打开应用首页
2. 点击图标网格中的任意一个图标

### 期望行为

点击图标后应弹出一个详情弹窗（modal），包含以下内容：
- 图标名称（如"Icon home"）
- 组件名称、Unicode 编码、HTML class 标签
- Category 分类和 Added 版本信息
- 图标大尺寸预览
- "Copy SVG code"按钮（蓝色主按钮）、"Download SVG"按钮、"Download PNG"按钮
- 代码标签页：SVG、JSX、Data URI、React、React Native、Vue、Preact、Webfont、SCSS、Solid JS、Svelte
- 带语法高亮的代码展示区域和复制按钮
- CUSTOMIZE 区域（Style 切换和 Stroke 滑块）
- "Similar illustrations"推荐区域

### 实际行为

没有图标可点击，也没有详情弹窗功能。

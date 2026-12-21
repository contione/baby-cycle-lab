# AGENTS.md instructions for D:\AI\baby-cycle-lab

## 项目约定

这是 Baby Cycle Lab 的独立静态实验项目。用户提出创建奶娃骑自行车的 HTML、SVG 动画或以模型标签再测一次时，使用本项目的版本归档流程。

### 从空白开始

- 每个新版本都要独立设计奶娃、自行车、场景和动画，不读取、截图、复制或反推旧版本页面与 SVG。
- 运行 `rtk proxy python tools/experiment.py new "模型名"` 创建草稿。脚本按 Asia/Shanghai 记录真实开工时间。
- 只编辑 `draft.html` 中的 EDIT 区域。保留模板外壳、页眉、样式、控件和元数据结构。

### 编辑范围

- `heading`、`name`、`description`、`plate` 写简短的中英文标题与中文说明。
- `svg` 从空白画布手写原创内联 SVG，默认画布为 `0 0 1200 530`。主体需完整位于中央 `640 × 530` 范围，手机端使用 `280 0 640 530`。
- `motion` 实现 `draw(t)` 和 `layoutScene(small)`。所有运动使用模板时钟，不能新增循环、定时器或独立 CSS/SMIL 动画。draw 必须返回模拟骑行距离。
- 每个版本页都保留完整的版本选择器。由 `finish` 自动同步历史页面的选择器。

### 验证与 GitHub Pages

1. 预览草稿，检查桌面与窄屏、连续运动、暂停、调速、重启和减少动态效果。
2. 运行 `rtk proxy python tools/experiment.py finish` 归档版本。
3. 运行 `rtk proxy python tools/experiment.py check` 检查首页、版本清单、路径和选择器。
4. 页面必须是自包含 HTML、CSS、SVG、JavaScript。根目录的 `index.html`、`.nojekyll` 和 `versions/` 可直接用于 GitHub Pages。
5. 需要提交或推送时使用 Git 命令，并在完成后核对工作区状态。

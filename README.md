# Baby Cycle Lab

一个无依赖的静态 HTML/SVG 动画实验归档站，主题是奶娃骑自行车。每个版本都是独立 HTML，支持离线打开和 GitHub Pages。

## 项目结构

- `index.html` 是最新版本首页
- `versions/` 保存不可覆盖的历史版本
- `versions.json` 是唯一版本清单
- `templates/experiment.html` 是统一页面外壳
- `tools/experiment.py` 负责创建草稿、归档版本和同步选择器
- `AGENTS.md` 记录项目协作约定

## 实验流程

在项目根目录运行：

```powershell
rtk proxy python tools/experiment.py new "模型名称"
```

只编辑新生成的 `draft.html` 中六个 EDIT 区域。完成 SVG 与动画后运行：

```powershell
rtk proxy python tools/experiment.py finish
rtk proxy python tools/experiment.py check
```

页面会记录 Asia/Shanghai 的测试时间。模型标签是实验记录，不代表独立验证了后端模型身份。

## 本地预览

```powershell
rtk proxy python -m http.server 4173
```

打开 <http://localhost:4173/>，检查桌面和移动尺寸下的动画、暂停、速度、重启、历史链接和减少动态效果。

## GitHub Pages

将仓库推送到 GitHub 后，在仓库设置中选择 GitHub Pages，来源选择 `Deploy from a branch`，分支选择 `main`，目录选择 `/ (root)`。项目已包含 `.nojekyll`，无需构建步骤。

首次版本使用当前实验标签 `gpt-6.3-astra`，后续可在创建草稿时替换为新的模型标签。

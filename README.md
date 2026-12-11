# christmas-tree-v17.6

一个纯前端、单文件的圣诞树页面（Canvas 粒子渲染），打开 `index.html` 即可运行，无需构建、无依赖。

## 效果

- 由 2800+ 发光粒子构成的圆锥形圣诞树，缓慢自转
- 金色灯串沿螺旋缠绕，树顶为旋转的八角星
- 飘雪、星空闪烁、地面光晕
- 交互：拖动旋转 / 滚轮缩放 / 点击撒星
- 自适应手机与桌面，DPR 高清渲染

## 本地预览

```bash
# 方式一：直接双击 index.html
# 方式二：起个静态服务
python -m http.server 8080
```

## 部署到 GitHub Pages

1. 新建仓库并推送本目录
2. 仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`
3. 稍等 1 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

## 自定义

| 想改的地方 | 位置 |
| --- | --- |
| 主标题 / 副标题 | HTML 里 `.overlay` 的 `h1`、`p` |
| 树高、底部半径 | JS 常量 `TREE_H`、`TREE_R` |
| 粒子数量、灯串圈数 | `buildTree()` 里的 `COUNT`、`TURNS` |
| 旋转速度 | `spin` |
| 配色 | `GREENS`、`WARMS` 数组 |
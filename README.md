<div align="center">

# inbounds-snake

**A zero-dependency GitHub contribution snake that strictly stays inside the 53×7 grid.**

English · [简体中文](#-中文说明)

[![MIT License](https://img.shields.io/badge/License-MIT-1d4ed8?style=flat-square)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B%20stdlib%20only-0d7a52?style=flat-square)](./generate_snake.py)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./examples/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./examples/snake-light.svg" />
  <img alt="inbounds-snake preview" src="./examples/snake-light.svg" />
</picture>

</div>

---

## Why?

Popular contribution snake generators allow the snake to step outside the 53×7 grid into the empty margin when turning around at edges. **inbounds-snake** fixes that:

- **Strictly in-bounds**: Every single frame is asserted to satisfy `0 <= x < cols` and `0 <= y < 7` — the snake never steps outside the contribution squares.
- **Zero dependencies**: Pure Python 3 standard library (`urllib`, `json`, `collections`).
- **Light & dark themes out of the box**: Generates matching rounded-card SVGs for both GitHub Light Mode and GitHub Dark Mode.
- **Reusable GitHub Action**: Drop directly into your profile repository workflow.

---

## Quick Start (GitHub Actions)

Add `.github/workflows/snake.yml` to your `<username>/<username>` profile repository:

```yaml
name: Generate inbounds contribution snake

on:
  schedule:
    - cron: "0 6 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Jelly-RayTian/inbounds-snake@main
        with:
          github_user_name: ${{ github.repository_owner }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
          out_dir: dist
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Then embed it in your profile `README.md`:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/<username>/<username>/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/<username>/<username>/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake" src="https://raw.githubusercontent.com/<username>/<username>/output/github-contribution-grid-snake.svg" />
</picture>
```

### Run Locally

```bash
GITHUB_USER=Jelly-RayTian OUT_DIR=dist python3 generate_snake.py
```

---

## 🇨🇳 中文说明

很多 GitHub 贡献贪吃蛇在贴边掉头时会跑到 53×7 灰色格子外面，看起来像“穿模”。**inbounds-snake** 是一个**严格不越界的修复版贪吃蛇生成器**：

- **严格在 53×7 格子内寻路**：每一帧都通过边界断言检查（`0 <= x < cols` 且 `0 <= y < 7`），小蛇永远不会踏出贡献格半步。
- **零第三方依赖**：纯 Python 标准库实现，支持 GitHub GraphQL API 与公开贡献页自动降级。
- **原生浅色 / 暗黑双主题**：一键输出适配 GitHub 浅色与暗黑模式的圆角卡片 SVG，并附带底部同步进度条。
- **开箱即用的 GitHub Action**：直接按上面的 YAML 配置引入 `Jelly-RayTian/inbounds-snake@main` 即可使用。

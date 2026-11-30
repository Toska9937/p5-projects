# p5.js 所有小样统一仓库

所有 p5.js 生成艺术小样放在 `generative_sketches/` 子目录下，每个小样独立子文件夹，包含：

```
sketch-name/
├── index.html
├── sketch.js
├── README.md       # 概念 + 逻辑 + 运行方式 + 迭代方向
└── assets/         # 如有需要
```

## 小样清单

| # | 名称 | 技术要点 | 状态 |
|---|------|----------|------|
| 01 | procedural-flowers | L-System 递归 + Perlin Noise | ✅ 可运行 |
| 02 | _（待做） | | 🟡 |

## 通用运行方式

```bash
# 方式1：直接浏览器打开 index.html

# 方式2：VS Code Live Server 插件
# 方式3：任意 HTTP server
npx serve .
python -m http.server 8080
```

## 统一规范
- **纯原生 JS + p5.js CDN**，不引入额外 npm 依赖
- 所有 canvas 自适应窗口（windowResized 回调）
- 颜色/尺寸/数量等参数集中在 setup 函数头部，方便迭代
- README 必须包含：概念、代码逻辑、运行方式、迭代方向

---

**用途**：作品集项目二 + 技术入门练习
**最终交付**：GitHub Pages 嵌入可运行 Demo + 作品集文档

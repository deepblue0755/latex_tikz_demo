# 工程师的长期知识资产分层模型 — REV003

输出一份彩色 PDF，共两页：第一页中文，第二页英文。使用 standalone 自动裁切图形边界，不使用固定 A4 页面。保留上一版的五层模型，省略重复解释图例和箭头文字，避免拥挤。

## 文件组织

- `main.tex`：文档入口、字体、页面顺序。
- `model_layout.tex`：唯一的 TikZ 节点、颜色、相对布局、箭头实现。
- `content_zh.tex` / `content_en.tex`：仅语言内容。
- `Makefile`：编译、预览、清理。

布局采用 `below=... of ...`、`fit`、命名节点锚点与 `|-` 投影，不使用绝对坐标。`\LayerGap` 定义节点边缘之间的 6 mm 间距；`\SideGap` 定义趋势箭头列与最宽节点的横向间距。

## 编译

需要 XeLaTeX、TikZ、standalone、xeCJK、fontspec，以及 Liberation Sans 和 Noto Sans CJK SC 字体。Debian 可安装 texlive-xetex、texlive-latex-extra、texlive-pictures、texlive-lang-chinese、fonts-liberation、fonts-noto-cjk；预览另需 poppler-utils。

```sh
make
make preview
make help
make clean
```

输出：`build/knowledge_asset_model.pdf`。两张 PNG 预览也输出在 `build/`。

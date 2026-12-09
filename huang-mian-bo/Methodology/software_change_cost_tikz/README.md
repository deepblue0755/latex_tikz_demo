# 不同行业的软件变更成本构成

REV 1.0 — 2026-12-09

使用 XeLaTeX + TikZ 生成单页彩色矢量图。比例来自对话中的概念性示意，非实测统计数据。

## 编译

依赖：GNU Make、XeLaTeX、LaTeX standalone/fontspec/xeCJK/TikZ 宏包、Noto Sans CJK SC 和 DejaVu Sans 字体。

```sh
make
make help
make clean
```

输出：`build/software_change_cost.pdf`。所有编译产物均在 build 顶层目录，无 dist 或黑白模式。

## 维护

`main.tex` 是唯一图形源码。修改四条 `\CostBar` 的五项百分比即可调整数据（每组应合计 100）。各段宽度由百分比与 `\PercentUnit` 计算，图形元素通过 TikZ positioning 的命名节点锚点相对布局。颜色与样式集中在文件开头。

类别顺序：代码开发、技术验证、系统确认、合规证据、部署与风险。

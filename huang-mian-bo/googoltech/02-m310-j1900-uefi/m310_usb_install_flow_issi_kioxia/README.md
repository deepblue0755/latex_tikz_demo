# M310 U盘镜像烧录与存储物料识别流程

## 依赖

- XeLaTeX（含 ctex、TikZ、standalone、Fandol 字体）
- GNU Make
- Poppler（pdftoppm）

Debian 12 可安装：

```sh
sudo apt install make texlive-xetex texlive-lang-chinese texlive-latex-extra poppler-utils
```

Noto Sans CJK SC 可选，存在时使用，否则使用 Fandol。

## 编译

```sh
make                    # 彩色 PDF + 600 DPI PNG
make COLOR_MODE=bw      # 黑白 PDF + 600 DPI PNG
make pdf                # 仅 PDF
make png                # 生成 PNG（必要时先生成 PDF）
make clean              # 清理 build 目录
```

输出均在 `build/` 下。彩色文件名为 `m310_usb_install_flow.pdf` 和
`m310_usb_install_flow.png`，黑白版本带 `_bw` 后缀。

PNG 转换使用 `pdftoppm -png -r 600 -f 1 -l 1 -singlefile`，
`-singlefile` 避免添加页码后缀。PDF 与 PNG 主文件名一致。

## 布局与识别规则

- 节点使用 positioning 或基于命名节点的相对偏移布局；连线仅用水平、垂直方向。
- 镜像版本以 20260304 为分界（包含该版本的更新镜像兼容两种存储物料）。
- 容量单位为字节；两种容量来自需求输入，并非对所有 eMMC 型号的通用判据。
- 旧镜像停在分区阶段时优先排查铠侠兼容性问题；也应注意其他故障原因。

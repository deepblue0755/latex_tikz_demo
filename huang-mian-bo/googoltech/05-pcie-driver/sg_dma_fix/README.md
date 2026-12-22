# N150 SG DMA：Patch 04 前后流程对比（REV001）

## 编译

依赖 XeLaTeX、fontspec、TikZ/PGF、geometry、xcolor、ifthen；
字体为 Noto Sans CJK SC 与 DejaVu Sans Mono。

```sh
make                 # 默认彩色
make COLOR_MODE=bw    # 纯黑白，白底黑框
make both             # 两种输出
make clean
```

生成文件位于 build/。两个 PDF 各恰好两页，A4 横向：
第 1 页为 Patch 03 基线，第 2 页为 Patch 04。
main.tex 统一管理颜色与样式，figures/before.tex 和 figures/after.tex
分别独立维护流程，节点与连接点采用相对定位。

## 适用范围与证据

- 对比的是 N150、单通道 FPGA（dma_num == 0）下的 SG DMA
  read/write ioctl 路径；Direct DMA、多通道 FPGA、卸载恢复没有展开。
- 依据 Patch 03 / Patch 04 的实际源码，既画 Non-block 也画 Block。
- Patch 03 已经修正 unmap entry count；Patch 04 改动重点是释放时机与所有权。
- Patch 04 后 Debug dmesg(2).log：TO_DEVICE 与 FROM_DEVICE 各一条，
  两次均出现 MAP → START → DMA IRQ (status=0x00000009) →
  UNMAP_BEGIN → UNMAP_DONE，所给片段没有 DMAR fault。
  UNMAP_DONE 仅表示 dma_unmap_sg() 返回，随后还会 unpin 和 kfree。
- 对两份累计测试输出按出现顺序逐条恢复 1024 字节并核对完整 SHA256：
  Commit Count 265 的四组数据中第 1、3、4 组完全一致；
  第 2 组回读全零（1021 个字节不同，写 SHA256 前缀 24dfce6732062a86，
  读前缀 5f70bf18a0860070）。仅凭 Commit Count 不能确认这条记录
  是否来自最新 Patch 04 构建，不能把四组全部判为通过。
  最后一组 1024 字节完全一致，SHA256 为
  00d8e0e429dd5e60288860325e262c74ebeb559229e7579e6ee3d56c4f571cbd。
- Release 非阻塞写回读成功为用户报告；没有把上述 Debug 日志
  当作 Release 运行证据。仍需长期回归与异常停止机制确认。
- 图示为代码逻辑与因果关系，不是实测纳秒级时序。IRQ 可能在非阻塞
  ioctl 返回前或后到达，工作队列释放不依赖用户轮询。

## 版本历史

| Revision | Date | Changes |
|---|---|---|
| REV001 | 2026-12-22 | 两页流程对比图，统一彩色/纯黑白模式，记录最新验证证据及限制。 |

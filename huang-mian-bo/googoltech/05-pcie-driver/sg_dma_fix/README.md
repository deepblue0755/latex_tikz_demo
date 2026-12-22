# N150 SG DMA：Patch 04a 前后流程对比（REV002）

## 编译

依赖 XeLaTeX、fontspec、TikZ/PGF、geometry、xcolor、ifthen；
字体为 Noto Sans CJK SC 与 DejaVu Sans Mono。

```sh
make                 # 默认彩色
make COLOR_MODE=bw    # 纯黑白，白底黑框，虚线仍可辨识
make both             # 两种输出
make clean
```

PDF 都在 build/，A4 横向三页：

1. Patch 03（Patch 04 之前）：原 SG DMA 资源释放流程，保持原版对比基线。
2. Patch 04a：按通道延迟清理，Block / Non-block / IRQ-Worker 三泳道。
3. Patch 04 → 04a：逐通道数据结构、IRQ 位图分发、通道状态及整卡异常。

main.tex 统一管理颜色、样式、文档版本。figures/ 下每页一个独立
TikZ 源文件，节点和连线采用相对定位。

## 适用范围与源码依据

- 对照 Patch 03、Patch 04、Patch 04a 实际代码，重点为
  driver/PCIE/altera_dma.c 和 altera_dma.h：
  gt_dma_managed_completion()、gt_dma_channel_count()、
  gt_dma_reserve_channel()、gt_dma_managed_transfer()、dma_irq()、
  gt_dma_cleanup_work()、gt_dma_release_channel()、
  gt_dma_fail_card()、gt_dma_completion_snapshot()。
- N150 单通道 FPGA（dma_num == 0，ch0）及七通道 FPGA
  （dma_num == ALTERA_DMA_CHANNEL_NUM == 7，ch0–6）才启用新机制。
  J1900 等其他平台保持原路径。N150 其他拓扑仍不支持非阻塞 SG DMA，
  沿用 Patch 04 的保护性拒绝。
- 每通道的 submit_mutex、state、cleanup_work、blocking_owner 与
  sgmap[ch]、ev_dma[ch]、dma_waitq[ch] 配合；设备级 dma_state_lock
  保护共享的状态转换和最终启动以及 IRQ 状态读取、应答。
- 七通道 A1 位图沿用原硬件定义：16–22 与 24–30 位合并为 7 位掩码；
  无错误且 bit 0 有效时，只有掩码命中并且 ACTIVE 的通道被调度清理。
  第 3 页 A1 = 0x40020001 是构造示例，非硬件采集值。
- 启动前失败可回滚；启动后超时、信号、停止不解除未确认完成的映射。
  late IRQ 能清理 ACTIVE（无整卡错误等前提）。bit 8 错误优先，
  整卡置 dma_failed，所有 ACTIVE 转 FAILED 并保留资源。
  已进入 CLEANUP 的工作已获完成确认，仍可继续。
- SG 可跨通道并发；Direct DMA 使用相同状态机但无 SG 映射，
  由于共用 start register，暂按整卡独占管理。
- ev_dma[ch] 是事件标志，不是 request ID；快照不是为多个应用
  同时共享同一通道提供请求级匹配的机制。应用应独占使用通道。
- 图示表示逻辑与因果关系，不是实测纳秒级时序。IRQ 可能在
  Non-block ioctl 返回前后到达；Worker 不依赖用户轮询。
- 图中未展开卸载停止/drain 和 Direct DMA 参数与缓冲区保护的具体调用链；
  不含 Patch 05 的后续变化。

## 验证证据与限制（承接 REV001）

- Patch 03 已经修正 unmap entry count；Patch 04 改动重点是释放时机与所有权。
- Patch 04 后 Debug dmesg(2).log：TO_DEVICE 与 FROM_DEVICE 各一条，
  两次均出现 MAP → START → DMA IRQ (status=0x00000009) →
  UNMAP_BEGIN → UNMAP_DONE，所给片段没有 DMAR fault。
  UNMAP_DONE 仅表示 dma_unmap_sg() 返回，随后还有 unpin 和 kfree。
- 对此前累计测试输出按出现顺序还原 1024 字节并核对 SHA256：
  Commit Count 265 的四组数据中第 1、3、4 组完全一致；
  第 2 组回读全零（1021 字节不同）。仅凭 Commit Count 不能确认该条
  记录来自最新 Patch 04 构建，因此不能把四组全部判为通过。
  最后一组 1024 字节完全一致，SHA256 为
  00d8e0e429dd5e60288860325e262c74ebeb559229e7579e6ee3d56c4f571cbd。
- Release 非阻塞写回读成功是用户对 Patch 04 的报告，不是 Patch 04a 的
  七通道硬件验证。Patch 04a 图依据源码，多通道并发、硬件完成语义、
  异常与长期回归仍需现场验证。

## 版本历史

| Revision | Date | Changes |
|---|---|---|
| REV001 | 2026-12-22 | 两页流程对比图，彩色/纯黑白双模式，记录 Patch 04 验证结果与限制。 |
| REV002 | 2026-12-22 | 以 Patch 04a 更新后图；保留 Patch 03 对照基线，增加一页多通道 IRQ 分发与资源所有权。 |

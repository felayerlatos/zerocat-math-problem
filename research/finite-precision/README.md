# 研究主线：近似计算与通信复杂度

*Research focus: approximation and communication complexity*

这四份英文工作稿是下一阶段的阅读入口。每篇 PDF 都可以单独在 GitHub 打开，不用下载压缩包。

1. [One bit less](./Budget.pdf)：少发比特与平均错误率。
2. [The three-quarter threshold](./Agreement.pdf)：近似二次预测的正确率阈值。
3. [A finite template for cheap predictions](./Transfer.pdf)：五位精度的有限模板。
4. [The price of a quadratic answer](./Communication.pdf)：承诺通信与全域二次扩张。

## 2026-12-22 · 两问的后续结果 / Follow-up results

- **模 64 能否超过 17/32？能。** [六位见证 · Lean](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/blob/c5f5f8a114e980d4890e1ca5f5fe904a020ed0b0/workbench/proofs/SixTransfer.lean) 达到 69/128，甚至用不到第二个坐标。这只证明可达，不证明最优。另见[七位有限博弈](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/blob/c5f5f8a114e980d4890e1ca5f5fe904a020ed0b0/workbench/papers/TransferSeven.pdf)：一维 33/64，从二维起 1061/2048（书面归约和整数复核）。
- **少发三位能否把极限平均错率降到 1/3 以下？不能。** [Three bits less](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/blob/c5f5f8a114e980d4890e1ca5f5fe904a020ed0b0/workbench/papers/ThreeBits.pdf) 在均匀输入、单向预测最高位、相对同一个扩张的精确通信量少发三位的条件下给出紧界。不是所有扩张都能达到；只有部分步骤已用 Lean 复核。

At six bits an explicit strategy beats 17/32. At seven bits two coordinates suffice for the finite game. In the one-way prediction problem the sharp limiting average error with a three-bit saving against the same extension is 1/3. [Download the papers and replay kit](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/releases/tag/workbench-20261222).

These are AI-assisted working papers, not peer reviewed. See the [versioned release](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/releases/tag/sketches-v1.0) and the [complete eight-paper guide](https://github.com/felayerlatos/arithmetic-tensor-geometry-notes/blob/4f113fcda726331b623901684f4f54d1475d7199/sketches/README.md) for sources, verification materials, and the scope of the Lean checks.

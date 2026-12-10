### Hi, I'm cycle-in

Reproducibility-first ML & quantum ML engineer. I take published results —
classical or quantum — and make them verifiable end-to-end on modest
hardware: preregistered evaluation protocols, multi-seed benchmarks with
honest error bars, full experiment ledgers, and postmortems when things
crash.

- **[nbfnet-low-vram-reproduction](https://github.com/cycle-in/nbfnet-low-vram-reproduction)** —
  a single 6 GB mining GPU reproduces the official NBFNet (NeurIPS 2021)
  4×V100 result on FB15k-237 (test MRR 0.4178 vs official 0.415), with
  bit-exact audit reruns, 76,002 released per-query ranks, SHA256-manifested
  checkpoints and a 0xC0000005 crash postmortem. Includes two upstream
  torchdrug fixes (#269, #270) found along the way.
- **[butterfly-reproduction](https://github.com/cycle-in/butterfly-reproduction)** —
  independent reproduction of Butterfly on-hardware QNN training
  (arXiv:2606.03517): layerwise training, RBS butterfly circuits, exact
  32-qubit pairing algebra (stronger than the paper's MPS approximation),
  n=8/n=16 multi-seed benchmarks matched against the paper, and a
  translation-correctness check of the 16q/32q circuits on a real
  superconducting chip (Origin Wukong).

**中文**：复现优先的 ML / 量子机器学习工程师。做的是把论文结果（经典或量子）
在普通硬件上变成端到端可验证的东西：预注册评估协议、多种子基准 + 诚实的
误差棒（包括把单种子的"超越"修正为多种子的"匹配"）、全程实验台账、崩溃
事故复盘。两个公开仓库：NBFNet 低显存复现（单张 6GB 矿卡对齐官方 4×V100
数字，含崩溃取证与逐查询审计数据）与 Butterfly 量子训练复现（层式训练、
精确 32 比特配对代数、真机翻译正确性验证）。

Interests: reproducible ML & QML / deterministic evaluation / low-VRAM
training recipes / real-hardware noise validation / crash forensics

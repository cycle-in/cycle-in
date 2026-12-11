### Hi, I'm cycle-in

**Reproducibility-first ML & quantum ML engineer.** I take published results — classical or quantum — and make them verifiable end-to-end on modest hardware: preregistered evaluation protocols, multi-seed benchmarks with honest error bars, full experiment ledgers, and postmortems when things crash.

**Track record** — numbers against the original source, not vibes:

| Project | Result vs. source | Audit trail |
| --- | --- | --- |
| [nbfnet-low-vram-reproduction](https://github.com/cycle-in/nbfnet-low-vram-reproduction) | NBFNet (NeurIPS 2021) on FB15k-237: test MRR **0.4178** vs official **0.415**, on a single 6 GB mining GPU — **~1/20 of the official 4×V100 memory** | bit-exact audit reruns · 76,002 per-query ranks released · SHA256-manifested checkpoints · 0xC0000005 crash postmortem · 2 upstream torchdrug fixes ([#269](https://github.com/DeepGraphLearning/torchdrug/pull/269), [#270](https://github.com/DeepGraphLearning/torchdrug/pull/270)) |
| [butterfly-reproduction](https://github.com/cycle-in/butterfly-reproduction) | Butterfly on-hardware QNN training ([arXiv:2606.03517](https://arxiv.org/abs/2606.03517)): multi-seed results match the paper; **exact 32-qubit simulation via pairing algebra — stronger than the paper's MPS approximation** | own real-amplitude simulator + adjoint gradients (zero quantum SDK deps) · RBS→2CNUM decomposition residual ~2e-13 · translation-correctness check of 16q/32q circuits on the **Origin Wukong** superconducting chip |
| [qelm-reproduction](https://github.com/cycle-in/qelm-reproduction) | QELM ([arXiv:2603.13005](https://arxiv.org/abs/2603.13005), IBM): Table I hyperparams exact; NARMA memory breakpoint lands exactly at L+1 = N/2; **three-scale real-hardware validation (N=4/8/16) on Origin Wukong, raw data released** | eigentask NSR ordering 1-local<2-local holds at all three scales · per-sample checkpointing + incremental resume · pre-submission simulator cross-validation gate · machine-time ledger (220 auditable jobs) |

**How I work**: preregister the protocol before running · n-seed mean ± std, never single-seed claims — I once observed "first beats classical" on one seed, it fell back into the noise band under multi-seed, and the repo says so · everything reruns from a fresh clone (`run_tests.py`, 60+ assertions in butterfly) · failures get postmortems, not silence.

**Interests**: reproducible ML & QML · deterministic evaluation · low-VRAM training recipes · real-hardware noise validation · crash forensics

**中文**：复现优先的 ML / 量子机器学习工程师。把论文结果（经典或量子）在普通硬件上变成端到端可验证的东西：预注册评估协议、多种子基准 + 诚实的误差棒（包括把自己单种子的"超越"修正为多种子的"匹配"）、全程实验台账、崩溃事故复盘。三个公开仓库：NBFNet 低显存复现（约 1/20 显存对齐官方 4×V100 数字，含崩溃取证与逐查询审计数据）、Butterfly 量子训练复现（32 比特精确模拟强于论文口径，真机验证电路翻译正确性）与 QELM 量子储备池复现（NARMA 记忆上限崩点精确复现，本源悟空三规模真机验证 + 原始数据发布）。

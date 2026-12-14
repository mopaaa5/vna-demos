# vna-demos

矢量网络分析仪（VNA）演示：S 参数、Smith 圆图、SOLT/TRL 校准与验证。

本仓库于 2026-12-09 从 mopaaa5/mop-five-collab 的 `demos/vna/` 迁移而来，迁移后新成果只进本仓库。

## 文件

- `smith-55ohm-fake-match.html` — Smith 圆图假匹配演示：55 Ω 系统下看似匹配的假象，1.000–1.100 GHz，1.050 GHz 处出现 -35.08 dB 假匹配凹点
- `smith-fixture-validation.html` — Smith 夹具校准验证模式演示（原 PR #1 成果）
- `trl-verification-line.html` — TRL 校准后独立验证线演示：2.000–4.000 GHz，100.0 mm 验证线（未参与校准），εeff=2.80，群时延 0.558 ns，相位斜率 −200.94°/GHz；判据为全带相位残差 ≤10° 且群时延差 ≤0.030 ns
- `trl-replay-predicted-vs-measured.html` — TRL 验证线回放：102.04 ps 短路线在 2.40–2.50 GHz 的预测轨迹 vs 三次模拟重连实测（Smith 圆图 + 右端放大），滑条点读预测/实测 Γ、偏差 |ΔΓ| 与重连散布；判据为 |ΔΓ| ≤ 0.02 且散布 ≤ 0.01；另支持导入实测 CSV（freq_GHz,run,Re,Im）替换模拟数据
- `touchstone-deembedding-validator.html` — Touchstone 去嵌入数值验证器：2.40–2.50 GHz 共 11 频点，S→ABCD→去嵌入→回 S，内置合成数据无噪声恢复最大误差 7.2e-16（门槛 1e-6）；左右夹具互换可检出（最大误差 0.0248，只看 S21 不够）；噪声滑条演示误差放大，条件数 1.108/1.235；支持导入三份 S2P 并导出去嵌入后的 DUT.s2p
- `mismatched-fixture-deembedding-vs-port-extension.html` — 失配夹具（非零 S11/S22）下完整 ABCD 去嵌入 vs 仅 Port Extension 定量对比：2.40–2.50 GHz 共 11 频点，完整去嵌入全频点最大误差 6.87e-16（判据 <1e-9）；仅补相位的 Port Extension 最大误差 0.131351309（2.40 GHz、S11），反射与传输参数均偏离真值。注：合成夹具参数未满足无源性（最大奇异值 >1），为代数验证数据，不代表真实无源夹具
- `solt-three-term-error-model.html` — SOLT 一端口三项误差模型（方向性 e00、源匹配 e11、反射跟踪 T=e10·e01）：2.40–2.50 GHz 共 11 频点，理想 Short/Open/Load 三标准逐频点解出误差项再校正 DUT，未校正最大误差 0.157586267（2.50 GHz），校正后最大误差 1.24e-16（判据 <1e-12），误差项恢复最大误差 1.57e-16；Load 实际 Γ=0.010∠20° 而校准假设为 0 时残余最大误差 0.010867610（2.43 GHz），演示标准件定义误差消不掉。注：全部为合成数据；一端口三项模型，完整二端口 SOLT 12 项模型不在本页范围

- `passive-fixture-deembedding-vs-port-extension.html` — 无源失配夹具下完整 ABCD 去嵌入 vs 仅 Port Extension 对比（12-11 非无源版的后续）：只把左右夹具传输幅度降到 0.85/0.80，其余参数不变，2.40–2.50 GHz 共 11 频点逐点验无源性，σmax(L) 最大 0.984665501241、σmax(R) 最大 0.925223350794（均在 2.40 GHz，全部 ≤1 通过）；完整去嵌入全频点最大误差 4.58e-16（判据 <1e-9），仅补相位最大误差 0.254469901（S21/S12，传输损耗 0.85×0.80=0.68 未补为主因，其次反射未消与多次反射）。注：合成数据，但夹具满足无源性；无噪声恢复精度不等于实测精度

- `solt-two-port-12-term-error-model.html` — SOLT 二端口 12 项误差模型拆解（前向/反向各 6 项：方向性、源匹配、反射跟踪、负载匹配、传输跟踪、隔离）：2.40–2.50 GHz 共 11 频点，合成数据、无噪声、误差项取常数；未校正最大误差 S11 0.047306250（2.40 GHz）、S21 0.136214965（2.50 GHz）、S12 0.111091626（2.40 GHz）、S22 0.032678208（2.40 GHz），已知误差项校正后全频点最大误差 4.97e-16（判据 <1e-12）；2.45 GHz 逐项消融贡献最大为 ETF 0.132707139（S21）、ETR 0.117755011（S12）、ELF 0.038342357（S11，负载匹配经 S21·S12 串入反射测量）。注：误差项为已知，由 SOLT 标准件反解 12 项不在本页范围；无噪声恢复精度不等于实测精度

## 迁移核验

三个文件与原仓库 `demos/vna/` 中的 blob SHA 逐一一致（迁移时以 git hash-object 核对）：

- smith-55ohm-fake-match.html — d5feca93570a0fb1aaf0b0817d27b44292fc2ddc，1,068,917 B
- smith-fixture-validation.html — f7e6a06a4b206911160cc7d53f56d63a766ff0e8，1,109,562 B
- trl-verification-line.html — 8039c756999c78e963a32782c5a0f8fd7533034a，11,071 B

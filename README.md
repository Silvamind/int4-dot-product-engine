# 16nm Block-Scaled INT4 Dot Product Engine for AI Accelerators

AI accelerators compute a dot product for each entry in a matrix product. Using four-bit weights and activations can speed up bandwidth-limited inference by reducing data movement. Block scaling lets each group use its own range, an approach also used in floating-point formats such as [NVIDIA’s NVFP4](https://developer.nvidia.com/nvfp4).

I designed a 32-element signed INT4 datapath with two levels of scaling and a final BF16 conversion. Folding the computation over eight cycles reduced the multiplier count from 32 to 4. With clock gating, operand isolation, and selective reset, the optimized design used 55.5% less area after synthesis.

Evaluation Metric = Power × Total Latency × Area = Total Energy × Area

| Optimization stage | Baseline | Optimized | Metric reduction |
|:---|---:|---:|---:|
| [Pre-layout architecture](#pre-layout-architecture-optimization) | 8.34 (32 multipliers) | 6.19 (4 multipliers) | 25.8% |
| [Post-layout PPA](#post-layout-ppa-optimization) | 10.98 (65% utilization) | 9.19 (80% utilization) | 16.3% |

<p align="center">
  <a href="innovus-layout.png"><img src="innovus-layout.png" width="500" alt="Routed four-lane INT4 dot product engine in Innovus"></a>
</p>

## Pre-Layout Architecture Optimization

I started with 32 parallel multipliers feeding a reduction tree. The baseline accepted a new pair of input vectors every cycle, giving it an initiation interval (II) of 1 and a latency of 2 cycles. It used the least energy per dot product of all eight configurations, 3.52 pJ, but also occupied the most area, 1,183.1 µm².

My first eight-way folded design cut the area in half, but energy per dot product more than tripled. As a result, the evaluation metric rose from 8.34 to 13.71. To make folding worthwhile, I needed to reduce switching during the extra cycles.

| Pre-layout design | II | Cell area (µm²) | pJ/dot | Evaluation Metric ↓ |
|:---|---:|---:|---:|---:|
| 32 parallel multipliers | 1 | 1,183.1 | 3.52 | 8.34 |
| 4 shared multipliers | 8 | 592.6 | 11.57 | 13.71 |
| + Clock gating and operand isolation | 8 | 592.9 | 5.93 | 7.03 |
| + Selective reset | 8 | 526.4 | 5.88 | 6.19 |

### Datapath folding

I tested 16, 8, and 4 multipliers by spreading each dot product over 2, 4, and 8 cycles, respectively. With four multipliers, one compute cycle handles exactly one group of four input pairs. Although the arithmetic units could be reused, the clock network continued to drive registers whose data changed only once per dot product.

### Clock gating and operand isolation

The accumulator needs every partial sum, while the BF16 converter only needs the last one. I therefore held the converter’s sum input at zero during the first seven accumulation cycles. I also gated the input and output register banks so they only clocked when loading new data. The [clock tree report](clock_tree.rpt) shows two integrated clock gates.

The revised design added one cycle of latency while keeping II at 8. Energy fell 48.7%, from 11.57 to 5.93 pJ per dot product. This was the first four-lane configuration to outperform the baseline on the energy–area metric.

### Selective reset

Each new operation overwrites the input registers, and the first group starts from a zero sum. I removed resets from those datapath registers while retaining them on the control and output paths. This saved another 66.5 µm² and brought the metric down to 6.19, the lowest of the [eight runs](architecture_sweep.csv).

<details>
<summary>Compare all eight pre-layout runs</summary>

| Multipliers | II | Variant | Latency (cycles) | Cell area (µm²) | pJ/dot | Evaluation Metric ↓ |
|---:|---:|:---|---:|---:|---:|---:|
| 32 | 1 | Baseline | 2 | 1,183.1 | 3.52 | 8.34 |
| 16 | 2 | Folded | 3 | 850.2 | 6.09 | 10.35 |
| 16 | 2 | Gated | 4 | 847.7 | 5.50 | 9.33 |
| 8 | 4 | Folded | 5 | 686.9 | 8.16 | 11.22 |
| 8 | 4 | Gated | 6 | 687.5 | 5.41 | 7.44 |
| 4 | 8 | Folded | 9 | 592.6 | 11.57 | 13.71 |
| 4 | 8 | Gated | 10 | 592.9 | 5.93 | 7.03 |
| 4 | 8 | Gated, selective reset | 10 | 526.4 | 5.88 | 6.19 |

</details>

## From 4-bit inputs to BF16

Each input vector has a 4-bit shared exponent and eight groups of four signed INT4 values. Each group also carries a 1-bit micro-exponent. Because the four products in a group share the same scale, I can add them before shifting and use a single shifter for the group.

1. Multiply and scale. Each cycle, the four multipliers feed a 10-bit sum. The two micro-exponents determine whether to shift that sum left by 0, 1, or 2 bits.
2. Accumulate exactly. The accumulator combines eight scaled partial sums. The largest possible result is 32 × (−8) × (−8) × 4 = 8,192. A signed 14-bit accumulator would miss it by one, so I used 15 bits.
3. Convert once. After the eighth group, the converter normalizes the sum, applies the shared scale of 2<sup>E<sub>A</sub> + E<sub>B</sub> − 15</sup>, and rounds to BF16 using round-to-nearest, ties-to-even.

Each 4-bit multiplier has only four partial-product rows, so I expected the extra logic for Booth recoding to offset much of the area saved by reducing the row count. The design also met the 2 ns target without a custom adder. I therefore used Verilog arithmetic operators and let Design Compiler select the implementation.

## Post-Layout PPA Optimization

After synthesis, I took the eight-way folded design through placement, clock tree synthesis, and routing. Its four multiplier lanes process 32 input pairs over eight cycles. I kept II = 8 and the clock period at 2 ns while varying target placement utilization in Innovus.

### Energy vs. Frequency

In an earlier comparison, standard-Vt cells used less dynamic energy per cycle than low-Vt cells near 500 MHz. At lower frequencies, leakage energy per cycle rose more sharply for the low-Vt design. At 525 MHz, the closest point to my 500 MHz target, the standard-Vt design used 15.5% less total energy per cycle (0.481 vs. 0.569 pJ) for a 2.0% increase in area, so I chose standard-Vt cells for synthesis.

| Standard Vt | Low Vt |
|:---:|:---:|
| [![Standard-Vt energy per cycle versus frequency](standard-vt-energy.png)](standard-vt-energy.png) | [![Low-Vt energy per cycle versus frequency](low-vt-energy.png)](low-vt-energy.png) |

### APR Utilization

I used the same workload across the [utilization sweep](utilization_sweep.csv) to compare routed core area and PrimeTime power estimates.

| Target utilization | Core area (µm²) | Setup WNS (ns) | Power (mW) | Evaluation Metric ↓ |
|---:|---:|---:|---:|---:|
| 65% | 810.3 | +0.663 | 0.4233 | 10.98 |
| 70% | 752.9 | +0.684 | 0.4146 | 9.99 |
| 75% | 702.2 | +0.673 | 0.4181 | 9.40 |
| 80% | 659.2 | +0.628 | 0.4353 | 9.19 |

Power was lowest at 70% utilization. I chose 80% because the reduction in core area outweighed the increase in power. Compared with the 65% run, the final core occupied 18.6% less area and the metric fell 16.3%, from 10.98 to 9.19.

### Physical Implementation Overhead

For the same four-lane design, the evaluation metric rose from 6.19 after synthesis to 9.19 after routing. The synthesized cells occupied 526.4 µm². The routed core occupied 659.2 µm², including space between cells. At 80% target utilization, 526.4 ÷ 0.80 gives a first estimate of 658.0 µm², close to the final floorplan.

Estimated energy also rose from 5.88 to 6.97 pJ per dot product. Post-route power analysis accounts for the implemented clock tree, added buffers, and interconnect parasitics. The [PrimeTime power report](power.rpt) attributed 26% of final power to the clock network. Quantifying how much clocking contributed to the increase would require a comparable pre-layout breakdown.

<details>
<summary>Compare pre-layout and post-layout metric calculations</summary>

| Stage | Total energy | Area | Evaluation Metric (µJ·µm²) |
|:---|:---|---:|---:|
| After synthesis | 11,760 pJ | 526.4 µm² | 11,760 × 526.4 × 10⁻⁶ ≈ 6.19 |
| After routing | 0.4353 mW × 32,010 ns ≈ 13,934 pJ | 659.2 µm² | 13,934 × 659.2 × 10⁻⁶ ≈ 9.19 |

The 32,010 ns figure is the elapsed time for the entire simulation. The first result takes 20 ns.

</details>

## Post-Layout Timing and Verification

At the selected utilization, the final layout passed Calibre DRC and LVS. Innovus reported no setup or hold violations, with worst-case slack of [+0.628 ns for setup](post_route_setup.summary) and [+0.044 ns for hold](post_route_hold.summary). The [PrimeTime timing excerpt](timing_paths.rpt) shows three register-to-output paths.

<p align="center">
  <img src="layout.png" width="448" alt="Final layout of the four-lane INT4 dot product engine">
</p>

I then simulated the routed netlist in QuestaSim with SDF delays. All 2,000 BF16 results matched the reference bit for bit, and the reset check passed.

![QuestaSim post-layout waveform showing the vector inputs, BF16 result bits, and error counters across the 32.01 µs run](waveform.png)

At 500 MHz, the first result takes 10 cycles (20 ns). With continuous input, the engine then delivers one 32-element dot product every 8 cycles (16 ns), equivalent to 62.5 million dot products per second.

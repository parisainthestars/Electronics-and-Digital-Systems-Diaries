# Differential Amplifier Analysis and Simulation

**Electronics II** · Parisa Mohammadi

I analyzed two BJT differential amplifiers and compared my calculations with simulations in **NodeSim**. I wanted to see how far I could push the first amplifier before its output started to clip, and how much gain I would give up to get a wider linear input range in the second.

[Read the full report in Persian (PDF)](Electronics2_Checked.pdf)

## 1. Output clipping in a multistage amplifier

<p align="center">
  <img src="plots/amplifier-schematic.jpg" width="720" alt="Multistage BJT amplifier with a differential input pair Q1 and Q2 and an output at the emitter of Q8.">
  <br>
  <em>Figure 1. Multistage differential amplifier in NodeSim. The two inputs drive Q1 and Q2, and the output is taken at the emitter of Q8.</em>
</p>

I calculated the DC operating point and small-signal gain, then applied a **10 kHz** sine wave. As I increased the input amplitude, the positive peaks flattened first. I traced this to **Q7** entering saturation. The largest symmetric output swing was about **9.89 V peak-to-peak**.

<p align="center">
  <img src="plots/output-clipping.jpg" width="720" alt="Three output waveforms showing a sine wave, clipping at the positive peaks, and clipping at both peaks.">
  <br>
  <em>Figure 2. Output at 10 kHz for differential input peaks of 160 µV, 300 µV, and 1,000 µV, from top to bottom.</em>
</p>

## 2. Gain and linearity in a differential pair

I swept one input from −0.8 V to +0.8 V while grounding the other. I ran the sweep twice, first with a **120 Ω resistor** in each emitter branch and then with both resistors shorted.

The resistors widened the linear input range by about **10 times**. The trade-off was a drop in differential gain from **216.7 V/V to 40.5 V/V**.

I also checked how well the circuit rejected signals shared by both inputs and how a resistor mismatch affected its **common-mode rejection ratio (CMRR)**.

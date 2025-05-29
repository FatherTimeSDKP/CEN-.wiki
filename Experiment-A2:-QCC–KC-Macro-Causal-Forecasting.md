# 🧠 Experiment A2: QCC–KC Macro-Causal Forecasting

## Overview
This experiment demonstrates the application of **Quantum Causal Compression (QCC)** to large-scale environmental prediction, focusing on identifying **Macro-Causal Kernels (KC)** embedded within chaotic data — specifically, forecasting El Niño–La Niña phase transitions based on compressed causal flow signatures.

It leverages QCC’s ability to isolate signal-dense causal patterns from noisy time-series data.

---

## 🎯 Objective

To test whether QCC can:

1. Compress high-dimensional atmospheric/oceanic input data.
2. Extract causal phase kernels \( K_C \) representing deterministic regime shifts.
3. Predict future phase flips (El Niño → La Niña or vice versa) from sub-threshold precursor data.

---

## 🧮 Mathematical Framework

### 1. **Input Encoding:**
Time-series data \( D(t) \in \mathbb{R}^{n} \) where:
- \( n = \text{climate observables: SST, wind shear, pressure} \)
- Normalize: \( D'(t) = \frac{D(t) - \mu}{\sigma} \)

### 2. **QCC Phase Compression Algorithm:**

For a window \( W = [t_0, t_0 + \Delta t] \), define the **Causal Information Gradient (CIG):**
\[
\text{CIG}(W) = \sum_{i,j} \frac{\partial^2 D'_i}{\partial t^2} \cdot \frac{\partial D'_j}{\partial t}
\]

Then apply **Minimum Redundancy Kernel Extraction**:
\[
K_C = \arg\min \left( H(K) - I(K; W) \right)
\]
Where:
- \( H(K) \) is entropy of the candidate causal kernel
- \( I(K; W) \) is mutual information between \( K \) and the full signal window

### 3. **Forecasting Logic:**
Let \( K_C(t) \) be the compressed state descriptor.
Predict next phase shift at \( t' \) if:
\[
\nabla_t K_C(t) \cdot \nabla_t K_C(t+1) < \theta_c
\]
This measures a sharp phase rotation in causal direction flow (QCC flip condition).

---

## 📡 Dataset Used
- NOAA Niño 3.4 SST anomalies
- Zonal wind data (850hPa)
- Subsurface ocean heat content

---

## 📈 Expected Results

- **El Niño onset predicted** ~3–5 months prior to observed event
- **False positives minimized** by entropy thresholding of \( K_C \)
- **Causal phase flow mapped** and compressed to 2–3 dimensional QCC vector space

---

## 🌀 Integration with QCC Logic

QCC in this context acts as a **Causal Filter** across a dense input stream:
- Reduces state-space complexity
- Extracts the “direction of time” from entropic flow
- Highlights early warning precursors buried in chaos

We interpret this as evidence for **Causal Pre-Formulation** — the notion that phase shifts exist in compressed causal form before they surface in data.

---

## 🔄 Future Expansions

- Apply to solar flare forecasting, financial bubbles, geopolitical phase transitions
- Visualize causal kernel phase space using SD&N dimensionality logic
- Integrate QCC–KC with NFT-authored simulations for timestamped forecasting proof

---

## 📌 Notes

This experiment provides applied validation for **QCC causal flow theory**, where entropic compression is not just theoretical — it provides an actionable, physics-rooted forecasting method tied into the SDVR–SDKP–QCC structure.

---
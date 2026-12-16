# Analog Front End (AFE)

The analog front end conditions the microvolt-to-millivolt differential signal from a pair of surface electrodes into a level the NI USB-6009 DAQ can read.

<!-- Add the signal-path block diagram and the full schematic -->
![AFE signal path](../../docs/images/afe_block_diagram.png)

## Signal path

1. **Differential input**: high-impedance input from the electrode pair
2. **Instrumentation amplifier (AD620)**: first differential gain stage and common-mode rejection
3. **High-pass filter**: 2nd-order Sallen-Key; removes DC offset, baseline drift and motion artefact
4. **Low-pass filter**: 2nd-order Sallen-Key; limits bandwidth and acts as the anti-aliasing filter
5. **Main gain stage**: non-inverting amplifier
6. **Output**: to the DAQ analog input

A **driven-reference (DRL) circuit** feeds an inverted copy of the common-mode voltage back to the reference electrode to reduce mains pickup.

All resistor and capacitor values are from the **E12 series**.

## Design calculations

### (a) Instrumentation amplifier (AD620)

$$G_{IA} = 1 + \frac{49.4\,\text{k}\Omega}{R_G}$$

With $R_G = 1\,\text{k}\Omega$: **$G_{IA} \approx 50.4$**

### (b) High-pass filter (unity-gain Sallen-Key, TL074)

$$f_{HP} = \frac{1}{2\pi \sqrt{R_1 R_2 C_1 C_2}}, \qquad Q_{HP} = \frac{\sqrt{R_1 R_2 C_1 C_2}}{R_1 (C_1 + C_2)}$$

$R_1 = 56\,\text{k}\Omega$, $R_2 = 110\,\text{k}\Omega$, $C_1 = C_2 = 100\,\text{nF}$
→ **$f_{HP} = 20.3\,\text{Hz}$, $Q_{HP} = 0.70$**

### (c) Low-pass filter (unity-gain Sallen-Key, TL074)

$$f_{LP} = \frac{1}{2\pi \sqrt{R_1 R_2 C_1 C_2}}, \qquad Q_{LP} = \frac{\sqrt{R_1 R_2 C_1 C_2}}{C_2 (R_1 + R_2)}$$

$R_1 = 33\,\text{k}\Omega$, $R_2 = 18\,\text{k}\Omega$, $C_1 = 22\,\text{nF}$, $C_2 = 10\,\text{nF}$
→ **$f_{LP} = 440\,\text{Hz}$, $Q_{LP} = 0.709$**

### (d) Main gain stage (non-inverting)

$$G_{MA} = 1 + \frac{R_2}{R_1} = 1 + \frac{15\,\text{k}\Omega}{1.5\,\text{k}\Omega} = 11$$

**Overall gain:** $50.4 \times 11 \approx 554$ (≈ 55 dB)

A 1 mV input gives ≈ 0.55 V at the output, and a strong 5 mV contraction gives ≈ 2.8 V. Both stay inside the ≈ ±3.5 V output swing available on ±5 V rails.

### (e) Driven reference (DRL)

$R_{13} = 1\,\text{M}\Omega$, $R_{14} = 100\,\text{k}\Omega$ → ratio = 10. The megohm series resistance also limits the current that can flow into the subject.

## Summary

| Stage | Components (E12) | Result |
|---|---|---|
| Instrumentation amp | $R_G$ = 1 kΩ | G = 50.4 |
| High-pass filter | 56 kΩ, 110 kΩ, 100 nF × 2 | 20.3 Hz, Q = 0.70 |
| Low-pass filter | 33 kΩ, 18 kΩ, 22 nF, 10 nF | 440 Hz, Q = 0.709 |
| Main amplifier | 1.5 kΩ, 15 kΩ | G = 11 (overall ≈ 554) |
| DRL | 1 MΩ, 100 kΩ | Ratio = 10 |

## Reference

The AFE architecture follows D. Demarchi and B. Lorenzo, *"Low Power Long Term sEMG Monitoring Modular System."*

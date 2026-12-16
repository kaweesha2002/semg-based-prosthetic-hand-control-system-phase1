# Power Supply (±5 V from a single 12 V battery)

Every AFE stage shares one analog ground, and at microvolt input levels any noise on the supply rails looks the same as signal. This module generates clean, symmetric ±5 V rails from **one** 12 V battery.

<!-- Add the schematic / simulation screenshot -->
![Power supply schematic](../../docs/images/power_supply.png)

## Architecture

```
12 V battery ──┬──► LM7805 ─────────────────────► +5 V
               │
               └──► ICL7660 (inverter) ──► −12 V ──► LM7905 ──► −5 V
                    10 µF pump + 10 µF reservoir
```

- **Decoupling on every regulator:** 100 µF electrolytic ∥ 100 nF ceramic at the input, 22 µF electrolytic ∥ 100 nF ceramic at the output
- **Simulated rails:** +5.01 V, −11.8 V (inverter output), −5.02 V

## Why ±5 V?

| Reason | Detail |
|---|---|
| sEMG is bipolar | The signal swings around 0 V, so no mid-supply virtual ground is needed |
| Headroom | Gain ≈ 554 maps 1–5 mV to ≈ 0.55–2.8 V, inside the ≈ ±3.5 V output swing |
| Parts | The AD620 and TL074 both support dual-supply operation |
| DAQ | The NI USB-6009 has ground-referenced inputs, so no level shifting is needed |
| Lower than ±9/±12 V | Less regulator dissipation, longer battery life, and a lower maximum voltage in a circuit connected to the body |
| Linear regulators + battery | No switching noise in the 20–440 Hz band, and isolation from mains |

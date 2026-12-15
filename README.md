# lead-acid-battery-comsol-thermal
Electrochemical-thermal multiphysics model of a lead-acid cell in COMSOL: C-rate and temperature (-10 to 70 °C) discharge studies, with and without heat transfer coupling.
## Effect of temperature on discharge (isothermal)

**Conditions:** capacity 6.2 Ah, constant discharge current 5 A (~0.8C), 1800 s
(~40% of capacity). Current applied at the positive lug, ground at the negative lug.
Temperature held constant at -10, 25 and 70 °C.

| Temperature | Initial voltage (V) | Voltage at 1800 s (V) | Voltage drop (V) |
|---|---|---|---|
| -10 °C | 2.0039 | 1.8252 | 0.1787 |
| 25 °C | 2.0839 | 1.9405 | 0.1434 |
| 70 °C | 2.1027 | 1.9465 | 0.1562 |

**Observations**
- At -10 °C the cell starts about 80 mV lower than at 25 °C, and the voltage drop
  over 1800 s is about 35 mV larger (0.1787 V vs 0.1434 V). This is consistent with
  lower electrolyte conductivity and diffusivity and slower kinetics in the cold.
- 25 °C and 70 °C end within about 6 mV of each other at 1800 s.

### Figure 3: Voltage vs time at different temperatures (isothermal)
<img width="1003" height="621" alt="image" src="https://github.com/user-attachments/assets/80ba036f-fc04-4952-a702-80022bbef105" />

## Coupled electrochemical-heat transfer model

All outer surfaces are thermally insulated (adiabatic, no convection or radiation),
so all generated heat raises the cell temperature. This gives the upper limit of
self-heating.

| Temperature | Voltage at 1800 s, coupled (V) | Voltage at 1800 s, isothermal (V) | Difference |
|---|---|---|---|
| -10 °C | 1.8677 | 1.8252 | +42.5 mV |
| 25 °C | 1.9437 | 1.9405 | +3.2 mV |
| 70 °C | 1.9458 | 1.9465 | -0.7 mV |

**Observations**
- Self-heating is largest in the cold cell (about 6.4 °C rise in 1800 s, vs about
  2.8 °C at 25 °C and 1.9 °C at 70 °C). The higher resistance at low temperature
  generates more heat, and the warming lowers the resistance.
- This recovers about 42 mV at -10 °C, but the effect is small at 25 °C and
  negligible at 70 °C.
- The temperature is highest near the lugs (terminals) and lowest at the far
  bottom of the plates.
- Because the cell is adiabatic, these results are a best case. A real cell losing
  heat to cold surroundings would warm up less.

### Figure 4: Temperature rise vs time at 5 A
<img width="863" height="499" alt="image" src="https://github.com/user-attachments/assets/c643ea34-026c-46a4-9125-39ef453f639a" />

### Figure 5: Temperature distribution in the cell at 1800 s
<img width="1079" height="423" alt="image" src="https://github.com/user-attachments/assets/236d771e-7b4d-44ab-b341-32ad65bb46ff" />

### Figure 6: Voltage vs time, coupled mode
<img width="863" height="508" alt="image" src="https://github.com/user-attachments/assets/0bd9abdf-5f8b-425c-85f6-2753fa002714" />

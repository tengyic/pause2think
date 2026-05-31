# Trait Manipulation Protocol — Detailed Examples

## Example 1: Automatic Shoe Polisher

### User Input
> "I want a shoe polisher that works silently, costs under $60, and doesn't use brushes."

### Stage A: Trait Extraction

```
- category: hardware
- core_function: apply cleaning action to shoe surface without manual labor
- constraints:
  - noise: 30 dB (estimated from "silently")
  - cost: 60 USD
  - NO brush contact (explicitly stated)
- usp: silent & brushless
- reference_product: none
```

### Stage B: Reference Product Analysis

When user says "like X but with Y", extract baseline traits from X:

Example for "like a hair dryer":
```
Subsystems:
- Electric heating element (power ~1500 W, temperature ~80°C)
- DC motor with fan (RPM ~8000, airflow ~2 m³/min)
- Plastic casing (weight ~500 g)
- Handle with switch
```

### Stage C: Trait Modification Example

```
Baseline shoe polisher:
- Subsystem A: DC motor (speed 100 rad/s), attached to brush (bristle stiffness X)
- Subsystem B: chassis, handle, power switch

User: "without brushes, use ultrasonic cleaning"
→ Subtract brush → remove bristle stiffness, brush rotational contact.
→ Add ultrasonic principle: vibrating plate at 40 kHz, amplitude 10 µm, power 30 W.
→ Unit conversion: 40 kHz = 40000 Hz (canonical), 10 µm = 1e-5 m.
→ Recalculate noise: ultrasonic is near-silent → fits noise constraint.
```

## Example 2: Hands-Free Hand Dryer

### User Input
> "I want a device that dries my hands without air blowers, something compact, like a towel but automatic."

### Stage A: Extraction
```
- category: hardware
- core_function: dry wet hands
- constraints:
  - NO air blower
  - compact size
- reference: "like a towel" (absorption-based)
- usp: towel-like gentleness + automation
```

### Stage B: Reference Trait Retrieval
A towel works by absorbing water. Its key trait: high-surface-area hydrophilic material that wicks moisture.

### Stage C: First-Principles Divergence
To dry hands without air:
1. (a) Absorbent roller that rotates against skin
2. (b) Infrared radiation to evaporate water
3. (c) Reusable desiccant gel cartridge

### Trait Addition
```
Remove: fan and heating element (blower subsystem)
Add: rotating drum covered with microfiber
  - roller diameter: 0.05 m
  - rotation speed: 10 rad/s
  - power: 50 W for motor + PTC heater for regeneration
```

### Validation
- Physics: Capillary action and evaporation feasible
- Cost: Microfiber rollers cheap
- Engineering: Can be built with small motor
- Compactness: Fits constraint

## SI Unit Conversion Reference

| Quantity | Common Unit | SI Equivalent | Conversion Factor |
|----------|-------------|---------------|-------------------|
| Length | inch | m | 1 in = 0.0254 m |
| Length | foot | m | 1 ft = 0.3048 m |
| Mass | pound (lb) | kg | 1 lb = 0.453592 kg |
| Mass | ounce (oz) | kg | 1 oz = 0.0283495 kg |
| Force | pound-force (lbf) | N | 1 lbf = 4.44822 N |
| Pressure | psi | Pa | 1 psi = 6894.76 Pa |
| Pressure | atm | Pa | 1 atm = 101325 Pa |
| Pressure | bar | Pa | 1 bar = 100000 Pa |
| Power | horsepower (hp) | W | 1 hp = 745.7 W |
| Energy | BTU | J | 1 BTU = 1055.06 J |
| Temperature | °F | K | K = (°F + 459.67) × 5/9 |
| Rotational speed | RPM | rad/s | 1 RPM = 0.10472 rad/s |
| Volume | gallon (US) | m³ | 1 gal = 0.00378541 m³ |
| Volume | fluid ounce | m³ | 1 fl oz = 2.95735e-5 m³ |

## Canonical SI Unit Set

| Physical Quantity | Canonical SI Unit |
|-------------------|-------------------|
| Length | meter (m) |
| Mass | kilogram (kg) |
| Time | second (s) |
| Electric current | ampere (A) |
| Temperature | kelvin (K) |
| Amount of substance | mole (mol) |
| Luminous intensity | candela (cd) |
| Plane angle | radian (rad) |
| Frequency | hertz (Hz) |
| Force | newton (N) |
| Pressure | pascal (Pa) |
| Energy | joule (J) |
| Power | watt (W) |
| Electric potential | volt (V) |
| Electric resistance | ohm (Ω) |

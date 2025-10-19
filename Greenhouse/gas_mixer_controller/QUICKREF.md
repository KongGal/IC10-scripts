# Greenhouse Gas Mixer - Quick Reference

## Target Atmosphere
- **Pressure:** 110 kPa
- **Nitrogen:** 72.5% (0.725)
- **Oxygen:** 22.5% (0.225)
- **CO2:** 2% (0.02)

## Device Wiring
| Device | IC10 Slot | Property Read/Write |
|--------|-----------|---------------------|
| Gas Sensor | d0 | Pressure, RatioOxygen, RatioNitrogen, RatioCarbonDioxide |
| O2 Vent | d1 | On (0 or 1) |
| N2 Vent | d2 | On (0 or 1) |
| CO2 Vent | d3 | On (0 or 1) |
| Passive Vent (optional) | d4 | On (0 or 1) |

## Configuration Values (edit in program)
```
targetPressure = 110 kPa
pressureDeadband = 0.5 kPa
ratioDeadband = 0.005 (0.5%)
minToggleTicks = 20 (~2 seconds)
```

## Control Logic
1. If pressure < 109.5 kPa: open vents for low gases
2. If pressure > 110.5 kPa: close all vents (passive removes excess)
3. If pressure 109.5–110.5 kPa: fine-tune by gas ratios

## Common Adjustments
- **Too much oscillation:** Increase deadbands
- **Too slow:** Decrease minToggleTicks, reduce deadbands
- **Pressure creeps high:** Check passive vent threshold (105 kPa)
- **One gas dominates:** Check tank pressures, adjust flow rates

## MIPS Assembly Concepts in IC10
| MIPS Concept | IC10 Equivalent |
|--------------|-----------------|
| Registers ($t0, $s0) | r0–r28 with alias names |
| Branch (beq, blt) | bne, blt, bgt, etc. |
| Jump (j, jr) | j label |
| Load/Store | l (load), s (set) |
| Immediate ops | move, add, sub, mul, div |
| Labels | start:, loop:, etc. |
| No function calls | Direct jumps, no stack |

## IC10 Instructions Used
- `alias` - name a register or device
- `move` - load immediate value
- `l` - load property from device
- `s` - set property on device
- `add`, `sub`, `mul`, `div` - arithmetic
- `blt`, `bgt`, `bne`, `blez` - conditional branches
- `slt`, `sgt`, `sgtz` - set if less/greater
- `j` - unconditional jump
- `sleep` - delay (seconds)

## Quick Start
1. Wire devices to IC10 (d0=sensor, d1=O2, d2=N2, d3=CO2)
2. Copy `greenhouse_controller.ic10` into IC10 chip editor
3. Verify aliases match your wiring
4. Run and observe pressure/ratios stabilize
5. Tune deadbands if oscillating

## Testing Checklist
- [ ] Gas sensor shows valid pressure and ratios
- [ ] Each vent responds to On command (test manually first)
- [ ] Passive vent opens at ~105 kPa
- [ ] Room starts near 0 kPa (empty)
- [ ] Pressure rises toward 110 kPa
- [ ] Gas ratios approach 72.5% / 22.5% / 2%
- [ ] Vents don't toggle rapidly (chattering)
- [ ] Passive vent removes excess when > 105 kPa

## Debugging
| Symptom | Check |
|---------|-------|
| Error on run | Device aliases (d0, d1, d2, d3) match wiring |
| No vents open | Sensor readings valid? Power connected? |
| Pressure > 110 kPa | Passive vent working? Opens at 105 kPa? |
| Wrong gas mix | Verify each vent connects to correct tank |
| Rapid toggling | Increase minToggleTicks and deadbands |

## File Structure
```
stationeers/
├── greenhouse_controller.ic10  # Main program (paste into IC10 chip)
├── README.md                    # Full documentation
└── QUICKREF.md                  # This quick reference
```

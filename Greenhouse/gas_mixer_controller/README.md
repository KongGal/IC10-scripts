# Greenhouse Gas Mixer - IC10 Controller

## Overview
This IC10 program controls three active vents (O2, N2, CO2) to maintain ideal greenhouse atmosphere:
- **Target Pressure:** 110 kPa
- **Target Mix:** 72.5% N2, 22.5% O2, 2% CO2
- **Passive Vent:** Opens at 105 kPa to create circulation

## Requirements
- 1x IC10 Housing (Integrated Circuit chip holder)
- 1x Gas Sensor (provides Pressure, RatioOxygen, RatioNitrogen, RatioCarbonDioxide as floats)
- 3x Active Vents (digital control, connected to O2/N2/CO2 supply tanks)
- 1x Passive Vent (mechanical, opens at 105 kPa) - optional IC control
- Power supply for all devices

## Wiring Instructions

### 1. Gas Sensor → IC10
Connect your gas sensor to **d0** (device slot 0) on the IC10 housing.

The program reads these properties from the sensor:
- `Pressure` (kPa)
- `RatioOxygen` (float, 0.0–1.0)
- `RatioNitrogen` (float, 0.0–1.0)
- `RatioCarbonDioxide` (float, 0.0–1.0)

### 2. Active Vents → IC10
- **O2 Vent** → **d1** (device slot 1)
- **N2 Vent** → **d2** (device slot 2)
- **CO2 Vent** → **d3** (device slot 3)

Each vent is controlled via its `On` property (0 = closed, 1 = open).

### 3. Passive Vent (Optional)
If you want IC control of the passive vent:
- Uncomment the passive vent lines at the bottom of the program
- Connect passive vent to **d4**
- Otherwise, use a mechanical passive vent that opens at 105 kPa (no IC connection needed)

### 4. Power
Ensure all devices and the IC10 housing have power.

## Installation Steps

1. **Build the IC10 housing** in-game and insert an IC10 chip.
2. **Wire all devices** as described above (use data cables).
3. **Open the IC10 chip editor** in the housing.
4. **Copy and paste** the contents of `greenhouse_controller.ic10` into the editor.
5. **Verify device aliases** match your wiring:
   ```
   alias gasSensor d0   # Your gas sensor
   alias ventO2 d1      # O2 active vent
   alias ventN2 d2      # N2 active vent
   alias ventCO2 d3     # CO2 active vent
   ```
6. **Save and run** the program.

## Configuration / Tuning

Edit these values at the top of the program to tune behavior:

```ic10
move targetPressure 110      # Target room pressure (kPa)
move pressureDeadband 0.5    # Tolerance around target pressure (kPa)
move ratioDeadband 0.005     # Tolerance for gas ratios (0.5%)
move minToggleTicks 20       # Min time between vent toggles (~2 sec)

move targetN2 0.725          # 72.5% nitrogen
move targetO2 0.225          # 22.5% oxygen
move targetCO2 0.02          # 2% CO2
```

### Tuning Tips
- **Oscillation/Chattering:** Increase `pressureDeadband` (try 1.0) and `ratioDeadband` (try 0.01).
- **Slow response:** Decrease `minToggleTicks` (try 10) or reduce deadbands.
- **One gas dominates:** Check tank pressures are similar. If one vent has much higher flow, you may need to implement PWM (pulse-width modulation) control.
- **Pressure too high:** Verify passive vent is working (opens at 105 kPa). Check that it's not blocked.

## How It Works

### Control Algorithm
1. **Read sensors** every second (1 tick = ~0.1 sec, sleep 1 = 1 second).
2. **Calculate partial pressures** for each gas: `partial = roomPressure × ratio`.
3. **Determine desired vent states:**
   - If **room pressure < target - deadband**: Open vents for gases below their target partial.
   - If **room pressure > target + deadband**: Close all vents (let passive vent remove excess).
   - If **within deadband**: Fine-tune by comparing each gas's partial pressure to its target.
4. **Apply outputs** with minimum toggle time protection (prevents rapid on/off cycling).

### Safety
- If sensor readings are invalid (pressure ≤ 0 or all ratios = 0), all vents close immediately.
- Minimum toggle time prevents vent wear from rapid cycling.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| All vents stay closed | Check sensor wiring and power. Verify sensor shows valid readings. |
| Pressure keeps rising | Verify passive vent is installed and working. Check it opens at 105 kPa. |
| One gas ratio is always wrong | Check that gas tank has enough supply. Verify vent is connected to correct gas line. |
| Vents toggle rapidly | Increase `minToggleTicks` and `pressureDeadband`. |
| IC10 shows error | Check device aliases match your wiring (d0, d1, d2, d3). |

## Testing

### Initial Test (Manual Verification)
1. Start with empty room (near 0 kPa).
2. Run the program and watch the room pressure rise.
3. Observe which vents open (you should see N2 vent open most often, O2 occasionally, CO2 rarely).
4. Pressure should stabilize around 110 kPa.
5. Check gas ratios on the sensor display.

### Monitor Progress
Use an in-game console or display to monitor:
- Room pressure (should approach 110 kPa)
- Gas ratios (should approach 72.5% / 22.5% / 2%)
- Vent states (watch for rapid toggling = needs tuning)

## Advanced: Adding Tank Monitoring

To prevent vents from opening when supply tanks are empty, add tank pressure sensors:

```ic10
alias tankO2 d4
alias tankN2 d5
alias tankCO2 d6

# Before apply_vents section, add:
l tempCalc tankO2 Pressure
blt tempCalc 500 close_o2  # If O2 tank < 500 kPa, close O2 vent
l tempCalc tankN2 Pressure
blt tempCalc 500 close_n2
l tempCalc tankCO2 Pressure
blt tempCalc 500 close_co2
j continue_normal

close_o2:
move desiredO2 0
close_n2:
move desiredN2 0
close_co2:
move desiredCO2 0
continue_normal:
```

## MIPS-Inspired Design Notes

This IC10 program follows MIPS assembly principles:
- **Registers:** All working values stored in registers (r0–r28).
- **Branches:** Conditional jumps (`blt`, `bgt`, `bne`) mimic MIPS branch instructions.
- **No stack:** Direct register usage, no function calls (IC10 doesn't have native stack).
- **Labels:** Clear jump targets (`start`, `pressure_low`, `apply_vents`, etc.).
- **Aliases:** Named registers improve readability (like MIPS conventions).

## License
Public domain. Use freely in your Stationeers builds.

## Credits
Created for greenhouse automation in Stationeers. Inspired by MIPS assembly design patterns.

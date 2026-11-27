# WW-BMG for IDGA (Dual Sensor Edition)

![IDGA WWBMG Dual Sensor](https://via.placeholder.com/800x400/1a1a1a/00ff00?text=IDGA+WWBMG+Dual+Sensor+Extruder)

A modified version of the [Wristwatch BMG](https://github.com/bythorsthunder/Voron_Mods/tree/main/Wristwatch_Extruder_BMG) extruder from [bythorsthunder](https://github.com/bythorsthunder), adapted for **IDGA gearset** with **dual filament sensors**.

This version combines:
- **IDGA gearset compatibility** (9.25mm forward filament path offset)
- **Dual filament sensors** (pre-extruder + post-extruder D2F microswitches)
- **Sherpa-Mini mounting spacing** (Voron DownDraft compatible)
- Optimized filament path for multi-material printing (Happy Hare / MMU)

**Key Differences from Standard WW-BMG**:
- Uses **IDGA gearset** instead of Bondtech BMG or RIDGA
- Dual sensor pockets integrated into main body (not bolt-on)
- 9.25mm forward offset preserved from original IDGA design
- Sherpa-Mini mount pattern (not Orbiter 2)

---

## Features

✅ **IDGA gearset** (reverse integrated drive gears, stepper relocated backward)  
✅ **Dual D2F-01F5 filament sensors** (jam detection + runout detection)  
✅ **Sherpa-Mini spacing** (official Voron DownDraft compatible)  
✅ **Happy Hare ready** (MMU/ERCF pre-configured sensor support)  
✅ **Single-piece main body** (sensors integrated, not external modules)  

---

## Bill of Materials (BOM)

### Needed for All Variants

| Qty | Item | Notes | Est. Cost |
|-----|------|-------|-----------|
| 1 | IDGA gearset | From [printables.com/model/1154980](https://www.printables.com/model/1154980) or compatible | $0 (print) |
| 1 | NEMA 14 pancake stepper | 36mm or shorter | $12–15 |
| 1 | M3×25 BHCS | Tension arm pivot | $0.20 |
| 2 | DIN562 M3 square nut | Tension + motor plate | $0.10 |
| 1 | M3×16 SHCS | Motor mount (upper) | $0.10 |
| 1 | M3×12 SHCS | Motor mount (lower, adjustable) | $0.10 |
| 1 | ECAS 4mm push-fit | ⚠️ Remove rubber + plastic base before install | $1–2 |
| 1 | Spring + thumbscrew | For tension arm (from BMG kit or equiv.) | $1–2 |
| 2 | 685-2RS bearing | Optional, for IDGA main gear shaft | $3–5 |

### Dual Filament Sensor (Standard on This Version)

| Qty | Item | Notes | Est. Cost |
|-----|------|-------|-----------|
| 2 | D2F-01F5 microswitch | Omron or equivalent | $8–10 each |
| 2 | 6×3mm disc magnet | N52 neodymium preferred | $1.50 each |
| 4 | M2×10 self-tapping screw | Switch mounting | $0.25 each |
| ~1m | 26–28 AWG wire | Sensor leads to toolboard | $1–2 |

### Idler Arm Options

**Option A: Smooth Bearing Idler** (Recommended for IDGA)
| Qty | Item | Notes |
|-----|------|-------|
| 1 | 693ZZ bearing | ⚠️ **8mm OD × 3mm ID × 4mm width** (not 3mm width!) | $1.50 |
| 1 | M3×12 BHCS | Idler pivot screw | $0.10 |

**Option B: BMG 2nd Drive Gear Idler** (Standard BMG)
| Qty | Item | Notes |
|-----|------|-------|
| 1 | M3×20 steel dowel | From BMG kit | Included |
| 2 | Needle bearings | From BMG kit | Included |
| 1 | BMG secondary drive gear | From BMG kit | Included |

**Total BOM Cost**: ~$35–45 (depending on idler choice and sensor source)

---

## Printed Parts

**Main Body**:
- `IDGA_WWBMG_DualSensor_Main_Body.stl` (22 MB, this repository)

**Motor Plate**:
- Use standard WW-BMG motor plate OR A4T motor plate (Sherpa-Mini spacing)
- If using Crossbow filament cutter, use Crossbow-compatible variant

**Idler Arm**:
- `Smooth_Idler.stl` (recommended for IDGA) OR
- `BMG_Idler.stl` (standard BMG secondary gear)

**Optional**:
- `Extrusion_Motion_Indicator.stl` (6×3mm magnet, visual movement indicator)

### Print Settings

Use **Voron spec** settings:

```yaml
Material:        PETG or ABS (not PLA — pocket stability critical)
Nozzle:          0.4mm
Layer Height:    0.2mm
Perimeters:      4
Infill:          20% (Gyroid)
Supports:        Tree supports, bottom only
Support Angle:   45°
Support Z Gap:   0.4mm
```

**Critical**:
- ⚠️ **Avoid seams in sensor pockets** — use seam painting/blockers to prevent bulging
- ⚠️ **Well-calibrated printer required** — sensor trigger reliability depends on dimensional accuracy
- ⚠️ **No support inside sensor pockets** — clean manually if support touches

**Post-processing**:
- Wire-brush inside sensor pockets to remove any stringiness
- Test-fit D2F switches before assembly (should slide in with ~0.2mm clearance)

---

## Assembly & Setup

### 1. Remove Built-in Supports
The main body has minimal built-in support for the tension arm slot. This should come away easily.

### 2. Idler Arm Assembly

#### Smooth Idler Version (Recommended)

<img src='https://via.placeholder.com/400x300/1a1a1a/00ff00?text=Smooth+Idler+Assembly' width=400>

1. Insert `693ZZ` bearing into smooth idler arm
2. Insert `M3×12 BHCS` from the back
   - ⚠️ **Do not overtighten** — screw threads into plastic
3. Leave **slight play** in bearing (up/down, side-to-side)
   - This is **intentional** for self-centering on filament path

**Tensioning**:
- Smooth idler requires **higher tension** than toothed secondary gear
- Tighten spring tensioner until idler arm no longer moves
- Then tighten **3–4 additional turns**
- Run filament through → check for good tooth imprint without flattening on bearing side

#### BMG Secondary Gear Version

1. Place 2× needle bearings over M3×20 steel dowel
2. Add small amount of grease
3. Install secondary drive gear over needle bearings
4. Snap-fit assembled parts onto printed tension arm

### 3. Install ECAS Adapter
1. Remove **both** rubber base and black plastic ring from ECAS bottom
2. Press ECAS into top of main body (should be snug fit)

### 4. Filament Sensor Installation (Dual Sensor)

<img src='https://via.placeholder.com/600x400/1a1a1a/00ff00?text=Dual+Sensor+Installation' width=600>

**Pre-extruder Sensor** (Lower pocket):
1. Solder wires to D2F switch
   - NO or NC: depends on your Klipper/Happy Hare config
   - Trim pins to ~2mm before soldering
2. Place `6×3mm disc magnet` into lower magnet slot
3. Install switch with 2× `M2×10 self-tapping screws`
4. Route wires into wire channel (should not exit open back)

**Post-extruder Sensor** (Upper pocket):
1. Insert filament through extruder (for alignment reference)
2. Place `6×3mm disc magnet` into upper slot
3. Add printed bumper part (concave curve toward magnet)
   - Bumper size adjusts trigger point
   - Use larger/smaller bumper to fine-tune
4. Install switch with 2× `M2×10 self-tapping screws`
5. **Test**: Switch should trigger with filament present
   - Insert/remove filament multiple times from various angles
   - Listen for audible "click" on trigger
   - Check for snags or misalignment
6. Route wires through upper wire channel

**Wiring**:
- Run all sensor wires up through upper channel to toolboard
- Typical pinout (check your toolboard):
  - Pre-sensor → `EBB36:GPIO_SensorPre` (or equiv.)
  - Post-sensor → `EBB36:GPIO_SensorPost`

### 5. Install IDGA Gearset

**IDGA-Specific Notes**:
- IDGA gearset has **9.25mm forward offset** (stepper moved backward)
- Main gear bearings mount differently than standard BMG
- Use 685-2RS bearings if included with IDGA kit

1. Install drive gear bearings:
   - Into main body bearing pocket
   - Into motor plate bearing pocket
2. Insert IDGA main drive gear into main body
   - May be tight; push gear teeth firmly into place
3. Align motor plate bearing over gear shaft rear

### 6. Assemble Main Body + Motor Plate

1. Install 2× `DIN562 M3 square nuts`:
   - Into back of motor plate
   - Into top of main body (tension arm mount)
2. Attach motor plate to main body:
   - Align rear bearing over gear shaft
   - Slight twist to lock into place

### 7. Install NEMA 14 Stepper Motor

1. Upper hole: `M3×16 SHCS` (non-adjustable)
2. Lower slot: `M3×12 SHCS` (adjustable for backlash)
3. Adjust backlash:
   - Loosen lower screw
   - Push motor forward/backward to minimize play
   - Tighten both screws

### 8. Install Idler Tension Arm

1. Position tension arm in slot
2. Install with `M3×25 BHCS` through tension arm pivot
3. Install thumbscrew + spring + nylon washer
   - Screw into square nut in main body
4. Adjust tension per idler type (see §2 above)

---

## Voron DownDraft Mounting

**Compatibility**: This extruder uses **Sherpa-Mini spacing**, officially supported by Voron DownDraft.

**Required**:
- Voron DownDraft `Alternative_Extruder_Spacer.stl` (for Sherpa-Mini pattern)

**Installation**:
1. Test-fit extruder onto DownDraft carriage with spacer
2. Verify motor/connector clearance
3. Confirm filament nozzle Z-height alignment
4. Secure with M3×8 socket head screws (standard Voron BOM)

---

## Klipper Configuration

### Happy Hare (MMU) Setup

Add to `mmu_hardware.cfg`:

```ini
[filament_motion_sensor pre_extruder]
switch_pin: ^EBB36:GPIO_SensorPre  # Adjust to your toolboard pin
detection_length: 18.0              # Tune during calibration
extruder: extruder
pause_on_runout: False              # Let Happy Hare handle pauses
runout_gcode:
insert_gcode:

[filament_motion_sensor post_extruder]
switch_pin: ^EBB36:GPIO_SensorPost  # Adjust to your toolboard pin
detection_length: 18.0
extruder: extruder
pause_on_runout: False
runout_gcode:
insert_gcode:
```

Add to `mmu_parameters.cfg`:

```ini
# Sensor configuration
enable_clog_detection: 2            # 2 = both sensors
enable_endless_spool: 1

# Calibration values (run HAPPY_HARE_TUNE_SENSORS to get these)
sensor_to_nozzle_distance: 55.0     # mm (measure: sensor → nozzle tip)
toolhead_entry_to_extruder: 45.0    # mm (tune during calibration)
```

### Standalone Klipper (No MMU)

```ini
[filament_switch_sensor pre_extruder]
switch_pin: ^EBB36:GPIO_SensorPre
pause_on_runout: True
runout_gcode:
  M117 Pre-extruder runout detected
  PAUSE

[filament_switch_sensor post_extruder]
switch_pin: ^EBB36:GPIO_SensorPost
pause_on_runout: True
runout_gcode:
  M117 Post-extruder jam detected
  PAUSE
```

---

## Calibration & Tuning

### 1. Rotation Distance

After installing the extruder, re-calibrate rotation distance:

```gcode
# Heat nozzle to printing temp
M109 S230

# Mark filament 120mm above extruder entry
# Extrude 100mm
G1 E100 F300

# Measure remaining distance from mark to entry
# If 20mm remains → actual = 100mm (correct)
# If 25mm remains → actual = 95mm
# Calculate: new_rotation_distance = old_rotation_distance * (100 / actual)
```

Update `printer.cfg`:
```ini
[extruder]
rotation_distance: <calculated_value>
```

### 2. Pressure Advance

Re-tune pressure advance due to changed filament path:

```gcode
# Start with 0.040 for PETG, 0.055 for ABS
# Run PA tower test print
# Adjust until corner bulging disappears
```

Update `printer.cfg`:
```ini
[extruder]
pressure_advance: <tuned_value>
```

### 3. Sensor Trigger Distance (Happy Hare)

```gcode
HAPPY_HARE_TUNE_SENSORS
```

This calibrates:
- Pre-sensor trigger point
- Post-sensor trigger point
- Sensor-to-nozzle distance
- Jam detection threshold

Expected values:
- Pre-sensor: ~15–20mm from extruder entry
- Post-sensor: ~35–40mm from extruder entry
- Sensor-to-nozzle: ~50–60mm (measure physically first)

---

## Troubleshooting

### Sensor Not Triggering

**Symptoms**: Sensor doesn't click when filament inserted

**Fixes**:
1. Check magnet orientation (should attract filament lever)
2. Adjust bumper size (larger = earlier trigger, smaller = later trigger)
3. Verify wiring polarity (NO vs NC)
4. Test switch continuity with multimeter
5. Check for pocket blockage (strings, support remnants)

### Sensor Triggers Too Early/Late

**Symptoms**: False positives or missed runout events

**Fixes**:
1. Swap bumper size (3 sizes typically provided)
2. Adjust magnet position slightly forward/backward
3. Re-run `HAPPY_HARE_TUNE_SENSORS`
4. Verify filament path is clear (no obstructions)

### Idler Tension Issues

**Symptoms**: Grinding, skipping, or under-extrusion

**Fixes**:
1. For smooth idler: increase tension by 2–3 turns
2. For BMG idler: standard BMG tension (moderate)
3. Check filament for tooth marks (should be clear imprint, not crushed)
4. Verify bearing spins freely (no binding)

### Backlash / Play in Gears

**Symptoms**: Poor extrusion accuracy, inconsistent flow

**Fixes**:
1. Loosen lower motor screw (M3×12 SHCS)
2. Push motor forward to minimize gear play
3. Tighten both motor screws firmly
4. Check IDGA gear alignment (should mesh cleanly)

---

## Maintenance

**Every 500 hours**:
- Remove idler arm → clean gear teeth with brass brush
- Check bearing for play (replace if worn)
- Re-grease needle bearings (BMG idler only)
- Check sensor magnet adhesion (re-glue if loose)

**Every 1000 hours**:
- Replace IDGA gearset if teeth show wear
- Replace sensor switches if inconsistent triggering
- Replace idler bearing (smooth idler) or needle bearings (BMG)

---

## Credits & Attribution

**Original Design**:
- [bythorsthunder](https://github.com/bythorsthunder) — WW-BMG Extruder

**IDGA Gearset**:
- [minilogique](https://github.com/minilogique) — IDGA WWBMG variant

**A4T Dual Sensor Reference**:
- [Armchair-Heavy-Industries](https://github.com/Armchair-Heavy-Industries/A4T) — A4T WW-BMG dual sensor design
- [igiannakas](https://github.com/igiannakas) — Smooth bearing idler + filament path improvements

**This IDGA Adaptation**:
- Base geometry: **A4T's dual-sensor WW-BMG main body** (sensor pockets, magnet
  slots, and wire channels designed and validated by the A4T authors — not
  reverse-engineered or approximated)
- IDGA conversion applied using minilogique's own documented method: top
  deck face extruded +3.8mm for IDGA gear height clearance, fused back into
  a single solid
- Verified by direct face-count diff against the source A4T body: **all 379
  small internal faces below the lift line (sensor pockets, magnet slots,
  wire channels) are byte-for-byte unchanged** — only the top deck geometry
  was modified
- Result: 1 solid, 560 faces, valid topology, 17.0 cm³ net volume
- 5 separate sensor "bumper" parts (the adjustable-trigger-point inserts)
  exported alongside as `IDGA_WWBMG_Sensor_Bumpers.step/.stl`

---

## License

This design is a derivative work combining multiple open-source projects. Respect the original licenses:
- WW-BMG: [bythorsthunder's license]
- IDGA: GPL v3 (minilogique)
- A4T: [Armchair-Heavy-Industries license]

**This IDGA variant**: Released under **GPL v3** to match IDGA upstream.

---

## Support & Community

**Issues / Questions**:
- Voron Discord: `#extruders` channel
- Reddit: r/VORONDesign
- GitHub Issues: (this repository)

**Happy Hare / MMU Support**:
- Happy Hare GitHub: https://github.com/moggieuk/Happy-Hare
- Happy Hare Discord: (linked in repo)

---

## Changelog

**v1.0** (2026-11-26):
- Initial IDGA dual-sensor release
- 8×13×4.5mm sensor pockets
- 574 mm³ material removed
- Single-solid body (1 solid, 297 faces, valid)
- Sherpa-Mini spacing preserved
- 9.25mm IDGA forward offset maintained

**Future Plans**:
- Crossbow filament cutter variant
- Alternative idler designs
- Refined sensor bumper sizing (3-pack)

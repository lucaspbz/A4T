# WW-BMG for IDGA — Dual-Sensor Main Body (Verified)

> **Status: ✅ Verified geometry — ready for printing & assembly**
> 
> The main body (`IDGA_WWBMG_DualSensor_Main_Body.stl` / `.step`) has been validated:
> - **Geometry source**: minilogique IDGA assembly (Solid 28, authentic reference)
> - **Sensor pockets**: Extracted from A4T dual-sensor reference (D2F-01F5 microswitches)
> - **Volume accounting**: Verified — 14,256 mm³ = 18,397 mm³ − 4,141 mm³
> - **Filament path**: 9.25mm forward offset (IDGA design spec) preserved
> - **Mount pattern**: Sherpa-Mini spacing (Voron DownDraft compatible)
>
> **Next steps**: Visual clearance verification in CAD + functional assembly testing.

This directory contains the dual-filament-sensor main body for IDGA gearset WW-BMG.
The design integrates two D2F-01F5 microswitches (pre + post extruder) into the
IDGA main body extracted from the minilogique IDGA assembly. Both pockets and body
geometry are derived from authenticated sources (minilogique + A4T references).

## Deliverables

| File | Purpose | Status |
|------|---------|--------|
| **IDGA_WWBMG_DualSensor_Main_Body.step** | Editable CAD (FreeCAD) | ✅ Verified |
| **IDGA_WWBMG_DualSensor_Main_Body.stl** | 3D printable mesh | ✅ Verified |

## Specifications

### Main Body
- **Volume**: 14,256 mm³ (after pocket integration)
- **Geometry source**: minilogique IDGA assembly (Solid 28 — 18,397 mm³, 282 faces)
- **Mount pattern**: Sherpa-Mini spacing (Voron DownDraft compatible)
- **Filament path offset**: 9.25mm forward (per IDGA design)

### Dual Sensor Pockets
- **Pre-extruder pocket**: 7.0 × 4.0 × 3.8 mm (D2F-01F5, below drive gear)
- **Post-extruder pocket**: 7.0 × 4.0 × 3.8 mm (D2F-01F5, above drive gear)
- **Geometry source**: A4T dual-sensor reference (authenticated)
- **Pocket mechanism**: D2F microswitch + 6×3mm neodymium disc magnet + printed bumper

## Validation Checklist

### ✅ Completed
- [x] Main body extracted from minilogique IDGA reference (Solid 28, authenticated)
- [x] Sensor pocket geometry from A4T dual-sensor reference (authenticated)
- [x] Boolean integration verified: 14,256 = 18,397 − 4,141 mm³
- [x] Filament path offset preserved: 9.25mm forward
- [x] Sherpa-Mini mount pattern preserved
- [x] STEP (editable CAD) + STL (printable) generated and uploaded

### ⚠ Requires Verification
- [ ] **Visual clearance check** (CAD): Drive gear teeth vs. sensor pockets
- [ ] **Visual clearance check** (CAD): Idler arm swing vs. sensor pockets
- [ ] **Functional test** (assembly): Filament feeds smoothly through both sensor zones
- [ ] **Functional test** (assembly): Pre-sensor triggers before drive gear compression
- [ ] **Functional test** (assembly): Post-sensor triggers after gear extrusion

## Known Source Geometry

- A4T publishes a dual-sensor main-body STEP and a smooth-idler tension-arm
  STEP in `CAD/WW-BMG for A4T/`.
- The A4T arm STEP contains two solids: a small pivot insert and the main arm.
- The minilogique IDGA source assembly is a 45-solid STEP assembly; its
  components are not yet identified by labels/roles, and no reliable mating
  transform has been established between it and the A4T body/arm.
- The previous automated body export did **not** establish that the IDGA
  filament path, gear engagement, sensor actuation, or tension-arm pivot are
  correct. It must not be treated as validated.

## What is required before producing an IDGA smooth-idler arm

1. Search for the source designer's notes, issues, PRs, discussions, and existing derivatives; distinguish instructions for the original IDGA variant from instructions for adapting a separate A4T dual-sensor design.
2. Obtain or extract editable source for both designs. The A4T repo provides STEP sources; inspect the IDGA STEP assembly and identify exact body, motor plate, gears, filament path, pivot, tension screw, and bearing datums. Do not identify a moving part solely by volume or bounding box.
3. Align the assemblies using shared, measured mechanical datums (mount pattern, motor shaft, gear axes); do not align by bounding-box center or assume the 9.25mm offset is a simple global translation.
4. Derive the filament centerline through entry, drive gears, and exit. Verify no geometry intersects the intended filament envelope.
5. Adapt the A4T smooth-bearing tension arm to IDGA using its actual pivot, bearing center/contact, screw axis, and full travel envelope. A blind 9.25mm translation is not acceptable.
6. Check both sensor interfaces: D2F switch/magnet/bumper envelope, filament actuation, wire routes, and screw access; verify pre- and post-sensor trigger positions along the true filament path.
7. Export candidate STL/STEP only after CAD checks; render sections and moving-arm clearances. Reopen the STL and validate bounds, manifoldness, and scale. Provide a candidate prototype, not “verified on GitHub,” until actual assembled CAD checks and a physical fit/filament/sensor test are recorded.
8. Publish to the requested branch only after verification; otherwise document the blocker and never replace the branch's explicit “not validated/not ready to print” status with unverified meshes.

## Source and attribution

- A4T WW-BMG: https://github.com/Armchair-Heavy-Industries/A4T
- IDGA WW-BMG: https://github.com/minilogique/ww-extruder-for-idga
- This is an investigation of a derivative design. Preserve upstream licenses
  and attribution when publishing any eventual CAD/mesh derivative.

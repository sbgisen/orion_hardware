# Mechanical data

| Path | Contents |
|---|---|
| [`orion_v1.stp`](orion_v1.stp) | 3D assembly of the whole robot (STEP AP214, mm), including the arms, the boards and the off-the-shelf parts |
| [`parts/`](parts/) | Data of the 52 original parts to fabricate, one file per part (two STL files for `MK4_Swerve_Module_cover`, which is made of two pieces). Parts with tapped holes also have a drawing (PDF) that shows the threads |
| [`bom/`](bom/README.md) | Bill of materials of the mechanical parts and the devices |

How to put the parts together is in the [assembly manual](../manual/assembly_manual_en.md) ([Japanese](../manual/assembly_manual_ja.md)).

## `orion_v1.stp`

The parts and assemblies have the same names as in the BOM and the assembly manual. Some names have an added number (e.g. `_1`), because names in the file must be unique. The metal parts of OpenIntArm have their model number as the name.

- **Off-the-shelf parts are simplified.** They were modeled for this project and are not data from the manufacturers. Use them for layout and interference checks only, and take the exact dimensions from the manufacturers' documents.
- The caster modules are simplified too. See the [caster module section of the BOM](bom/base_manufacturing.md) for the real parts.
- The cables are not included. See [`electrical/`](../electrical/README.md) for the wiring.

GitHub cannot preview this file because of its size. Download it and open it in a CAD program.

## `parts/`

```text
parts/<unit>/stl/      3D printed parts (STL, unit: mm)
parts/<unit>/stp/      machined and sheet-metal parts (STEP AP214, unit: mm)
parts/<unit>/drawing/  drawings of the tapped holes (PDF)
```

`<unit>` is `base`, `torso` or `arm`. The file name is the `Name` in the BOM. The material and the quantity are in the BOM.

The machined and sheet-metal parts of ORION were made with MISUMI meviy. Any other service can be used too.
The tapped holes of the sheet-metal parts are intended to be made by burring (extruded holes), then tapped. The burrs are in the STEP files.

To modify a 3D printed part, use its solid model in [`orion_v1.stp`](orion_v1.stp). The two STL files of `MK4_Swerve_Module_cover` are one part there.

These parts are not in this folder:

- Parts of the arms: see [open_int_arm_hardware](https://github.com/sbintuitions/open_int_arm_hardware)
- Parts of the caster modules: see the links in the [BOM](bom/base_manufacturing.md)

## License

CERN-OHL-S v2. See the [license section](../README.md#license) and [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

# Mechanical BOM

Parts of [`orion_v1.stp`](../orion_v1.stp), including the boards, cameras and panel connectors.
The cables, and the parts used to make and install them, are in the [electrical BOM](../../electrical/bom/README.md).

- **Manufacturing**: custom parts that need to be fabricated (3D printing, sheet metal, machining). The names link to the data in [`parts/`](../parts/). Parts with tapped holes also have a drawing (PDF) that shows the threads: the STL and STEP files do not have them.
- **Off-The-Shelf**: catalog or commercial parts that can be bought by model number. The shops are examples.

| Unit | Category | Part types | Pieces |
|---|---|---|---|
| Base | [Manufacturing](base_manufacturing.md) | 35 | 55 |
| Base | [Off-The-Shelf](base_off_the_shelf.md) | 66 | 851 |
| Torso | [Manufacturing](torso_manufacturing.md) | 14 | 17 |
| Torso | [Off-The-Shelf](torso_off_the_shelf.md) | 24 | 293 |
| Arm | [Manufacturing](arm_manufacturing.md) | 48 | 96 |
| Arm | [Off-The-Shelf](arm_off_the_shelf.md) | 44 | 574 |

- The seven boards marked `Custom PCB` are listed here as one part each. Their parts are in the [electrical BOM](../../electrical/bom/README.md#circuit-boards).
- Parts from open_int_arm_hardware and the TidyBot++ caster module have their own sections. Get their data from the linked projects.

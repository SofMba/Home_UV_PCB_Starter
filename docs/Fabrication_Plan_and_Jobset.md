# Fabrication Plan and UV Outputs

## What is provided

- The original guide describes a 60 × 40 mm example with J1, R1, D1 and four non-plated mounting holes. Check the actual project before relying on this example.
- The guide assigns `DEMO_VIN` and `DEMO_GND` to Power and `DEMO_LED` to Signal. Remove or adapt these class patterns for your circuit.
- The A3 drawing is on **User.1**. It contains conceptual views, dimensions, stackup, notes and starting limits. Edit it in the PCB editor. Hide User.1 during routing if needed.
- The original guide also refers to `docs/Plan_fabrication_vierge.kicad_pcb` and `docs/Exemple_plan_fabrication.pdf`. These separate blank drawing and preview files are absent from the supplied archive. The editable drawing is in the main PCB.
- The project jobset contains three destinations. Exported filenames follow the project and layer names.

The views and notes on User.1 are manually edited drawings. They do not update with tracks or the outline. Review the drawing after each board change. Only **Edge.Cuts** defines the actual outline.

## Open and run the outputs

1. Open the `.kicad_pro` file in KiCad 10 Project Manager.
2. Double-click the `.kicad_jobset` file in the tree or use **File → Open Jobset File**. If the project was renamed, open the jobset in its project folder.
3. In the jobset tab, select a destination and generate it. Outputs go to `fab/jobset/`.
4. **Single-sided UV** produces the drawing, F.Cu PDF and DRC report. **Double-sided UV** adds the B.Cu PDF. **Complete fabrication** adds F.Cu, B.Cu and Edge.Cuts Gerbers and Excellon drill files with drill maps.
5. For a single-sided board, route on F.Cu. Adjust the Gerber jobs if only that side is needed. Add other layers required by an external manufacturer.
6. Read the DRC report after generation. To check schematic/PCB correspondence, run DRC in the PCB editor with schematic parity enabled. The jobset DRC has parity disabled.

The UV PDFs are black and white, without the documentation layer or mirroring, at 1:1 scale. They use the PCB page size, A3 in this example. Print at **Actual size / 100%**, measure a known distance and check for clipping. A large page may exceed the printer's printable area.

For positive resist, opaque areas protect the copper to keep. Confirm the process with the product instructions. Test orientation for each side and consider which side of the film carries ink. If mirroring is needed, change the corresponding PDF job. Both exports start without mirroring.

## Adapt the template

1. Copy the project. In project settings, edit `WORKSHOP`, `PROJECT_NAME`, `BOARD_NAME`, `REVISION` and `DOSSIER_DATE`. Set `UV_REV` to the same revision for the PCB drawing.
2. Replace example components in the schematic and update the PCB from it. Check footprints and remove remaining example items, including the outline and four holes if unnecessary.
3. Draw the new outline on Edge.Cuts, then route. In **Board Setup**, adjust constraints and net classes for your process and assign nets to the appropriate classes.
4. Edit the drawing on User.1. The original guide suggests copying the blank drawing from `docs/Plan_fabrication_vierge.kicad_pcb` if available. In this archive, edit the drawing in the main PCB instead.
5. Update views, dimensions, notes and drawing values. Run checks and exports after each change.

A KiCad via assumes a connection between sides. For fabrication without plating, provide and verify an accessible soldered connection or a through wire. Validate the starting 0.50 mm values and stated thicknesses with the material and a test coupon.

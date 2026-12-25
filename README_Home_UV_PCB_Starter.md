# Home UV PCB Starter

An editable KiCad 10 project template for planning and documenting home-made, UV photoresist PCBs. The template combines a four-page schematic dossier, a PCB documentation drawing, starting design rules, and a jobset for UV artwork and fabrication outputs.

The supplied PCB contains documentation graphics on `User.1`. It has no routed circuit, footprints, or physical board outline yet. Add those for each project before generating production files. The schematic pages are a documentation framework ready for your circuit.

## Quick start

1. Extract the template folder. Keep the folder name and its `meta` directory together.
2. In KiCad, open **Preferences → Configure Paths** and find `KICAD_USER_TEMPLATE_DIR`.
3. Copy the entire `Home_UV_PCB_Starter` folder into that directory.
4. In the KiCad project manager, choose **File → New Project from Template**, select **Home UV PCB Starter**, and choose a name and destination.
5. Open the new `.kicad_pro` project. Customize the text variables, add the circuit, and create the board outline before routing.
6. Run ERC and DRC, review the fabrication drawing, then open the `.kicad_jobset` file and generate the destination you need.

For a one-off project, copy the folder to a separate working location and open `Home_UV_PCB_Starter.kicad_pro` directly. Keep the main `.kicad_pro`, `.kicad_sch`, and `.kicad_pcb` files on the same basename. Keep the child schematic filenames referenced by the root sheet intact.

## Folder map

```text
Home_UV_PCB_Starter/
├── Home_UV_PCB_Starter.kicad_pro       Project settings and text variables
├── Home_UV_PCB_Starter.kicad_sch       Root schematic and navigation
├── Home_UV_PCB_Starter.kicad_pcb       PCB and editable documentation drawing
├── Home_UV_PCB_Starter.kicad_jobset    Reusable output jobs and destinations
├── ARCHITECTURE.kicad_sch             Functional architecture page
├── MAIN_SCHEMATIC.kicad_sch          Electrical schematic working area
├── REVISION_HISTORY.kicad_sch                Revision history page
├── docs/                              Checklists and customization guides
├── fab/                               Fabrication output and process records
│   ├── gerbers/
│   ├── drill/
│   ├── uv_artwork/
│   └── process_log/
├── lib/                               Space for project-specific libraries
│   ├── Sym_Lib/
│   ├── Foot_Sym/
│   └── 3D_Mod_Sym/
├── computations/                      Space for calculations
├── Mechanical/                              Space for mechanical files
└── meta/                              Template browser description and icon
    ├── info.html
    └── icon.png
```

Empty folders may contain `.gitkeep` placeholders. The original archive may also contain `.history` snapshots and a `.kicad_prl` local-settings file. These are optional local working files and are not needed to use the template. Keep any history you need before cleaning a master copy.

## Schematic dossier

The root page provides a cover and links to the three child sheets. Double-click a sheet block to open it or use the hierarchy panel.

| Page | Purpose |
| --- | --- |
| Cover / root | Project identity, overview, deliverables, and navigation |
| `ARCHITECTURE` | Functional blocks and interfaces to adapt to the design |
| `MAIN_SCHEMATIC` | Place symbols, wires, labels, and power connections here |
| `REVISION_HISTORY` | Record revisions and the changes made |

Architecture blocks, notes, and revision tables are graphical documentation. They do not create electrical connections. Place real KiCad symbols and wires in the schematic working area, annotate the design, assign footprints, and run the Electrical Rules Checker (ERC). Update the PCB from the schematic once the electrical design is ready.

### Personalize the dossier

Open **Schematic Setup → Text Variables** or the corresponding project text-variable settings. Edit the values and save the project.

| Variable | Initial value | Use |
| --- | --- | --- |
| `WORKSHOP` | `WORKSHOP UV` | Workshop identity |
| `PROJECT_NAME` | `Project name` | Project name in the dossier |
| `BOARD_NAME` | `Board name` | Board name |
| `REVISION` | `A` | Schematic dossier revision |
| `UV_REV` | `A` | PCB fabrication drawing revision |
| `DOSSIER_DATE` | `YYYY-MM-DD` | Dossier date |
| `DESIGNER` | `To be completed` | Designer |
| `CLIENT` | `To be completed` | Client or owner |
| `DOSSIER_STATUS` | `Draft` | Document status |

Update both `REVISION` and `UV_REV` when releasing a revision. Text fields and tables on the drawings can also be edited individually with **E**. Keep longer names within the available space. See [Personnaliser le dossier](docs/Customize_the_Dossier.md) for the customization guide.

## PCB setup and starting rules

The board uses two available copper layers, `F.Cu` and `B.Cu`. For a single-sided home board, route on the chosen copper face, normally `F.Cu`. For double-sided work, plan registration and a reliable way to connect both faces.

The project starts with these net classes.

| Class | Track width | Clearance | Via diameter | Via drill |
| --- | --- | --- | --- | --- |
| Default | 0.50 mm | 0.50 mm | 1.80 mm | 0.80 mm |
| Signal | 0.50 mm | 0.50 mm | 1.80 mm | 0.80 mm |
| Power | 1.00 mm | 0.50 mm | 1.80 mm | 0.80 mm |

The starting board constraints include a 0.50 mm minimum track width and clearance, 1.00 mm copper-to-edge clearance, 0.80 mm minimum through-hole diameter, 1.80 mm minimum via diameter, and 0.30 mm minimum via annular width. The stackup assumes a 1.6 mm FR-4 board with 35 µm copper on each face. Confirm the stock specifications before relying on these values.

Net classes provide routing defaults. The board constraints and any custom rules determine the limits checked by DRC. Assign classes to your actual nets in **Board Setup → Design Rules → Net Classes** or through the schematic's net-class controls. The template has no project-specific net assignments yet. Size power tracks for the real current, copper thickness, and acceptable temperature rise.

### Build the layout

1. Complete the schematic and assign the correct footprints. Check pin numbers, polarity, and physical dimensions against the parts.
2. Use **Update PCB from Schematic**. Place components and draw a closed outline on `Edge.Cuts`.
3. Route tracks on the required copper layer or layers. Set up zones and refill them before checking or exporting.
4. For double-sided boards, plan alignment holes or marks and connections between faces. A normal home-etched hole is not plated. Provide a soldered wire or another accessible connection where a via or through-hole must join the faces.
5. Run DRC, check schematic parity, and review warnings. Inspect the board in 3D and verify mechanical clearances.

## Fabrication drawing

The PCB is set to A3. Its `User.1` graphics form an editable fabrication document with a header, support and stackup notes, fabrication notes, and limits to complete. These graphics are separate from copper and from the physical `Edge.Cuts` outline.

Turn `User.1` on in the PCB editor to edit the document. Hide it while routing if it gets in the way. Edit the notes and drawing objects with **E**. Add views and dimensions for the actual board, then keep them up to date manually. The drawing does not automatically regenerate when the board changes.

The drawing uses project variables for the workshop, board name, project name, and UV revision. Its PDF is a reference document. Use the copper-only PDFs for UV artwork.

## Jobset and exports

Open the `.kicad_jobset` from the project tree or use **File → Open Jobset File** in the project manager. Select a destination and generate it. Save changes to the jobset if you customize its settings.

| Destination | Generated outputs |
| --- | --- |
| **Single-sided UV** | `User.1` fabrication PDF, `F.Cu` UV PDF, PCB DRC report |
| **Double-sided UV** | Fabrication PDF, separate `F.Cu` and `B.Cu` UV PDFs, PCB DRC report |
| **Complete fabrication** | Both UV PDFs, fabrication PDF, copper and `Edge.Cuts` Gerbers, Excellon drill files and drill maps, PCB DRC report |

Outputs go under `fab/jobset/uv_simple/`, `fab/jobset/uv/`, or `fab/jobset/fab/` respectively. Each job uses its configured subfolder. The PDF job for the fabrication drawing plots `User.1` only. The UV jobs plot one copper layer each in black and white at scale 1.0 with mirroring disabled.

The complete destination organizes its files as shown below.

```text
fab/jobset/fab/
├── documentation/   Fabrication drawing PDF
├── uv_artwork/      Copper PDFs in top/ and bottom/
├── gerbers/         F.Cu, B.Cu and Edge.Cuts Gerbers
├── drill/           Excellon files and drill maps
└── checks/          PCB DRC report
```

The DRC job checks PCB rules. For schematic parity, also run DRC from the PCB editor with the schematic-parity option enabled. The jobset's DRC has parity disabled. Inspect the report before treating outputs as ready.

The complete destination currently exports `F.Cu`, `B.Cu`, and `Edge.Cuts` Gerbers. Adjust the jobs for a one-sided board or add mask, silkscreen, and other layers if a board manufacturer requires them. No solder mask, paste, or silkscreen process is configured for home etching.

Regenerate after every design change. Archive or clear old outputs before generating a new revision so files cannot be mixed. Check the PDF, Gerber layers, drill maps, and DRC report in the output folder. Empty artwork is expected until you add actual copper.

### Optional command-line generation

With `kicad-cli` available on your PATH, run the following from the project folder. Replace `MyProject` with your project basename. Absolute paths help avoid ambiguity when running jobs.

```powershell
$project = (Resolve-Path .\MyProject.kicad_pro).Path
$jobset = (Resolve-Path .\MyProject.kicad_jobset).Path
kicad-cli jobset run --file $jobset --output 'Single-sided UV' $project
```

Use `Double-sided UV` or `Complete fabrication` for the other destinations. The graphical jobset editor remains the simplest place to change job settings.

## UV artwork and printing

### Identify the resist

| Resist | What UV exposure does | Artwork for copper to remain |
| --- | --- | --- |
| Positive | Exposed resist becomes easier to remove in the developer | Opaque areas protect the copper to keep |
| Negative | Exposed resist hardens | Transparent areas expose and protect the copper to keep |

Confirm the polarity from the stock manufacturer's instructions. The included UV PDF jobs use normal black copper on a white background, suitable as a starting point for positive resist. Negative resist requires an inverted light/dark pattern. Verify it with a small test before exposing a full board.

### Print and align

1. Choose the correct copper layer and verify the PDF contains the complete artwork. A3 page size can exceed your printer's printable area.
2. Print at **Actual size / 100%** with fit-to-page and automatic scaling disabled. Measure a known distance on the print with a ruler or caliper.
3. Check which side of the film carries ink or toner. Decide the mirror setting for each face using a small orientation test with the ink side against the resist as intended. Both included jobs start without mirroring.
4. For two faces, align both artworks using the planned registration holes or marks. Check the orientation and alignment before exposure.
5. Use the stock and chemical instructions for UV exposure, development, etching, and stripping. Record the successful settings in `fab/process_log/`.

Use appropriate UV shielding and eye protection, chemical protection and ventilation as specified by the equipment and chemical manufacturers. Collect and dispose of copper-containing waste according to local requirements.

## Fabrication records and supporting files

- [Design and build checklist](docs/Design_Checklist.md) covers schematic, layout, artwork, and post-etch checks.
- [Fabrication profile](docs/Fabrication_Profile.md) records stock, exposure, development, and etching parameters.
- [Plan and jobset guide](docs/Fabrication_Plan_and_Jobset.md) explains the drawing and destinations.
- [Library guidance](lib/README.md) explains where to keep custom symbols and footprints.
- `computations/` can hold current, power, or other design calculations. `Mechanical/` can hold mechanical references.

Some existing notes describe a J1–R1–D1 example and separate blank drawing files. Those items are not present in this supplied version. The PCB itself contains the editable documentation drawing. Use the current project files as the source of truth and add the electrical design and outline before manufacturing.

## Maintain the template

Keep a master copy in the user template directory and a backup elsewhere. To change defaults, edit the master project, save the schematic and PCB, update the project settings and jobset, and review the documentation. A project already created from the template remains independent.

To customize the template browser entry, edit `meta/info.html` and replace `meta/icon.png` with a 64 × 64 PNG. Keep project-specific libraries portable with project-relative paths such as `${KIPRJMOD}` and add the corresponding KiCad library tables when needed.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Template missing from the browser | Check `KICAD_USER_TEMPLATE_DIR` and that `meta/info.html` is inside the template folder. |
| Child sheet fails to open | Check the sheet's file property and the child filename in the project folder. |
| PCB is blank apart from the drawing | Add the schematic components, update the PCB from the schematic, and draw `Edge.Cuts`. |
| UV PDF is blank | Check that tracks or pads exist on the selected copper layer and that the correct job was generated. |
| Print size is wrong | Disable print scaling and measure a known dimension at 100%. |
| Drawing labels are outdated | Edit the `User.1` graphics and project text variables, including `UV_REV`. |
| DRC passes but the board is not connected | Review unconnected items and run schematic parity from the PCB editor. |

## References

- [KiCad 10 project templates and jobsets](https://docs.kicad.org/10.0/en/kicad/kicad.html)
- [KiCad 10 PCB Editor manual](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)
- [KiCad 10 Schematic Editor manual](https://docs.kicad.org/10.0/en/eeschema/eeschema.html)

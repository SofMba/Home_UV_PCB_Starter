# Customize the KiCad Dossier

The schematic contains four A3 pages. Double-click a block on the cover page to open one of the other three pages. The hierarchy panel also lets you move between pages.

## Change the project identity

In the schematic editor, open **Schematic Setup → Text Variables**. The following variables are already defined in the project.

| Variable | Use |
|---|---|
| `WORKSHOP` | Name shown in banners and title blocks |
| `PROJECT_NAME` | Cover page title |
| `BOARD_NAME` | Board name in the subtitle |
| `REVISION` | Revision displayed in the dossier |
| `DESIGNER` | Designer's name |
| `CLIENT` | Client's name |
| `DOSSIER_DATE` | Dossier date |
| `DOSSIER_STATUS` | Document status, such as Draft |

Edit the values and save the project. Text using `${WORKSHOP}`, `${REVISION}` and the other variables updates in the schematic. Keep titles short enough to fit the banners.

## Modify the presentation

- Select text, a rectangle or a line on a page and press **E** to edit its content or properties. Colors, sizes and fills can be adjusted in the properties of each item.
- Double-click a contents block to enter its page. Keep child sheet filenames consistent with the hierarchical sheet properties.
- The **ARCHITECTURE** page contains graphical blocks and arrows. Adapt them to the circuit. They create no electrical connections.
- The **MAIN_SCHEMATIC** page reserves an area for KiCad symbols and wires. Add the actual circuit, assign footprints, then update the PCB from the schematic.
- The **REVISION_HISTORY** page contains a table to complete with graphical text for each revision. Update the log and side tables manually.

Net-class indications on the main page are annotations. Set the active rules in **Board Setup → Design Rules → Net Classes**. Adapt fabrication values and deliverables to the project.

## Keep changes in the template

To reuse these pages in future projects, edit the master copy in `KICAD_USER_TEMPLATE_DIR`. An existing project created from the template remains an independent copy. To keep a variant, duplicate the template folder and retain its `meta/info.html` file.

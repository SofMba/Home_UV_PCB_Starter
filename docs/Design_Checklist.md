# Design and Build Checklist

## Before schematic capture

- [ ] Identify the PCB stock and its photoresist polarity from its label or data sheet.
- [ ] Decide whether this board uses one or both copper sides.
- [ ] Record board thickness, copper thickness, maximum board size, and drill limits in `Fabrication_Profile.md`.
- [ ] Plan a small calibration coupon if the process has not been proven with this stock and setup.
- [ ] Check supply voltage, expected current, connector polarity, and any voltage or safety requirements.

## Schematic

- [ ] Annotate every component and give every net a clear name.
- [ ] Check every connector pin number, orientation, and polarity against its footprint.
- [ ] Add power symbols and required power flags.
- [ ] Run Electrical Rules Checker and resolve errors; inspect warnings.
- [ ] Assign the `Signal` or `Power` net class where useful. Unassigned nets use `Default`.
- [ ] Save the schematic before updating the PCB from it.

## PCB layout

- [ ] Confirm the board is using only `F.Cu` for a one-sided build, or both `F.Cu` and `B.Cu` for a two-sided build.
- [ ] Draw one closed outline on `Edge.Cuts`; keep copper at least 1.00 mm from the edge unless a reviewed exception is needed.
- [ ] Confirm component footprints and pad numbering from datasheets before routing.
- [ ] Use the starter 0.50 mm track and clearance values until a calibration coupon supports finer features.
- [ ] Size power traces for the actual current and heat rise; the `Power` class is only a wider starting route.
- [ ] Avoid vias where practical. For a home-made board without plated holes, mark every via for a drilled and soldered wire bridge.
- [ ] For a two-sided board, add alignment holes/marks that appear in both layer artworks and verify the transfer method.
- [ ] Place reference designators and labels where they remain readable after assembly. Home etching does not create solder mask or silkscreen by itself.
- [ ] Refill copper zones and confirm their net, clearance, and thermal settings.
- [ ] Run PCB Design Rule Checker; resolve errors and review every remaining warning.
- [ ] Inspect the board in 3D and compare connectors, mounting holes, and component clearances to the real parts.

## Artwork and drilling

- [ ] Export a fresh set for this revision into `fab/gerbers/` and `fab/drill/`; remove or archive old outputs so files from different revisions cannot mix.
- [ ] Include the copper layers being used and the closed `Edge.Cuts` outline. Export drill data for all required holes.
- [ ] For a home process, print only the artwork needed by that process. Do not include mask, paste, or silkscreen unless you have a separate process for them.
- [ ] Set print scale to 1:1 with page scaling disabled; verify a known 10 mm board dimension on paper, or add a 10 mm calibration mark to the artwork.
- [ ] Select artwork polarity for the actual resist. Positive and negative resist require opposite light/dark copper masks.
- [ ] Decide whether the film is viewed from the printer side or placed ink-side against the resist; check top/bottom mirroring against this choice.
- [ ] Print one test copy first. Confirm dimensions, orientation, darkness, and alignment before exposing the board.
- [ ] For two-sided stock, test registration using holes/marks before exposing both sides.
- [ ] Use the chemical and UV equipment according to their instructions; record the successful settings.

## After etching

- [ ] Inspect all tracks, gaps, pads, board edges, and holes under magnification.
- [ ] Check for copper bridges and incomplete etching before soldering.
- [ ] Solder wire bridges through non-plated vias and inspect both sides.
- [ ] Check continuity and shorts with a multimeter before fitting components.
- [ ] Record defects and working process settings in `fab/process_log/` so the next board can use the measured limits.
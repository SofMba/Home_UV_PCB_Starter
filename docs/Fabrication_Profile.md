# Fabrication Profile

Fill this in from the exact board-stock and chemical instructions. Do not infer resist polarity from color alone.

## Stock and board construction

- Board stock vendor / product: `TBD`
- Photoresist: `TBD — identify as positive or negative from the product instructions`
- Copper sides: `One / Two`
- Board thickness: `TBD (starter board setup assumes 1.6 mm)`
- Copper thickness: `TBD (starter board setup assumes 35 µm per side)`
- Board dimensions for this project: `TBD`

## Imaging and exposure

- Printer and transparency type: `TBD`
- Print quality / density setting: `TBD`
- Printed artwork is at 1:1 scale: `Check with a measured 10 mm mark`
- Is the ink side placed against the resist: `TBD`
- Artwork polarity: `TBD from the resist instructions`
- Front artwork orientation: `TBD`
- Back artwork orientation / mirroring: `TBD`
- Registration method for two-sided boards: `TBD`
- UV source wavelength / model: `TBD`
- Exposure distance and time: `TBD; determine with a test coupon`

## Development and etching

- Developer and concentration: `TBD`
- Developer temperature and time: `TBD; follow product instructions`
- Etchant and concentration: `TBD`
- Etchant temperature and time: `TBD; follow product instructions`
- Resist stripper: `TBD`
- Board cutting and hole-drilling method: `TBD`
- Through vias: `TBD; assume soldered wire bridges unless holes are plated`

## Calibration record

Record each trial in `fab/process_log/`, including material lot, artwork file, exposure and solution settings, measured smallest reliable track and gap, drill result, layer alignment, and defects. Update the KiCad minimum constraints only after the coupon survives the full process reliably.

## Positive and negative resist reference

- **Positive:** UV-exposed resist becomes easier to dissolve in developer. Areas blocked by opaque artwork remain protected.
- **Negative:** UV-exposed resist becomes harder to dissolve. Areas reached by UV remain protected.

For copper tracks that should remain after etching, the transparent/opaque pattern is opposite between these two resist types. Confirm the exact print polarity from the board-stock instructions and verify it with a small test before exposing a full board.
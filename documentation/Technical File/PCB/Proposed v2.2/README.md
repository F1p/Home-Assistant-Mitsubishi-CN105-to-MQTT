# CN105 Proxy Carrier: proposed v2.2

**Draft. Not built or tested. The current board is still v2.1.**

![Circuit](Circuit_CN105-Proxy-Board-F1p-v2.2-draft.svg)

## Change from v2.1

One 470 Ω resistor in series with each of the four data lines. Nothing else changes, and no firmware change is needed.

| Ref | From | To | Line | Protects |
|-----|------|----|------|----------|
| R1 | U1 (FTC) pin 4 | AtomS3 G38 | FTC to bridge | G38 from 5 V signals |
| R2 | AtomS3 G39 | U1 (FTC) pin 5 | Bridge to FTC | G39 from a fault on the FTC side |
| **R3** | **AtomS3 G7** | **U2 (MEL) pin 4** | **Bridge to adapter** | **G7 from a failed adapter input** |
| R4 | U2 (MEL) pin 5 | AtomS3 G8 | Adapter to bridge | G8 from 5 V signals |

R3 is the one that matters most. R1 and R4 limit the current if the FTC or adapter drives 5 V into a pin rated for about 3.6 V.

## Why

On v2.1 the data lines are plain tracks, so a failed MELCloud adapter input can damage the bridge pin it is connected to. This is suspected, not confirmed, in F1p/Mitsubishi-CN105-Protocol-Decode#68.

With 470 Ω fitted, if the adapter's input shorts to:

- **5 V:** about 11 mA when the bridge sends a 0, and 2 to 3 mA when idle. Within what the pin can handle.
- **12 V:** about 25 mA and 0.3 W in a 0.1 W resistor. Not fully protected.

This protects the bridge. It does not stop an adapter failing because of a supply spike.

## Parts to add

| Name | Designator | Footprint | Quantity | Manufacturer Part | Manufacturer | Supplier Part |
|------|-----------|-----------|----------|-------------------|--------------|---------------|
| 470 Ω 1 % 0.1 W | R1, R2, R3, R4 | 0603 | 4 | 0603WAF4700T5E | UNI-ROYAL | LCSC C23179 |

## Layout notes

- R3: there is room in the straight part of the G7 track, between the 5 pin header and the MEL connector.
- R4: the G8 track is on the bottom layer, so it needs a via to keep all parts on the top side.
- R1, R2: the G38 and G39 tracks run close together on the left side, next to 5 V. Move them apart to the right, between the two headers, to fit 0603 parts.
- All of these places are under the AtomS3, so check the height clearance, including around its Grove socket.

## Check on a prototype

1. Measure the low level at U1 pin 5 and U2 pin 4 while the bridge is sending. It should be well under 0.8 V. A strong pull-up in the FTC or adapter would raise it, and then a smaller value such as 220 Ω is needed.
2. Run with an FTC and both adapter types (MAC-587IF-E and MAC-597IF-E).

## Source

The repository has no schematic source, so the circuit was worked out from the v2.1 Gerbers, the board markings and the AtomS3 Lite pin map. The board is marked with the older ATOM Lite pin names: 25 = G38, 21 = G39, 23 = G7, 33 = G8.

# Wedge Fiddle

**English** | [Deutsch](README.de.md)

Plans for a self-built, wedge-shaped electric violin made of edge-glued spruce: parametric CAD model, dimensioned cutting drawings and parts list.

<img src="bilder/photos/10-fertig.jpg" alt="Finished Wedge Fiddle in front of an amplifier" width="420">

## All parts at a glance

[![Exploded view of all modeled parts](bilder/render/explosion.jpg)](bilder/render/explosion.jpg)

Sheet 1 of the [drawings](cutting-drawings.pdf) shows the same view with part names. Electronics, tuners, strings and screws are not modeled, they are in the parts list.

## Motivation

- I never got comfortable holding a violin with my chin.
- Commercially available products are far beyond the hobby budget of someone allergic to practicing.
- In 2021 I built the physical original by trial and error, with cardboard mock-ups and minimal documentation on paper.
- That minimal documentation has since been lost.
- So here is a new one, made from scratch. Some data, products and details are guesses, though, because they no longer exist or are hard to determine on the assembled instrument (e.g. the exact dimensions of the electronic components).

There is certainly plenty of room for improvement, but this version deliberately stays as close as possible to the instrument I actually built.

## Tools needed

- Drill
- Jigsaw
- Set of chisels
- Carving knife, if needed
- File
- Sandpaper

Bonus: certainly helpful, but I did NOT have these when building it, and it works without them:

- Table saw for more accurate cuts
- Router for the electronics box
- 3D printer for drilling jigs and the like (aligning dowels exactly...)
- CNC router for the truly lazy without any carving skills

## Key facts

- 4 strings (G, D, A, E), vibrating string length approx. 317 mm
- Wooden parts made of 18 mm edge-glued spruce, one 800 × 400 mm board is enough
- Wings angled down by 20°
- Piezo pickup with preamp and battery compartment on the back
- Guitar tuners on the headstock, strings run through the body at the rear
- Adjustable support on a tripod ball head

## Files

| File | Contents |
|---|---|
| `wedge-fiddle.sc` | Parametric model for SolidCraft, including the drawings (names and notes in German) |
| `cutting-drawings.pdf` | 9 drawing sheets (A3), sheet 1 shows all parts with their names |
| `parts-list.csv` / `.xlsx` | Parts, prices and notes; the `.xlsx` also contains the cut list |
| `export/e-geige-gesaegt.step` | Parts as they come off the saw |
| `export/e-geige-geschnitzt.step` | Finished shape after carving and sanding |
| `export/e-geige-geschnitzt.stl` | For viewing in the browser (GitHub displays it directly) |
| `export/e-geige-geschnitzt.glb` | 3D view in color |

The part names in the 3D files are German. Here is what they mean:

| German | English |
|---|---|
| Korpusleiste | Center body |
| Halsbrett mit Kopf | Neck with headstock |
| Fluegel lang / kurz | Long / short wing |
| E-Box | Electronics box |
| Saitenauflage, Ebenholzstreifen | String rest, ebony strip |
| Griffbrett, Steg, Sattel | Fingerboard, bridge, nut |
| Saitenniederhalter | String retainer |
| Kugelkopf | Ball head |
| Stuetze Rundholz / Platte | Support rod / plate |
| Kaufteil | Purchased part |

## Two variants

The model contains two variants that you can switch between in SolidCraft:

- **Säge (sawn):** straight edges, the basis for the cutting drawings (sheets 2 to 5)
- **Geschnitzt (carved):** round neck, faceted headstock, rounded nose of the body, wings sanded flush (sheet 9)

| Sawn | Carved |
|---|---|
| ![Model in the sawn variant](bilder/render/gesaegt.jpg) | ![Model in the carved variant](bilder/render/geschnitzt.jpg) |

## The build in pictures

| | |
|---|---|
| ![Neck roughly carved with a chisel](bilder/photos/5-hals2.jpg) | ![Finished round neck with fingerboard](bilder/photos/6-hals3.jpg) |
| **Neck, roughly carved:** The neck is shaped from the sawn neck board with a chisel. | **Neck, finished:** D profile with a smooth transition into the body. |
| ![Empty electronics box with cutouts](bilder/photos/8-e-box.jpg) | ![Electronics box with the electronics installed](bilder/photos/8-e-box-2.jpg) |
| **Electronics box, empty:** Cutouts for preamp and battery box, at the bottom the compartment for switch and jack. | **Electronics box, fitted:** Preamp, battery box, switch and jack are installed. |
| ![Untreated violin with strings](bilder/photos/9-raw.jpg) | ![Bridge and string rest](bilder/photos/0-teaser.jpg) |
| **Test run before staining:** fully glued, strung and plugged in. | **Bridge and string rest:** Behind the bridge, the strings run over the ebony strip. |
| ![Back with electronics and string ferrules](bilder/photos/11-hinten.jpg) | ![Support with ball head and cord](bilder/photos/12-st%C3%BCtze.jpg) |
| **Back:** Preamp, battery compartment, switch, jack and the four string ferrules. | **Support:** Ball head, round rod and plate. The cord to the strap button is required, the ball head does not carry the weight on its own. |

## Read this before you build

The plans were made from a finished instrument. Some of the dimensions were measured, others are estimates:

- Lip at the start of the neck and tip of the body nose
- Neck profile
- Position of the holes for strap buttons and threaded insert, diameter of the threaded insert
- Holes for the string ferrules, depth of the tuner holes
- Height of the nut, screws of the string retainers

Measure your tuners, ferrules, threaded insert and electronics before you drill. For each part, the parts list says whether the data is complete, estimated or still open.

You set the gap between the string retainers and the wood with the screw. It depends on the string tension and has to be found by trial during assembly.

Print the drawings at “actual size” on A3 and check one dimension with a ruler.

## License

Wedge Fiddle © 2026 Lutz-Peter Hooge. Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/), see `LICENSE`.

Private DIY project, not affiliated with any instrument manufacturer. The license covers only the files in this repository, not any trademark, patent or design rights of third parties. Products mentioned are examples. Build at your own risk, no warranty.

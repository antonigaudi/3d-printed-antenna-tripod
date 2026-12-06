<a id="readme-top"></a>

<div align="center">

[Español](README.md) · **English**

<img src="images/banner_en.png" alt="3D printed antenna tripod for field tests with Meshtastic and MeshCore nodes" width="100%">

### A lightweight 3D printed tripod for field-testing Meshtastic and MeshCore nodes

Antenna up and vertical, the node hanging on the mast, and the whole thing packed as 30 cm rods in your backpack.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)
![No supports](https://img.shields.io/badge/print-no%20supports-3a4a2a)
![PLA](https://img.shields.io/badge/material-PLA-3a4a2a)
![Ø10 mm rods](https://img.shields.io/badge/rods-%C3%9810%20mm-3a4a2a)
![For Meshtastic and MeshCore nodes](https://img.shields.io/badge/nodes-Meshtastic%20%C2%B7%20MeshCore-67ea94)

[![Download STL](https://img.shields.io/badge/Download-STL-ff6b1a?style=for-the-badge)](stl/)
[![Assembly guide (PDF)](https://img.shields.io/badge/Guide-PDF-3a4a2a?style=for-the-badge)](docs/assembly-guide_en.pdf)
[![FreeCAD files](https://img.shields.io/badge/FreeCAD-FCStd-1e2618?style=for-the-badge)](cad/)

<a href="#why">Why</a> ·
<a href="#parts">Parts</a> ·
<a href="#hardware">Hardware</a> ·
<a href="#printing">Printing</a> ·
<a href="#assembly">Assembly</a> ·
<a href="#go-higher-universal-pole-clamp">Pole clamp</a>

</div>

<a id="why"></a>
## Why

When you go out to range-test a **Meshtastic** or **MeshCore** node, the antenna has to be high, vertical, away from
your body and set up the same way every time, so the results can be compared. This tripod is designed for exactly that:
light nodes, one-minute setup and nothing that doesn't fit in a backpack.

<table>
  <tr>
    <td width="40%" align="center"><img src="images/tripod_spin.gif" alt="The assembled tripod spinning" width="100%"></td>
    <td>

📡 **Antenna up and vertical:** the top holds a female SMA bulkhead, antenna above and the cable to the node below.

🔋 **Node on the mast:** the dovetail clamp holds it at any height (or use a zip tie).

🎒 **Fits in a backpack:** it breaks down into 30 cm rods and 8 parts weighing about 100 g of PLA.

📏 **Modular height:** about 0.6 m with one mast rod, 0.95 m with two, and more with each coupler.

🪵 **Go even higher:** the universal pole clamp puts the mast on a stick, a tube or a railing.

🔩 **M3 screws only:** they thread straight into the plastic, so no nuts or inserts are needed.

</td>
  </tr>
</table>

It also works for ham radio or SDR antennas and, with the 3/8" top, for a camera or a ball head.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="parts"></a>
## Parts

All pictures at the same scale:

![The 8 printed parts at the same scale](images/parts_same_scale.png)

| # | Part | Qty | STL | How to recognise it |
|---|------|-----|-----|---------------------|
| 1 | Tripod hub | 1 | [`tripod_hub.stl`](stl/tripod_hub.stl) | The biggest: 3 angled leg sockets and 1 straight up |
| 2 | Foot cap | 3 | [`foot_cap.stl`](stl/foot_cap.stl) | The smallest: a cup with a ball underneath, press fit |
| 3 | Rod coupler | 1 per extra mast rod | [`rod_coupler.stl`](stl/rod_coupler.stl) | Long straight tube with a stop in the middle |
| 4 | Tee cross | 1 | [`tee_cross.stl`](stl/tee_cross.stl) | T shape: through tube and a side arm |
| 5 | SMA top | 1 | [`sma_top.stl`](stl/sma_top.stl) | Mast cap with a flat arm and a 6.6 mm hole for an SMA bulkhead |
| 6 | 3/8" top | 1 (instead of 5) | [`camera_top_3-8.stl`](stl/camera_top_3-8.stl) | Wide head with a side slot for a 3/8"-16 hex bolt |
| 7 | Node clamp | 1 | [`node_clamp_dovetail.stl`](stl/node_clamp_dovetail.stl) | Through tube with a dovetail to hang the node |
| 8 | Universal pole clamp | 1–2 | [`pole_clamp.stl`](stl/pole_clamp.stl) | Block with a V at the back and two strap slots |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="hardware"></a>
## Hardware

- Ø10 mm rods, 300 mm long (aluminium, fibreglass, steel or wooden dowel): 3 for the legs, 2 or more for the mast and 1 for the tee cross arm.
- 10 × M3×8 screws, plus 2 × M3×10 for the pole clamp.
- For the SMA top, a female SMA bulkhead (1/4"-36 thread) and a pigtail to the node. For the 3/8" top, a 3/8"-16 hex head bolt.
- For the pole clamp, 2 hose clamps up to 12 mm wide or 2 zip ties up to 9 mm.

<a id="printing"></a>
## Printing

The STL files are already in the right orientation for printing. Load them as they are.

| Setting | Value |
|---------|-------|
| Material | PLA (PETG also works) |
| Nozzle / layer | 0.4 mm / 0.24 mm (first layer 0.2 mm) |
| Walls | **8** on the tripod hub, 6 on the other parts, 4 on the pole clamp |
| Infill | 40 % gyroid (25 % on the pole clamp) |
| Supports | None |
| Adhesion | **Brim** on the tripod hub and the rod coupler; skirt on the rest |

> [!TIP]
> The tripod hub prints upside down: it is tall and stands on a small base, so keep the brim.

> [!NOTE]
> The rod holes are Ø10.4 mm. If your printer makes small holes tighter than usual, run a drill bit through them.
> The thick walls make the plastic solid where the M3 screws thread in.

<details>
<summary><b>Print time and PLA per part</b> (measured on a delta printer at these settings)</summary>

| Part | Time | PLA |
|------|------|-----|
| Tripod hub | 1 h 53 min | 32 g |
| Foot caps (×3) | 58 min | 15 g |
| Rod coupler | 50 min | 14 g |
| Tee cross | 46 min | 13 g |
| SMA top | 38 min | 10 g |
| 3/8" top | 50 min | 14 g |
| Node clamp | 44 min | 12 g |
| Pole clamp | 2 h 11 min | 38 g |

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="assembly"></a>
## Assembly

The [illustrated guide](docs/assembly-guide_en.pdf) shows every step. In short:

<table>
  <tr>
    <td align="center" width="25%"><img src="images/assembly_step1.png" alt="Step 1: legs" width="200"><br><b>1 · Legs</b></td>
    <td align="center" width="25%"><img src="images/assembly_step2.png" alt="Step 2: foot caps" width="200"><br><b>2 · Feet</b></td>
    <td align="center" width="25%"><img src="images/assembly_step3.png" alt="Step 3: mast and coupler" width="200"><br><b>3 · Mast</b></td>
    <td align="center" width="25%"><img src="images/assembly_step4.png" alt="Step 4: top and accessories" width="200"><br><b>4 · Top and accessories</b></td>
  </tr>
</table>

Orange shows what you add in each step.

1. **Legs:** push a rod all the way into each angled socket of the hub and tighten the 3 M3 screws. Don't overtighten them.
2. **Feet:** press a foot cap onto the end of each leg, ball down.
3. **Mast:** put a rod in the top socket. For more height, add a coupler, then another rod.
4. **Top and accessories:** slide the tee cross and the node clamp onto the mast, then fit the SMA or 3/8" top.

<a id="go-higher-universal-pole-clamp"></a>
### Go higher: universal pole clamp

<img src="images/pole_clamp_mounted.png" alt="Pole clamp mounted on a pole" align="right" width="140">

Rest the V against the pole (Ø12 to Ø50 mm: broomstick, tube, vertical railing), pass two hose clamps through the
slots and tighten them. Slide the mast rod through the vertical hole and lock it at any height with the 2 front M3×10
screws. For a sturdier mast, use two clamps at different heights.

<br clear="right">

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Files

```
stl/     print-ready STL files (already oriented)
cad/     FreeCAD 1.1 files: antenna_tripod_parts.FCStd (all parts) and antenna_tripod_assembly.FCStd
docs/    assembly guide (PDF) in Spanish and English
images/  renders
```

## License

> [!IMPORTANT]
> [CC BY-NC-SA 4.0](LICENSE): you can print, remix and share this design as long as you credit the author, don't use it
> commercially and share your remixes under the same license. If you want to sell prints, ask the author first.

<div align="center">

Did it help with your tests? Give the repo a ⭐ and share a photo of your setup in *Issues*.

</div>

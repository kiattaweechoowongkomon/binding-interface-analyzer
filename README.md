# Binding Interface Analyzer

**Analyse a protein–ligand binding interface in your browser. No install, no upload, no account.**

Drop a PDB file in and get the contact network six ways: a Discovery-Studio-style 2D map, a
LigPlot⁺-style plot, an interactive 3D view, a per-atom contribution map, an interaction
fingerprint, and an interface wheel — plus a contact table, a written summary, and SVG/PNG/CSV export.

Everything runs as a single HTML file in your own browser. **Your structure never leaves your
computer** — there is no server, no upload step, and nothing is logged. That matters if you work
on unpublished structures.

### ▶ [Open the app](https://kiattaweechoowongkomon.github.io/binding-interface-analyzer/)

![The app analysing streptavidin–biotin](docs/hero.png)

---

## Why this exists

The usual tools each solve part of the problem. Discovery Studio draws a beautiful 2D map but is
commercial and Windows-only. LigPlot⁺ and PLIP are excellent but need installing, and PLIP's web
server means uploading your coordinates. PyMOL shows you 3D but won't give you a publication-ready
2D diagram.

This tool does the geometry itself, in JavaScript, and renders every view from one analysis — so
the 2D map, the 3D scene, and the summary paragraph can never disagree with each other. Change a
cut-off and all six views update together.

## Quick start

1. Open the link above.
2. Click **Load demo · 1STP streptavidin–biotin** to see it working, or drop your own `.pdb` file
   on the panel at the left.
3. Pick the bound ligand from the dropdown (waters, ions, and common cryoprotectants are filtered
   out automatically).
4. Move between the tabs. Click any residue in any view to highlight it in the others.
5. **Export SVG / PNG / CSV** exports whichever tab you are looking at.

Want to run it offline? Download `index.html` and open it by double-clicking. That is the whole
program. Opened locally, the **Fetch** button also works, so you can pull a structure straight from
the RCSB PDB by its four-character ID.

## What it detects

Contacts are assigned from the 3D coordinates using distance, angle, and ring-plane geometry.
Where hydrogen atoms are present in the file they are used for donor–H···acceptor angles;
otherwise heavy-atom distance criteria apply. Every cut-off is adjustable from the sidebar.

| Interaction | Criterion (default) |
|---|---|
| Conventional hydrogen bond | N/O/S/F pair ≤ 3.5 Å, D–H···A ≥ 120° when H present, ≥ 2.2 Å |
| Carbon hydrogen bond | C···O/N ≤ 3.6 Å |
| Water bridge | ordered water within 3.5 Å of both ligand and protein |
| Halogen bond | ligand F/Cl/Br/I ··· O/N/S ≤ 3.5 Å |
| Salt bridge | charged side-chain group ··· opposite ligand group ≤ 4.0 Å |
| π–cation / π–anion | ring centroid ··· charged group ≤ 6.0 Å |
| π–π stacked / T-shaped | centroid separation ≤ 5.5 Å, classified by interplanar angle |
| π–sulfur, amide–π | centroid ··· S or amide plane ≤ 5.5 Å |
| π–alkyl, alkyl | ring centroid or sp³ carbon ··· apolar side chain ≤ 5.5 / 4.5 Å |
| van der Waals | closest heavy-atom approach ≤ 4.5 Å with no directional interaction |

Ligand chemistry is perceived from the coordinates alone: bonds from covalent radii, rings by
cycle detection, aromaticity from planarity, and bond orders (single, double, triple) from bond
lengths. No connectivity records or chemical component dictionary are needed.

### How it was checked

Running the bundled 1STP demo reproduces the published streptavidin–biotin network: hydrogen bonds
to Asn23, Tyr43, Ser27, Ser45, Asn49, Ser88 and Thr90, the Asp128 contact to the ureido nitrogen,
the ordered water bridge, and the Trp79/92/108 hydrophobic box. If you change the code, run the
demo and check those residues still appear.

## The views

### 2D interaction map
Residue bubbles around a flat depiction of the ligand, coloured by interaction type in the
convention most people already read. The ligand sketch is a PCA projection of the real 3D
coordinates — it is a projection of the deposited geometry, not a cleaned-up chemical drawing.

![2D interaction map](docs/view-2d.png)

### LigPlot style
Hydrogen-bonding residues are drawn as explicit side-chain skeletons, rotated so the contacting
atom faces the ligand, with bond lengths printed on green dashed lines. Hydrophobic contacts
appear as the familiar eyelash arcs. Adjustable size and spread.

![LigPlot-style plot](docs/view-ligplot.png)

### 3D view
The same contacts drawn on the real structure with [3Dmol.js](https://3dmol.csb.pitt.edu/).
π interactions run between true ring centroids, so stacking geometry reads correctly from any
angle. Presets for default, PyMOL-like, and dark styling; optional molecular surface of the pocket.

![3D view](docs/view-3d.png)

### Atom contribution map
*Which part of the molecule is doing the work.* Each ligand atom carries a halo sized by the
weighted interactions it makes and coloured by the dominant type, beside a ligand-atom × residue
matrix where square size tracks closeness of approach. Useful when deciding where a scaffold has
room to grow.

![Atom contribution map](docs/view-atommap.png)

### Interface fingerprint
Residues along the sequence against interaction type, with a weighted strength bar per residue.
Export two of these and put them side by side to compare ligands or docking poses.

![Interface fingerprint](docs/view-fingerprint.png)

### Interface wheel
Residues arranged by sequence position around a ring, inner band showing the dominant interaction,
outer bars showing contact strength, and chords running to the ligand atoms actually touched.

![Interface wheel](docs/view-wheel.png)

### Contact table and written summary
Every contact with its distance, atom pair and geometry, sortable and exportable as CSV. The
Summary tab additionally writes the interface up as prose — in **English or Thai** — with a methods
sentence that states the cut-offs actually used, ready to paste into a manuscript and check.

## Limitations — please read before citing

- **Geometry only.** No force field, no energy, no desolvation. A detected contact is a geometric
  observation, not a measure of binding affinity, and the "strength" bars are a weighted contact
  count for ranking within one structure, not kcal/mol.
- **Protonation is not modelled.** Most crystal structures have no hydrogens, so donor/acceptor
  assignment falls back to distance. Histidine tautomers and ionisation states are not predicted.
  Run your structure through a protonation tool first if that matters for your conclusion.
- **One ligand copy at a time**, and only the first model of an NMR ensemble. Alternate
  conformations other than A are ignored.
- **Symmetry mates are not generated.** If part of a pocket comes from a neighbouring asymmetric
  unit, those contacts will be missing — build the biological assembly first.
- **The 2D depiction is a projection**, so a markedly non-planar ligand will look crowded. Use the
  mirror and spread controls.
- **Formal charges are inferred** from element and connectivity, so salt bridges to unusual
  chemotypes may be missed or over-called.

Treat the output as a fast, reproducible first pass that you then check — not as an oracle.

## Running it yourself

```bash
git clone https://github.com/kiattaweechoowongkomon/binding-interface-analyzer.git
cd binding-interface-analyzer
# open index.html in a browser — that is all
```

There is no build step, no package manager and no dependency to install. The only external
resource is 3Dmol.js, loaded from a CDN when you first open the 3D tab; every other view works
with no network at all.

Hosting your own copy: any static host works, including GitHub Pages — just serve `index.html`.

## Contributing

Bug reports with the PDB ID (or a minimal file) and the tab involved are the most useful thing you
can send. If a contact looks wrong, say what you expected and why — a literature reference for
that complex helps a lot.

The whole program is one commented HTML file. The analysis code is near the top (`parsePDB`,
`perceiveLigand`, `analyze`), and each view is a `render*` function that takes the same analysis
result. Adding a view means writing one more of those.

## Credits and licence

Released under the [MIT licence](LICENSE) — free for academic and commercial use, modification and
redistribution, with attribution.

- 3D rendering by [3Dmol.js](https://3dmol.csb.pitt.edu/) (Rego & Koes, *Bioinformatics* 2015),
  BSD-licensed, loaded from CDN.
- The bundled demo structure is PDB entry **1STP** (streptavidin–biotin, Weber *et al.*, 1989),
  from the [RCSB PDB](https://www.rcsb.org/structure/1STP).
- The 2D map follows the colour conventions that Discovery Studio made familiar, and the LigPlot
  view follows the drawing conventions of LigPlot⁺ (Laskowski & Swindells, *J. Chem. Inf. Model.*
  2011). This project is an independent implementation and is not affiliated with, derived from,
  or endorsed by either program.

If this tool helped with published work, please cite it using [CITATION.cff](CITATION.cff) and
cite 3Dmol.js and the original structure authors as well.

---

# ภาษาไทย

**วิเคราะห์บริเวณจับยึดระหว่างโปรตีนกับลิแกนด์ในเบราว์เซอร์ ไม่ต้องติดตั้ง ไม่ต้องอัปโหลด ไม่ต้องสมัครสมาชิก**

ลากไฟล์ PDB ลงไป แล้วได้ภาพเครือข่ายอันตรกิริยาหกแบบ: แผนที่ 2 มิติแบบที่คุ้นตา, ภาพแบบ LigPlot⁺,
มุมมอง 3 มิติแบบโต้ตอบได้, แผนที่การมีส่วนร่วมรายอะตอม, ลายนิ้วมืออันตรกิริยา และวงล้อบริเวณจับยึด
พร้อมตารางรายการสัมผัส บทสรุปเป็นย่อหน้า และการส่งออกเป็น SVG / PNG / CSV

ทั้งหมดทำงานเป็นไฟล์ HTML ไฟล์เดียวในเบราว์เซอร์ของคุณเอง **โครงสร้างของคุณไม่ถูกส่งออกไปไหนทั้งสิ้น**
ไม่มีเซิร์ฟเวอร์ ไม่มีขั้นตอนอัปโหลด และไม่มีการเก็บบันทึก — สำคัญมากถ้าคุณทำงานกับโครงสร้างที่ยังไม่ตีพิมพ์

### ▶ [เปิดใช้งาน](https://kiattaweechoowongkomon.github.io/binding-interface-analyzer/)

## เริ่มใช้งาน

1. เปิดลิงก์ด้านบน
2. กด **Load demo · 1STP streptavidin–biotin** เพื่อดูตัวอย่าง หรือลากไฟล์ `.pdb` ของคุณลงบนแถบด้านซ้าย
3. เลือกลิแกนด์จากเมนู (น้ำ ไอออน และสารช่วยตกผลึกถูกคัดออกให้อัตโนมัติ)
4. สลับดูตามแท็บ คลิกกรดอะมิโนในมุมมองไหนก็ได้ แล้วมันจะไฮไลต์ข้ามมุมมองให้
5. ปุ่ม **Export SVG / PNG / CSV** จะส่งออกภาพของแท็บที่เปิดอยู่

อยากใช้แบบออฟไลน์ ดาวน์โหลดไฟล์ `index.html` ไฟล์เดียวแล้วดับเบิลคลิกเปิดได้เลย — นั่นคือทั้งโปรแกรม
และเมื่อเปิดจากเครื่องตัวเอง ปุ่ม **Fetch** จะใช้งานได้ด้วย คือดึงโครงสร้างจาก RCSB PDB ด้วยรหัส 4 ตัวอักษรได้ทันที

## สิ่งที่ตรวจจับได้

ระบุอันตรกิริยาจากพิกัด 3 มิติโดยใช้ระยะทาง มุม และระนาบของวงแอโรมาติก ถ้าในไฟล์มีอะตอมไฮโดรเจน
จะใช้คำนวณมุม D–H···A ด้วย ถ้าไม่มีก็ใช้เกณฑ์ระยะระหว่างอะตอมหนัก ปรับระยะตัดได้ทุกค่าจากแถบด้านซ้าย
ครอบคลุมพันธะไฮโดรเจนแบบปกติและแบบคาร์บอน สะพานน้ำ พันธะฮาโลเจน สะพานเกลือ π–cation / π–anion
π–π ทั้งแบบซ้อนขนานและตัวที π–sulfur amide–π π–alkyl alkyl และแรงแวนเดอร์วาลส์
(ดูตารางเกณฑ์ในหัวข้อ *What it detects* ด้านบน)

เคมีของลิแกนด์อ่านจากพิกัดล้วน ๆ — สร้างพันธะจากรัศมีโควาเลนต์ หาวงด้วยการตรวจไซเคิล ตัดสินความเป็น
แอโรมาติกจากความเป็นระนาบ และเดาลำดับพันธะจากความยาวพันธะ จึงไม่ต้องมี CONECT หรือพจนานุกรมสารเคมี

## ข้อจำกัดที่ควรอ่านก่อนนำไปอ้างอิง

- **ใช้เรขาคณิตล้วน** ไม่มีสนามแรง ไม่มีพลังงาน การตรวจพบการสัมผัสเป็นการสังเกตเชิงเรขาคณิต
  **ไม่ใช่** ค่าความแรงการจับ และแท่ง "ความแรง" เป็นการถ่วงน้ำหนักจำนวนการสัมผัสเพื่อจัดอันดับ
  **ภายในโครงสร้างเดียวกัน** เท่านั้น ไม่ใช่หน่วย kcal/mol
- **ไม่ได้จำลองสถานะโปรตอน** โครงสร้างผลึกส่วนใหญ่ไม่มีไฮโดรเจน การระบุผู้ให้/ผู้รับจึงอาศัยระยะทาง
  และไม่ได้ทำนาย tautomer ของฮิสทิดีน ถ้าประเด็นนี้มีผลต่อข้อสรุป ควรเติมไฮโดรเจนด้วยโปรแกรมเฉพาะก่อน
- **วิเคราะห์ทีละลิแกนด์** และใช้เฉพาะโมเดลแรกของไฟล์ NMR ส่วน alternate conformation จะใช้เฉพาะ A
- **ไม่สร้าง symmetry mate** ถ้าโพรงบางส่วนมาจากหน่วยข้างเคียง การสัมผัสส่วนนั้นจะหายไป
  ควรสร้าง biological assembly ก่อน
- **ภาพ 2 มิติเป็นการฉายภาพ** ลิแกนด์ที่ไม่เป็นระนาบมาก ๆ จะดูแน่น ใช้ปุ่ม mirror และ spread ช่วย
- **ประจุเป็นการอนุมาน** จากธาตุและการเชื่อมต่อ สะพานเกลือกับโครงสร้างแปลก ๆ อาจพลาดหรือเกินจริงได้

ควรใช้เป็นการวิเคราะห์รอบแรกที่เร็วและทำซ้ำได้ แล้วตรวจสอบต่อ ไม่ใช่ใช้เป็นคำตอบสุดท้าย

## สัญญาอนุญาตและการอ้างอิง

เผยแพร่ภายใต้ [สัญญาอนุญาต MIT](LICENSE) ใช้ได้ฟรีทั้งงานวิชาการและเชิงพาณิชย์ ดัดแปลงและเผยแพร่ต่อได้
ขอเพียงให้เครดิต หากนำไปใช้ในงานตีพิมพ์ กรุณาอ้างอิงตาม [CITATION.cff](CITATION.cff)
และอ้างอิง 3Dmol.js รวมถึงผู้สร้างโครงสร้างต้นฉบับด้วย

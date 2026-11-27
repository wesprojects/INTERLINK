INTERLINK CAD PARTS LIBRARY  (build 2026-11-27.11)
INTERLINK-parts-library.dxf  DXF R2000 (AC1015; CAP rejects R12).  INTERLINK-parts-library.dwg  AutoCAD 2018 copy.
Made by tools/make_cad_library.py (python, ezdxf). Units: inches, 1 drawing unit = 1 in ($INSUNITS 1, $MEASUREMENT 0);
mm sources converted exactly (1 in = 25.4 mm). Model space shows one insert of every block: plan column left, 3D right.

BLOCKS  (P_ = 2D plan: closed LWPOLYLINEs only, real size; 3_ = 3D: ACIS 3DSOLIDs from closed meshes)
 Part           Tag       Key sizes, mm                                          Origin
 5CDDCSTART     START     housing 114.6 x 46 x 43.7, ears 148.6 x 37.2 x 2.5,     housing center on the mounting face
                          holes on 131.6 x 22 centers (8 x 3 slots); wall cord 1800 Dia 7.5 + plug; tail 100 Dia 10 + plug 79.7 x 33.8 x 19.4
 5CDDCCONN      CONN      56 along the ports, faces 36 x 39.3, flange 59.5 x 12 x 3.5, holes Dia 5.5 at 46   port-axis middle
 5CDDCEXT       EXT       plugs 70.5 x 33.8 x 16.9 and 70.3 x 33.8 x 19.6, cable 1800 Dia 10        female plug end
 5CDPWR2WH-GST  CLAMP     body 157 x 64.9 x 67 at 23.1-90.1 above the top, reach 87, clamp 80 wide,   table edge, tabletop
                          arm 45.4, jaw 35 at 46 below, overall 157.1; cord 1800 Dia 10 + plug 70.3 x 33.8 x 19.6
 VOYA-CONCEPT   BUILT-IN  concept unit: lid 180 x 70, cut-out 140 x 43 R6, 44 deep                 cut-out center, tabletop
 5CSD-TT6072-DG BASE      frame 1258 long (model size), feet 712.6 deep, frame top 725 above the floor  column axis, floor
 TABLE_48x24, _48x30, _60x24, _60x30, _72x24, _72x30: top W x D x 1 in (2D rectangle + 3D box), finished height 29 in,
   plus a nested P_5CSD-TT6072-DG. Back edge at y = 0, front toward -y, left end at x = 0. Tables carry no CAP attributes.
 Cords are drawn straight at full length. Power parts: x along the unit, z = 0 at the table underside (tabletop for
 CLAMP and BUILT-IN), the part hangs toward -z.

LAYERS  A-FURN-P-POWR / A-FURN-3-POWR (5)  A-FURN-P-WKSF / A-FURN-3-WKSF (1)  A-FURN-P-BASE / A-FURN-3-BASE (3)
        CAPTAG (7, attribute definitions)  A-ANNO-NOTE (7, labels).  Text style MONOTXT (monotxt.shx) for tags.

CAP ATTRIBUTES  P_ blocks, in this order: CAPPN (part number), CAPPD (description), CAPMG CNK, CAPMC blank, CAPGC,
 CAPALIAS1-3, CAPBLDG, CAPFLOOR, CAPDEPT, CAPPERSON, CAPPL 0.0000, CAPTG (visible tag), CAPQT 1, CAPDH 0.
 3_ blocks: CAPPN, CAPMG, CAPMC, CAPQT, CAPTG, CAPDH. All hidden (height 0.001) except CAPTG.
 A table nests only the P_ base (counted once); CAP shows its 3_ twin in the 3D view. In plain AutoCAD 3D the
 TABLE blocks show the top and the 2D base outline.

BASE HEIGHT  The frame model's top is at 725 mm (28.543 in); the owner's top underside is 28 in (29 in finished minus
 1 in top). The base block is not stretched or lowered: it stands on the floor (glides at z = 0), so the modeled
 frame top sits 0.543 in (13.8 mm) inside the top. To be confirmed: the real frame-top height under a 29 in top. The base column axis is 0.75 in toward the back edge from the top's
 center (the app's default top shift). The real frame adjusts 1055-1655 mm; the block uses the modeled 1258 mm, so on
 48 in tops it is 0.76 in longer than the top at each end. Its feet (712.6 mm) reach about 2 in past both edges of a
 24 in deep top.

SOURCES  Vendor drawings and STEP files in the project root (5CDDCSTART_, 5CDDCCONN_, 5CDDCEXT_, 5CDPWR2WH-GST_),
 the built-in unit's specification card, src/data/base.ts (frame boxes) and public/models/zf78-frame.bin (glide pads).
 Measured, not dimensioned (scaled from drawing vectors or STEP): starter ear width 37.2, ear radius 6.5, ear
 thickness 2.5, slot size, cord diameters 7.5 and 10, cord heights, both plugs; connector flange thickness 3.5 and
 4.0 offset, housing 33 x 30.7; extension plug sections and cable Dia 10; clamp body depth 64.9, plate and arm 5.0.
 Drawing note: the starter section is dimensioned 46 wide (STEP 46.1), not 45.

NOT IN THE VENDOR FILES (left out or simplified)
 - Clamp-on unit: cord diameter and plug size (the extension cord STEP values for the same 14 AWG GST cable and male
   plug are used); where the cord leaves the clamp (drawn straight back from the clamp, 60 mm below the top); the
   tilted, rounded body shape (drawn as its box); the screw and knob (omitted).
 - Built-in concept unit: lid thickness, lid corner radius, cord diameter and route (3D shows the body only; no cord;
   the 3 m cord length is not drawn).
 - Starter: ear cord notches and plug prongs in 3D (the prongs are in the plan block); housing details.
 - Base: modesty panel and its brackets other than the two bracket boxes in base.ts; frame parts not in base.ts.

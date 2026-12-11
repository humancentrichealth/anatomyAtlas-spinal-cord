# Asset status — spinal_cord

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `spinal_cord` |
| system | nervous |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/spinal_cord.vibe` (23493 bytes) |
| working_dir | `working/spinal_cord/` |
| working_10d_bytes | 122944 |
| stills_present | true |
| teaching_cut | working/spinal_cord/  
  stamp `20261202-132503-486429-44788-d5717692`  
  HMC SHA-256 `8e14e3be9f146af6e59107e2afb51ba1b6685907abced96647231c373eb0a81f` |
| named_parts | cervical cord, thoracic cord, lumbar cord, cauda equina, paired spinal-nerve roots (cervical, thoracic, lumbar) |
| recipe | tapering wrap loft remesh 0.22 CC1 clay r=9.6 then 9.8; named C/T/L colour-band lofts (no remesh); six cauda-equina extrudes; three paired root extrudes; sagittal bisect of the three bands fill_cap false. No hollow-shell union. compile_emf [6,6,6]. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named cervical, thoracic and lumbar cord plus a cauda-equina bundle and a few paired roots so injury level (tetra- vs paraplegia), cauda equina syndrome, and spina bifida have a structure a welfare conversation can point at.

## Evidence

Native front still: peach cervical band superior, plum thoracic band (longest), gold lumbar band with a mild enlargement then taper, ivory cauda-equina fan inferior, three pairs of yellow roots leaving at C/T/L. Three-quarter and turnaround repeat the same five territories. Side still shows the sagittal curve and the same colour split; roots read as short laterals. Cutaway front and three-quarter are a sagittal half: patient-left roots and left cauda strands are gone; remaining C/T/L bands, right roots, and three cauda strands stay nameable. Live wrap `.10d` is 6300416 bytes; native live preview failed (`10d vertex count exceeds the selected loader profile`). Bands are faceted lofts, not a single wall-grown cord. Enlargements are mild. Not 31 roots. Not pathology-grade. Not promoted.

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.
- Live wrap remesh+CC blew the preview vertex budget; named organ stills are the evidence.

## Next delta

Deepen cervical and lumbar enlargements on the wrap. Seat the colour bands as remeshed overlays that still read as one cord. Keep the cauda fan and paired roots.

## History

- 2026-12-02 — Independent supervisor confirmed **teaching_cut** (C/T/L, cauda, paired roots). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R2-CORD teaching CAD v1 produced. Native stills opened. Alleged **teaching_cut**. Visual gate **FAIL**. EXIT=0 after two E701 retries (empty left-side bisects; degenerate thin remesh). Stamp `20261202-132503-486429-44788-d5717692`. Working `.10d` 122944 bytes.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 1695 bytes. Working `.10d` 11520 bytes.

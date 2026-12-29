# Credits

BioSensor is built on the work of the upstream [Mesa](https://gitlab.freedesktop.org/mesa/mesa) Turnip and ir3 developers. Each release below lists the work from other projects it uses, and how it was used.

Third-party license notices for every release are included in `NOTICE.txt`, both in this repository and inside each release package.

## BioSensor MK-VI

| Source | License | Used in BioSensor | How |
| --- | --- | --- | --- |
| [Mesa](https://gitlab.freedesktop.org/mesa/mesa) commits merged after the base revision | MIT | LRZ with input attachments, 8/16-bit conversion folding, indirect `gl_DrawID`, Adreno 7xx early preamble and Adreno 830 indexed-draw workarounds, binning preamble on Adreno 710/720/722, descriptor heap loads, fragment density map tile layout, register merging, descriptor ID allocation, pipeline state fixes, game profiles | Ported and adapted |

## BioSensor MK-V

| Source | License | Used in BioSensor | How |
| --- | --- | --- | --- |
| [ARMSX2 Turnip](https://github.com/bmdhacks/armsx2-turnip) | MIT (Mesa) | Adreno 845/850 IDs, atomic syncobj reset, timeline waiters woken on device loss, early-Z for depth-writing shaders, dynamic-state copy skips, merged binary waits, timeline waits ending on device loss, Adreno 7xx render-backend restore after preemption | Ported and adapted |
| [Igalia RFC, Mesa merge request 45973](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/45973) by Danylo Piliaiev | MIT | A2 alpha precision workaround | Ported onto BioSensor's descriptor loading |
| [DroidDeck DD-Turnip](https://github.com/Droid-Deck/Drivers) | GPL-3.0 | Adreno 8xx LRZ control reset, 32-bit offset wrap, pipeline layout set clamp, retained link-time NIR, command-stream buffer release | Same issues fixed with BioSensor's own implementations; no code copied |
| Qualcomm Adreno driver | Proprietary | Register values and command sequences for mesh shaders, interlock, LRZ and fragment density map | Studied through command-stream captures; no code used |

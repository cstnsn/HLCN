# HLCN

HLCN is an Android camera application built around the HALCYON full-pipeline imaging engine.

## Full-pipeline imaging

HLCN is designed around one continuous full-pipeline imaging path: Camera2 multi-frame JPEG/RAW capture, alignment and raw-domain fusion where supported, linear-light tone reconstruction, CCM color correction, a 65x65x65 style LUT, skin-tone protection, chroma-preserving highlight roll-off, edge-aware detail reconstruction, and final sRGB/Rec.709 output.

## Features

- Seven modes: Night, Portrait, Photo, Master, X2D, XPAN and Video
- RAW/DNG capture and multi-frame raw fusion on supported devices
- HALCYON engine with 65x65x65 style LUT
- AI composition, pose guide, super-resolution, detail, dehaze, skin, beauty, document and night-clean tools
- 10,795 online LUT links with selectable mirrors and progress notifications
- English and Chinese interface

## Build

```bash
cd cam
bash build.sh
```

## License

GNU General Public License v3.0. See LICENSE.

HLCN is a personal, unofficial project and is not affiliated with Hasselblad.

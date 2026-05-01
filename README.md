# SainSmart Genmitsu Tool Library for Fusion 360

***WARNING FIX MADE BY CLAUDE CODE -- YOUR MILEAGE MAY VARY. DOUBLE CHECK ALL SETTINGS BEFORE USING THESE TOOL SETTINGS***

Fixed Fusion 360 tool library files for the **SainSmart Genmitsu 3018** CNC router, in both imperial (inches) and metric (mm).

- `SainSmart Bits F360 3018-Inches(V3.0).json` — 229 tools, inches
- `SainSmart Bits F360 3018-Metric(V3.0).json` — 229 tools, millimeters

Includes V-bits, flat end mills, ball end mills, tapered mills, and drills with feed/speed presets for softwood, hardwood, and other common materials.

## Installation

1. Download the JSON file for your preferred unit system
2. Close Fusion 360
3. Copy the file to:
   ```
   %APPDATA%\Autodesk\CAM360\libraries\Local\
   ```
4. Open Fusion 360 — the library will appear under **Manage → Tool Library → Local**

Alternatively, use **Import** inside the Tool Library dialog.

## What was wrong with the original files

The original V3.0 files from SainSmart failed to load in Fusion 360 (2025/2026 releases) due to several schema issues that were fixed here:

| Issue | Detail |
|---|---|
| Wrong schema version | `"version": 18` — current Fusion requires `26` |
| Invalid `reference_guid` | All 229 tools had the literal placeholder `"<NEW TOOL GUID>"` instead of a valid value |
| Missing `assemblyGaugeLength` | Required geometry field absent from every tool |
| Wrong drill preset schema | Drill presets used milling fields (`v_f`, `stepdown`, etc.) instead of drill-specific fields (`v_f_plunge`, `v_f_retract`, `use-feed-per-revolution`) |
| Empty presets | Two flat end mills (Genmitsu SN06A) had no presets at all |

# DDC Windows Converters — Proprietary Software

> **The DDC binaries are NOT MIT-licensed.**
> They are proprietary software licensed under the
> DataDrivenConstruction Proprietary Software License and the
> DataDrivenConstruction Terms of Use and EULA at
> <https://datadrivenconstruction.io/term-of-use-and-eula/>.
>
> See [LICENSE-PROPRIETARY.txt](./LICENSE-PROPRIETARY.txt) and
> [EULA.txt](./EULA.txt) in this folder, and [NOTICE](../NOTICE)
> at the repository root, for the full terms.

> **Licence: free for non-commercial use, and for commercial use of up to 10 conversions per calendar month per organisation**
> (not for integration into a product or service offered to others). Any other commercial use of the DDC converters requires a licence on
> request: [info@datadrivenconstruction.io](mailto:info@datadrivenconstruction.io). Commercial use means use by or
> for a business or organisation, in paid work or services (including processing files for clients), in
> revenue-generating projects, or inside a product, service or SaaS offered to others. Personal learning,
> research, teaching and non-profit evaluation are non-commercial. Terms: [EULA](../EULA.md) and
> [LICENSE-PROPRIETARY](../LICENSE-PROPRIETARY). The MIT-licensed `ddc-tools` and the documentation are a separate, open-source licence.

## Converters in this folder

Each sub-folder is a ready-to-run **portable** build for Windows 10/11 x64 (unpack nothing, just use it).
Installers (`Setup.exe`) and zip packages of every version are on the
[Releases page](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases).
Current release: see the [latest release](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/latest).

| Product | Version | Folder (portable) | Installer / zip in the release | What it does |
|---|---|---|---|---|
| DDC RVT Converter | 2.0 | [`DDC_RVT_Converter/`](./DDC_RVT_Converter/) | [Setup](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2.0.2/DDC-RVT-Converter-2.0.2-Setup.exe) / [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2.0.2/DDC-RVT-Converter-2.0.2-portable.zip) | Reads `.rvt` / `.rfa` files saved by Revit 2016–2027. Writes GLB, JSON summary/report, optional property tables and IFC4. Desktop app `RVT Converter.exe` and CLI `cli\RVTconverter.exe`. |
| DDC RVT-to-IFC | 2.0 | [`DDC_RVT_to_IFC/`](./DDC_RVT_to_IFC/) | [Setup](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2.0.2/DDC-RVT-to-IFC-2.0.2-Setup.exe) / [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2.0.2/DDC-RVT-to-IFC-2.0.2-portable.zip) | Same command line as DDC RVT Converter; the desktop app exports IFC by default, with property sets, quantities, classification and materials. |
| DDC IFC to Excel | 2.0.0 | [`DDC_IFC_to_Excel/`](./DDC_IFC_to_Excel/) | [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-IFC-to-Excel-2.0.0-portable.zip) (portable package) | Reads IFC2x3 / IFC4 (STEP and IFCZIP). Writes `Name.xlsx` and `result.json`. |
| DDC CAD drawing (.dwg) to Excel | 2.0 | [`DDC_CAD_Drawing_to_Excel/`](./DDC_CAD_Drawing_to_Excel/) | [Setup](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-DWG-to-Excel-0.4.1-Setup.exe) / [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-DWG-to-Excel-0.4.1-portable.zip) | Reads `.dwg` drawings. Writes `.xlsx`, `.csv`, `.jsonl`, `.dxf`, `.svg`, `report.json`, `REPORT.txt`. |
| DDC Data Viewer | 2.0 | [`DDC_Data_Viewer/`](./DDC_Data_Viewer/) | [Setup](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-Data-Viewer-0.1.2-Setup.exe) / [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-Data-Viewer-0.1.2-portable.zip) | Free desktop viewer for XLSX / CSV / JSONL / Parquet tables with linked GLB / DAE 3D models. |
| DDC Excel add-in | 2.0 | [`DDC_Excel_Addin/`](./DDC_Excel_Addin/) | [zip](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases/download/v2026.10.0/DDC-Excel-AddIn-2026.10.0-unsigned.zip) | Excel add-in: imports RVT, IFC and DWG as tables through the converters above (downloaded on first use, SHA-256 checked). Documentation only in this folder. |
| DDC Excel to Revit (add-in) | — | [`DDC_Update_Revit_from_Excel/`](./DDC_Update_Revit_from_Excel/) | distributed separately | Add-in for Revit: round-trip updates from tabular data into a Revit model. Documentation and samples only. |

Each tool writes a report (`report.json` / `REPORT.txt` / `result.json`) with what was read and what was skipped; as with any conversion, verify results on your own data. DGN is not supported.

## Quick start

1. Clone or download this repository (or just the sub-folder you need). Keep the product folder intact.
2. Run a converter from the command line (from this folder):

```bat
:: Revit file -> GLB + JSON in "Project.converted" beside the input
DDC_RVT_Converter\cli\RVTconverter.exe "C:\Models\Project.rvt"

:: IFC file -> Excel (unzip the release package into DDC_IFC_to_Excel first)
"DDC_IFC_to_Excel\IFC to Excel.exe" "C:\Models\Building.ifc" --output "C:\Out"

:: DWG file -> Excel / CSV / DXF / SVG
DDC_CAD_Drawing_to_Excel\cli\dwg2excel.exe "C:\Drawings\plan.dwg" --output "C:\Out"
```

3. Or double-click the desktop app in the product folder (`RVT Converter.exe`, `Revit to IFC.exe`,
   `IFC to Excel.exe`, `DWG to Excel.exe`, `DDC Data Viewer.exe`).

Every product folder has its own `README.md` with more CLI examples.
The n8n workflows and Jupyter notebooks in this repository use these paths
(see [DDC_n8n_Workflows&Pipelines](../DDC_n8n_Workflows&Pipelines/) and
[DDC_in_additon](../DDC_in_additon/)).

## Updating a product

Each product folder holds exactly the contents of the portable zip of one release, plus a
version-neutral `README.md`. A new version replaces the folder contents; the folder name and paths do not change.
The version is stored in `MANIFEST.json` inside each folder.

## Files too large for git

GitHub rejects files above 100 MB and Git LFS is not used. Every file here is below that limit
(the largest, the RVT desktop app, is about 78 MB). If a future build exceeds ~95 MB, only the
release package will carry it and the product folder will say so in its `README.md`.

## How the binaries relate to the MIT-licensed parts of the repo

The repository's MIT-licensed n8n workflows, AI agent instructions, Python utilities, and samples
orchestrate the converters via subprocess calls. You may freely study, modify, and redistribute the
MIT-licensed orchestration files; you may NOT redistribute the DDC binaries without a separate
commercial licence.

Third-party components of each package are listed in its `licenses/` or `THIRD_PARTY_NOTICES` files.

## Trademarks

See [Trademarks in the main README](../README.md#trademarks) and [TRADEMARK.md](../TRADEMARK.md).

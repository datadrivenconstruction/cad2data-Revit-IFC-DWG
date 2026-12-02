# DDC RVT Converter 2.0 for Windows

Open the data inside Revit models without Revit: get a spreadsheet of every element, a 3D model and,
if you need it, an IFC file. Made for estimators, BIM managers, analysts and anyone who receives `.rvt` files
and wants to count, check or reuse what is inside them.

![DDC RVT Converter 2.0.12 with two sample models ready to convert](../../docs/images/2.0.12/rvt-converter-loaded.png)
*Two sample models in the list; the Export panel on the right chooses what to write: properties, IFC4, glTF, OBJ.*

## What you get

For every model, the app creates a folder next to it (for example `Family House.converted`) with:

| File | What it is | Open it with |
|---|---|---|
| `elements.xlsx` | A spreadsheet of every element: category, family, type, level, length, area, volume and parameters | Excel, LibreOffice, Power BI, Python |
| 3D model (`.glb`) | A lightweight 3D model; each part keeps the element id of the row in the spreadsheet | DDC Data Viewer, Windows 3D Viewer, any web viewer |
| IFC file (`.ifc`), when *Export IFC4* is on | The model in the open IFC format for other BIM programs | any IFC-capable BIM viewer or tool |
| Properties (`.jsonl`), when *Element properties* is on | All saved parameters of every element, for scripts and databases | Python, n8n, any JSON tool |

## More screenshots

![Write back to RVT window](../../docs/images/2.0.12/rvt-converter-writeback.png)
*Write back to RVT (beta): pick the edited `elements.xlsx`, the source model and a new output model; the source is never changed.*

| | |
|---|---|
| ![RVT Converter in German](../../docs/images/2.0.12/rvt-converter-de.png) | ![RVT Converter in Russian](../../docs/images/2.0.12/rvt-converter-ru.png) |
| German interface | Russian interface |

## Supported Revit versions

| Revit version the file was saved in | Supported |
|---|---|
| 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026, 2027 | Yes |
| `.rvt` projects and `.rfa` families | Yes |
| Older than 2019 | No — open and save the file in a newer Revit first |

## Getting started

1. **Download.** Get `DDC-RVT-Converter-…-portable.zip` (or the installer) from the
   [Releases page](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases) and unzip it to any folder,
   for example `C:\DDC\RVT-Converter\`. Nothing else needs to be installed.
2. **Add your models.** Start `RVT Converter.exe`, then drag `.rvt` or `.rfa` files (or a whole folder) into the window,
   or use **Add files…**.
3. **Choose the outputs.** Switch on *Element properties* for all parameters and *Export IFC4* for an IFC file;
   glTF and OBJ are there if your 3D tool needs them.
4. **Press Convert** and wait until the status says *Written*.

   ![Finished conversion with the result folder name](../../docs/images/2.0.12/rvt-converter-done.png)
   *Done: each row has a status dot and a Report link; the side panel shows the summary with Open folder, Report, Log and Open IFC; **Open output** in the status bar opens the result folder.*

   ![Result panel and More options after a conversion](../../docs/images/2.0.12/rvt-converter-options.png)
   *More options: category presets and further output settings under the Export panel.*

5. **Open the result** in Excel, or open `elements.xlsx` in the free DDC Data Viewer to see the table and the 3D model together.

   ![Element table of a curtain-wall model with the 3D model next to it](../../docs/images/rvt-results-table.png)
   *The element table of a curtain-wall model: 152 elements with category, family, type, level and dimensions; totals per category on the right.*

   ![Curtain panels filtered in the table and highlighted in the 3D model](../../docs/images/rvt-results-3d.png)
   *Filter the table — here by Curtain Panels — and the matching elements light up in 3D.*

## Command line

For batch jobs and scripts, use `cli\RVTconverter.exe` from the same folder:

```bat
:: 3D model and reports into "Family House.converted" next to the file
cli\RVTconverter.exe "C:\Projects\House\Family House.rvt"

:: choose the output folder and also write all properties and an IFC file
cli\RVTconverter.exe "C:\Projects\House\Family House.rvt" -o "C:\Projects\House\Export" --properties --ifc
```

`cli\RVTconverter.exe --help` lists every option. The program returns 0 when everything was written,
2 when the result was written with notes in the report, and 1 when it failed.

## Frequently asked questions

**Do I need Revit or an account?** No. The app reads the files itself.

**Which Revit versions are supported?** Files saved with Revit 2016 to 2027 (validated on 2019 to 2027).

**Is it free?** Yes, for non-commercial use: learning, research, teaching and personal projects.
Companies may also use it commercially for free for up to 10 conversions per calendar month per organisation.
More conversions, or use inside a product or service offered to others, need a commercial licence —
write to [info@datadrivenconstruction.io](mailto:info@datadrivenconstruction.io). Full terms: [EULA](../../EULA.md).

**Which Windows?** Windows 10 or 11, 64-bit. The portable version runs from any folder, even a USB stick.

**Are my files uploaded anywhere?** No. Everything happens on your computer; models never leave it,
and the app works without an internet connection.

**I only need IFC.** Then [DDC RVT to IFC](../DDC_RVT_to_IFC/) is the simpler choice: it has the IFC settings up front.

**How do I update?** Download the new zip from [Releases](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/releases)
and replace the contents of the folder. Keep the whole folder together: the app needs the `cli` folder next to it.

## Help and feedback

- Questions, ideas or a file that does not convert: [open an issue](https://github.com/datadrivenconstruction/cad2data-Revit-IFC-DWG/issues)
  or use **Help → Feedback…** in the app.
- Commercial licences and projects: [info@datadrivenconstruction.io](mailto:info@datadrivenconstruction.io)
- Website: [datadrivenconstruction.io](https://datadrivenconstruction.io)

---

<sub>Screenshots: the models are the open samples `revit-openings_v22.rvt`, `Revit_IFC5_Einhoven.rvt`, `revit-elements_v20.rvt` and `revit-curtainwall-byprofile_v21.rvt` (MIT licence). See Trademarks in the main README.</sub>

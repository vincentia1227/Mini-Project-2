# Mini project-1 — pyRevit Python scripts

This folder contains Python scripts for building **pyRevit** extensions for Revit, plus the **MyTool extension folder layout** required to show tools as a **tab** on the Revit ribbon.

---

## Folder layout

| Path | Description |
|------|-------------|
| `1. Python Script/` | Source scripts for editing and backup, plus a sample `bundle.yaml` for URL buttons |
| `2. pyRevit road/MyTool/...` | The **extension directory** pyRevit discovers. You must follow this structure for a ribbon tab to appear |

---

## Scripts in `1. Python Script`

### `#P1_script_auto_columns.py`

- **Purpose**: Places **structural columns** at intersections of **two or more selected grids**.
- **Flow**: Select grids → pick column family type → pick base and top levels → compute intersections and create instances.
- **Note**: Runs only inside Revit with the pyRevit API.

### `#P1_script_sheet_number.py`

- **Purpose**: Sorts drawing sheets (`ViewSheet`) by current sheet number, then renumbers them sequentially from a user-defined **starting number**.
- **Selection**: If nothing is selected, **all sheets** in the project are processed.
- **Format**: Parses patterns ending in digits (e.g. `A1-101`) to keep prefix and digit width. Shows a preview and confirmation before applying.

### `#P1_script_parameter.py`

- **Purpose**: Sets a **named parameter** to a value on **all selected elements** in bulk.
- **Types**: String, integer, and double (length values are entered in **mm** and converted to internal units). Skips missing or read-only parameters.

### `#P1_bundle_url.yaml`

- **Purpose**: Example `bundle.yaml` for a **hyperlink-only** button (`.urlbutton`). Use `title`, `tooltip`, `hyperlink`, etc. under `URL.Panel` in a `.urlbutton` folder.

---

## Ribbon tabs: **MyTool folder conventions**

pyRevit reads folders using **fixed naming rules** to build **extension → tab → panel → button**. If you do not follow them, a script alone will not create a ribbon tab.

### 1. Extension root

- The top-level folder must be named **`{name}.extension`**.  
  Example: `MyTool.extension`

### 2. Tab

- Inside the extension, add a **`{tabname}.tab`** folder.  
  Example: `MyTools.tab` → appears as a tab such as **My Tools** on the ribbon (display rules depend on pyRevit).

### 3. Panel

- Inside the tab, add **`{panelname}.Panel`** folders.  
  Examples: `AutoColumns.Panel`, `Sheet.Panel`, `Parameter.Panel`, `URL.Panel`

### 4. Buttons (tools)

- Inside each panel, add **type-specific subfolders**, for example:
  - **`.pushbutton`**: Standard command — the folder **must** contain **`script.py`**.
  - **`.urlbutton`**: Opens a URL — usually driven by **`bundle.yaml`** with a `hyperlink` property.

Folder names act as button identifiers; use meaningful names without spaces.

### 5. `bundle.yaml`

- Optional **`bundle.yaml`** at tab, panel, or button level sets title, tooltip, author, and so on.
- This project’s tab layout (panel order) is defined in:  
  `2. pyRevit road/MyTool/MyTool/MyTool.extension/MyTools.tab/bundle.yaml`  
  Names listed under **`layout`** must match **actual `.Panel` folder names**.

### 6. Pointing Revit at the extension

1. In pyRevit settings, ensure **Custom Extension Directories** (or your extension paths) includes the **parent folder of `...MyTool.extension`** (often the folder that contains `MyTool.extension`).
2. Restart Revit or reload pyRevit for the tab to show.

---

## Source scripts ↔ paths inside MyTool

| `1. Python Script` | Location inside MyTool (example) |
|--------------------|----------------------------------|
| `#P1_script_auto_columns.py` | `.../AutoColumns.Panel/CreateColumnsAtGridIntersections.pushbutton/script.py` |
| `#P1_script_sheet_number.py` | `.../Sheet.Panel/RenameViewsSheets.pushbutton/script.py` |
| `#P1_script_parameter.py` | `.../Parameter.Panel/SelectParameter.pushbutton/script.py` |
| `#P1_bundle_url.yaml` (sample) | `.../URL.Panel/{name}.urlbutton/bundle.yaml` |

After you edit a script, copy the same content into the corresponding `script.py` under MyTool so ribbon buttons run the latest logic.

---

## Notes

- Scripts assume the **pyRevit runtime** (`from pyrevit import revit, DB, forms, script`, etc.).
- If the tab `bundle.yaml` **`layout`** lists a panel (e.g. `Hospital`) but no matching **`*.Panel`** folder exists, that section may be empty or misaligned—keep `layout` and disk folders in sync.

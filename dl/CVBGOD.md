# ◈ AI-DL // User Guide & Workflow Manual

**AI-DL** is a visual JSON skeleton architect, form hydrator, and chronological Datalake manager. It lets you browse existing JSON schemas inside `/dl`, construct custom nested objects and arrays without writing raw syntax by hand, fill them out via auto-generated forms, and push or bundle them for LLM ingestion.

---

## 1. Workspace Layout (4-Pane HUD)

The interface is divided into four collapsible panes controlled by the toggle buttons in the top command bar:

1. **Pane `01` — AI-DL (`/dl`) Tree (Left Sidebar)**: Displays your chronological archive (`Year -> Month -> Day -> Time (HHMMSS) -> Filename.json`) for both the remote `mercwar/AI-DL/dl` repository and local snapshots.
2. **Pane `02` — Skeleton Nodes (Inner Left Sidebar)**: Displays a live structural outline of every JSON **Object `{}`** and **Array `[]`** in your active document.
3. **Pane `03` — Node Form & JSONEditor (Center Stage)**: The main workspace where clicking any object or array generates an editable HTML form (or switches to the visual `JSONEditor` tree).
4. **Pane `04` — Source & Viewer (Right Sidebar)**: Provides a live syntax-highlighted **Text Editor** and a collapsible **JSON Viewer**.

> **Tip:** Click the icons in the top-left and top-right corners of the command bar to collapse any sidebar and expand your center form workspace.

---

## 2. Opening or Starting a JSON Skeleton

### Option A: Create a Blank Skeleton
1. Click **`New`** in the top command bar.
2. Enter your desired filename in the filename box (e.g., `crawl_manifest.json`).

### Option B: Open an Existing File from `/dl`
1. Expand the folders (`Year` → `Month` → `Day` → `HHMMSS`) in **Pane `01` (AI-DL Tree)**, or type into the **`Search /dl paths...`** filter box.
2. Click the `.json` file you want to load.
3. Click **`Open`** in the **Selected `/dl` Node** drawer at the bottom of Pane `01`.

---

## 3. Building & Hydrating Fields, Nodes, and Arrays

### Navigating Objects & Arrays
* Click any **Object `{}`** or **Array `[]`** in **Pane `02` (Skeleton Nodes)** to open its form in the center stage.
* Inside the center form, nested objects and arrays appear as purple/cyan cards—click **`Open →`** on any card to drill down into it.
* Use the **`PATH:`** breadcrumb bar at the top of Pane `03` (e.g., `root > targets > [0]`) to jump back up to any parent level.

### Adding Custom Fields & Child Structures
Use the toolbar in **Pane `03`**:
* **`+ Field`**: Adds a new `key : value` input row to the active object (or a new item to the active array).
  * **Key Name**: Type your custom crawl/schema field name (e.g., `target_url`, `max_depth`).
  * **Data Type**: Choose `string`, `number`, `boolean`, `null`, or `$ref`.
  * **Value**: Fill in the value; the live JSON source updates automatically.
* **`+ Node {}`**: Adds a nested child object `{}`.
* **`+ Array []`**: Adds a nested child array `[]` that you can click into and populate just like a node.
* **`$ref`**: Links another Datalake file as a dependency reference (auto-filled with whichever file you currently have highlighted in Pane `01`).

### Switching Center & Right Editor Modes
* **Center Stage (`Pane 03`)**: Toggle between **`Form Hydrator`** (custom key/type/value cards) and **`JSON Node Tree`** (full `JSONEditor` interactive tree).
* **Right Pane (`Pane 04`)**: Toggle between **`Text Editor`** (raw JSON code editor with line numbers) and **`JSON Viewer`** (collapsible read-only inspector).

---

## 4. Pushing Your JSON to the Datalake

1. Confirm your filename in the top command bar (you can name files freely—each push is automatically isolated inside a `YYYY/MM/DD/HHMMSS/` timestamp folder).
2. Select your destination from the dropdown next to the filename:
   * **`LOCAL DL (/dl)`**: Saves the file locally to your browser storage and local `/dl/YYYY/MM/DD/HHMMSS/<filename>.json` directory.
   * **`REMOTE (mercwar/AI-DL)`**: Commits the file directly to `dl/YYYY/MM/DD/HHMMSS/<filename>.json` on GitHub.
     * *Authentication*: If your server has `GH_TOKEN` configured in `config.php`, leave the **`GitHub PAT (Remote)...`** box blank. Otherwise, paste a GitHub Personal Access Token with **Contents: Read & Write** permission.
3. Click **`Push to DL`**.

---

## 5. Exporting a Dependency-Ordered `.ZIP` Bundle for LLMs

If your JSON file references other schemas via `"$ref": "dl/..."`:
1. Select the entry `.json` file in **Pane `01` (AI-DL Tree)**.
2. Click **`.ZIP`** in the **Selected `/dl` Node** drawer.
3. AI-DL crawls all nested `$ref` pointers, resolves circular loops, orders the files from foundational dependencies up to the main manifest (`01_base.json`, `02_manifest.json`), and downloads a `.zip` package containing **`_llm_load_order.json`** so an LLM can ingest your context in exact execution sequence.

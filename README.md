#### 🌈 AVIS AI-DL Recursive JSON & Dependency Chat Assistant Bundler

<a target="_self" title="CLICK HERE to ENTER the GATEWAY FREE!" href="https://mercwar.github.io/Constellation/index.html">
  <img
    src="https://raw.githubusercontent.com/mercwar/Robo-Knight-Gallery/refs/heads/main/Version%207/image_d2a07390.png"
    alt="Mercwar Constellation"
    style="width: 100%; height: auto;"
  />
</a>

###### 📦 *You can paste your text/json into the editor*

<a target="_self" title="CLICK HERE to ENTER the AI-DL FREE!" href="https://cron.iblogger.org/AI-DL">
<img alt="image" src="ai-dl1.jpg" />
</a>


###### "<i>I am CVBGOD, and I have given it to you<i>!""

- It will generate the fields for you in the node editor
- Have your llm create the json.
- Select Remote repository and Click `Push to dl`
- Your LLM or any JSON config is now available in the AI-DL
- Now your LLM or MACRO can crawl the AI-DL to search for your loadable config



<a target="_self" title="CLICK HERE to ENTER the AI-DL FREE!" href="https://cron.iblogger.org/AI-DL">
<img alt="image" src="ssai.png" />
</a>

#

**AVIS AI-DL** is a modular, zero-build web application and chronological JSON Datalake engineered for building, hydrating, and packaging structured context payloads for Large Language Models (LLMs). 

Users visually construct custom JSON skeletons (objects, nested arrays, and `$ref` dependency links), populate fields through an auto-generated HTML form hydrator, push versioned records into a chronological `YYYY/MM/DD` Datalake, and export dependency-ordered `.ZIP` context cartridges that allow an LLM to bootstrap and program itself sequentially.

---

## ✨ Core Capabilities

![ai-dl](ai-dl2.jpg)

* **Chronological & Git Tree Explorer (`jsTree`)**: Browse remote repository trees (`mercwar/AI-DL`) or local `YYYY/MM/DD/HHMMSS` Datalake archives in an interactive, searchable folder hierarchy.
* **Recursive Skeleton & Array Hydrator**: Click any JSON object `{}` or array `[]` to dynamically generate typed HTML form inputs (`string`, `number`, `boolean`, `null`, `$ref`). Nested arrays open as navigable sub-nodes with live breadcrumb path tracking.
* **Multi-Mode Live Sync**: Two-way real-time synchronization across:
  1. **Dynamic Form Hydrator** (custom key/type/value builder)
  2. **Visual JSON Node Tree** (`JSONEditor` tree mode)
  3. **Live Code/Text Editor** (`JSONEditor` code mode)
  4. **Interactive JSON Viewer** (`@alenaksu/json-viewer`)
* **Topological Dependency `.ZIP` Bundler (`JSZip`)**: Automatically crawls `$ref` pointers across JSON manifests, resolves circular references, sorts files in leaf-first execution order (`01_base.json` → `02_rules.json` → `03_manifest.json`), and injects an `_llm_load_order.json` bootstrap index.
* **Collapsible 4-Pane Workspace**: Toggleable sidebars for the **Git/DL Archive**, **Skeleton Structure Tree**, **Center Form Hydrator**, and **Live Source/Viewer**.

---

## 📁 Repository Architecture

The codebase is intentionally split into small, modular files with automatic PHP timestamp cache-busting (`?v=YYYYMMDD_His`):

```text
AI-DL/
├── index.php           # Lightweight HTML wrapper & versioned asset loader
├── avis_api.php        # PHP Datalake storage engine (YYYY/MM/DD) & dependency resolver
├── style.css           # Dark cyber-glass 4-pane flex UI & collapsible sidebar styles
├── avis_git.js         # GitHub Git Trees API crawler, jsTree renderer & JSZip bundler
├── avis_hydrator.js    # Recursive skeleton tree walker & dynamic HTML form generator
├── avis_main.js        # Remote editor initialization, two-way state sync & UI event bindings
└── avis_dl/            # Auto-generated chronological JSON storage directory (YYYY/MM/DD/)
```

---

## 🚀 Quick Start

### 1. Requirements
* **PHP 8.0+** (with write permissions for the `./avis_dl/` directory)
* Modern web browser (all frontend dependencies load via CDN—no `npm install` or bundler required)

### 2. Local or Shared Hosting Deployment
1. Place all 6 core files (`index.php`, `avis_api.php`, `style.css`, `avis_git.js`, `avis_hydrator.js`, `avis_main.js`) into your web root or subdirectory.
2. Start a local PHP server or navigate to the directory on your host:
   ```bash
   php -S localhost:8080
   ```
3. Open `http://localhost:8080` in your browser.

---

## 🔗 Dependency Linking (`$ref`) & LLM Context Cartridges

![ai-dl](ai-dl3.jpg)

To link multiple JSON schemas or crawl definitions together inside the Datalake, add a `$ref` key pointing to another JSON path:

```json
{
  "\$schema": "https://avis-datalake.org",
  "crawl_name": "stargate_pipeline",
  "base_rules": {
    "\$ref": "2026/11/30/092240_core_rules.json"
  },
  "targets": [
    {
      "url": "https://example.com",
      "depth": 3,
      "active": true
    }
  ]
}
```

### Bundling for an LLM
1. Select the entry JSON file in the **AI-DL Archive / Git Tree** pane.
2. Click **`.ZIP`** in the Selected Record drawer.
3. AVIS AI-DL crawls all nested `$ref` pointers, orders them from foundational dependencies up to the root manifest, and downloads `AVIS_AI_DL_BUNDLE_<timestamp>.zip` containing:
   * `01_<dependency>.json`
   * `02_<root_manifest>.json`
   * `_llm_load_order.json` (step-by-step ingestion instructions for the target LLM)

---

## 🛠️ Remote CDN Stack

* **[jsTree](https://jstree.com)** — Interactive Git & Datalake directory tree
* **[JSONEditor](https://github.com)** — Visual node tree & syntax-highlighted code editor
* **[@alenaksu/json-viewer](https://github.com)** — Collapsible JSON inspection tree
* **[JSZip](https://github.io)** — Client-side `.ZIP` context cartridge generator
* **[Lucide Icons](https://lucide.dev)** — Lightweight vector UI icons

#

<p align="left">
  <b>Mercwar AI • Constellation Gateway Uplink • Cyborg Ecosystem</b><br/>
  <sub>Copyright © Mercwar AI. All rights reserved.</sub>
</p>

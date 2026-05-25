# DEP MeshWorks / Morpher — MCP Server Opportunities Analysis

> **Context**: Detroit Engineered Products (DEP) MeshWorks is a CAE (Computer-Aided Engineering) platform specializing in mesh morphing, parametric modeling, and simulation process automation. This document analyzes potential MCP (Model Context Protocol) server integrations.

---

## 1. What is DEP MeshWorks / Morpher?

| Aspect | Details |
|--------|---------|
| **Company** | Detroit Engineered Products (DEP) — HQ in Troy, Michigan |
| **Product** | MeshWorks (platform) with Morpher (core module) |
| **Domain** | CAE pre/post-processing — automotive, aerospace, defense, energy |
| **Core Capability** | Mesh morphing, shape parameterization, concept modeling, process automation |
| **Solvers Supported** | LS-DYNA, Abaqus, Nastran, ANSYS, OptiStruct, PAM-CRASH, RADIOSS, Fluent, Star-CCM+, CONVERGE CFD |
| **File Formats** | STEP, Parasolid, IGES, STL, CATIA, NX, Creo, SolidWorks + solver-specific decks |
| **Automation** | Record → Create-GUI → Plumb → Publish workflow; batch mode execution |
| **Integration** | LS-OPT, Isight, modeFrontier, HEEDS for DOE/MDO |

---

## 2. MCP Server Opportunities

Based on the MeshWorks architecture and CAE workflow pain points, here are **6 viable MCP server ideas** ranked by impact and feasibility:

---

### 🥇 MCP Server #1: **MeshWorks Job Orchestrator**

**Problem it solves**: Engineers manually set up, launch, and monitor batch morphing/DOE jobs. No unified way for AI assistants to interact with the MeshWorks automation pipeline.

**MCP Tools (actions AI can invoke):**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `create_morph_job` | Create a new morphing job with parameters (shape, gauge, material) | *"Morph the B-pillar to match the new styling target"* |
| `submit_batch_run` | Submit a parametric DOE matrix for batch execution | *"Run a 50-point DOE varying roof thickness from 0.8 to 1.4mm"* |
| `get_job_status` | Check status of running morphing/simulation jobs | *"What's the status of my crash DOE batch?"* |
| `cancel_job` | Cancel a running batch or morphing job | *"Cancel the NVH optimization run"* |
| `list_active_jobs` | List all running and queued jobs | *"Show me all active simulation jobs"* |

**MCP Resources (data AI can read):**

| Resource | Description |
|----------|-------------|
| `jobs://active` | List of currently running morphing/DOE jobs |
| `jobs://history` | Historical job results with pass/fail status |
| `templates://morph` | Available morphing templates and wizards |

**Feasibility**: ⭐⭐⭐⭐ — MeshWorks already supports batch execution and process automation. MCP server would wrap the batch CLI/API.

---

### 🥈 MCP Server #2: **CAE Model Explorer**

**Problem it solves**: Engineers spend significant time navigating large FE models (100K+ elements), checking mesh quality, and understanding model structure. An AI assistant could query model properties directly.

**MCP Tools:**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `get_model_summary` | Return element count, node count, material count, part list | *"How many elements are in the crash model?"* |
| `check_mesh_quality` | Run mesh quality checks (aspect ratio, warpage, jacobian) | *"Check mesh quality of the door inner panel"* |
| `get_part_properties` | Get material, thickness, element type for a part | *"What material is assigned to the roof rail?"* |
| `search_components` | Search model tree by name, material, property | *"Find all parts using DP980 steel"* |
| `get_connections` | List spot welds, adhesives, seam welds for an assembly | *"Show all connections between the B-pillar and rocker"* |

**MCP Resources:**

| Resource | Description |
|----------|-------------|
| `model://summary` | Current model overview (solver, element count, parts) |
| `model://materials` | Material library and assignments |
| `model://quality` | Last mesh quality report |
| `model://loadcases` | Defined load cases and boundary conditions |

**Feasibility**: ⭐⭐⭐ — Requires access to MeshWorks' model data structures. Could read solver deck files (Nastran .bdf, LS-DYNA .k files) directly if MeshWorks API isn't exposed.

---

### 🥉 MCP Server #3: **Simulation Results Analyzer**

**Problem it solves**: Post-processing simulation results (crash, NVH, durability) is time-consuming. Engineers manually extract peak values, compare runs, and write reports. An AI + MCP server could automate this.

**MCP Tools:**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `get_peak_values` | Extract peak stress, displacement, acceleration from results | *"What's the peak intrusion on the B-pillar in the side crash?"* |
| `compare_runs` | Compare two simulation results side-by-side | *"Compare crash performance of design A vs B"* |
| `extract_timeseries` | Get time-history data for a node/element | *"Plot the accelerometer pulse at node 12345"* |
| `check_targets` | Validate results against engineering targets | *"Does the roof crush meet FMVSS 216?"* |
| `generate_report` | Create a summary report from results | *"Generate a crash performance summary for the latest DOE"* |

**MCP Resources:**

| Resource | Description |
|----------|-------------|
| `results://latest` | Most recent simulation results summary |
| `results://targets` | Engineering targets and pass/fail criteria |
| `results://doe_matrix` | DOE results matrix with all response values |

**Feasibility**: ⭐⭐⭐ — Needs access to solver output files (d3plot, .odb, .op2). Could parse output files or integrate with existing post-processing tools.

---

### MCP Server #4: **Parametric Design Assistant**

**Problem it solves**: Setting up parametric models in MeshWorks requires expertise. An AI assistant could help define parameters, suggest design variables, and set up optimization studies.

**MCP Tools:**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `list_parameters` | List all defined shape/gauge/material parameters | *"What parameters are defined in this model?"* |
| `set_parameter` | Modify a parameter value | *"Set the roof rail thickness to 1.2mm"* |
| `create_doe_matrix` | Generate a DOE matrix from parameter ranges | *"Create a Latin Hypercube DOE with 100 points"* |
| `suggest_parameters` | AI-suggest design variables based on model analysis | *"What should I parameterize for weight reduction?"* |
| `export_parametric_model` | Export the parametric model for batch execution | *"Export the model ready for LS-OPT optimization"* |

**Feasibility**: ⭐⭐⭐⭐ — MeshWorks' parametric engine is already a core feature. MCP would provide AI-accessible interface.

---

### MCP Server #5: **CAD-CAE Bridge**

**Problem it solves**: The gap between CAD (design) and CAE (simulation) teams causes delays. When styling changes, the FE model needs updating. An MCP server could automate this bridge.

**MCP Tools:**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `import_cad_target` | Import new CAD/styling target geometry | *"Import the latest CATIA B-surface for the hood"* |
| `morph_to_target` | Morph existing FE model to match new CAD target | *"Morph the crash model to match the new door styling"* |
| `compare_geometries` | Compare current FE shape vs new CAD target | *"How much has the fender shape changed?"* |
| `create_concept_model` | Cut, morph, stitch donor models to create concepts | *"Create a concept BIW using the sedan platform donor"* |

**Feasibility**: ⭐⭐⭐ — This is MeshWorks' core value proposition. MCP would make it AI-accessible.

---

### MCP Server #6: **Engineering Knowledge Base**

**Problem it solves**: Tribal knowledge — design guidelines, best practices, material databases, past project learnings — is scattered across documents and people's heads.

**MCP Tools:**

| Tool | Description | Example prompt |
|------|-------------|---------------|
| `search_guidelines` | Search engineering design guidelines | *"What's the minimum gauge for a B-pillar in side impact?"* |
| `get_material_data` | Look up material properties (yield, UTS, elongation) | *"What are the properties of DP780?"* |
| `find_similar_projects` | Find past projects with similar requirements | *"Show me past SUV crash optimization studies"* |
| `get_design_rules` | Return design rules for a specific domain | *"What are the NVH design guidelines for dash panel?"* |

**MCP Resources:**

| Resource | Description |
|----------|-------------|
| `materials://library` | Full material database |
| `guidelines://crash` | Crash-specific design guidelines |
| `guidelines://nvh` | NVH design guidelines |
| `projects://archive` | Past project summaries and learnings |

**Feasibility**: ⭐⭐⭐⭐⭐ — Doesn't require MeshWorks API. Can be built from existing documents, databases, and internal knowledge.

---

## 3. Priority Recommendation

| Priority | MCP Server | Impact | Effort | Why |
|----------|-----------|--------|--------|-----|
| **1st** | 🧠 Engineering Knowledge Base | 🟢 High | 🟢 Low | No MeshWorks API needed. Instant value. Build from docs, material DBs, past projects |
| **2nd** | 🔧 Job Orchestrator | 🟢 High | 🟡 Med | Wraps existing batch automation. Immediate productivity gain for DOE/morphing workflows |
| **3rd** | 📊 Results Analyzer | 🟢 High | 🟡 Med | Automates the most tedious part of simulation — post-processing and reporting |
| **4th** | 📐 Parametric Design Assistant | 🟡 Med | 🟡 Med | Enhances existing parametric capability with AI guidance |
| **5th** | 🔍 Model Explorer | 🟡 Med | 🔴 High | Needs deep model access — useful but complex to implement |
| **6th** | 🔗 CAD-CAE Bridge | 🟡 Med | 🔴 High | Core MeshWorks feature — MCP adds AI layer but needs tight integration |

---

## 4. Architecture Vision

```
┌──────────────────────────────────────────────────────────┐
│          AI Assistant (Claude / Gemini / ChatGPT)         │
│                                                          │
│  "Morph the B-pillar to the new styling and run crash"   │
└──────────────┬───────────────────────────────────────────┘
               │ MCP Protocol (JSON-RPC over HTTP/SSE)
               ▼
┌──────────────────────────────────────────────────────────┐
│                    MCP Server Layer                       │
│                                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐   │
│  │ Job      │ │ Model    │ │ Results  │ │ Knowledge │   │
│  │ Orches-  │ │ Explorer │ │ Analyzer │ │ Base      │   │
│  │ trator   │ │          │ │          │ │           │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬─────┘   │
└───────┼────────────┼────────────┼──────────────┼─────────┘
        │            │            │              │
        ▼            ▼            ▼              ▼
┌──────────────┐ ┌────────┐ ┌──────────┐ ┌──────────────┐
│ DEP MeshWorks│ │ FE/CFD │ │ Solver   │ │ Internal     │
│ Batch Mode / │ │ Model  │ │ Results  │ │ Documents,   │
│ Process Auto │ │ Files  │ │ (d3plot, │ │ Material DB, │
│              │ │ (.bdf, │ │  .odb,   │ │ Past Project │
│              │ │  .k)   │ │  .op2)   │ │ Archive      │
└──────────────┘ └────────┘ └──────────┘ └──────────────┘
```

---

## 5. Quick-Win: Engineering Knowledge Base MCP Server

This can be built **today** without any MeshWorks API access:

```python
# Skeleton: DEP Engineering Knowledge Base MCP Server
# Protocol: JSON-RPC 2.0 over HTTP

TOOLS = [
    {
        "name": "search_materials",
        "description": "Search material database by name, grade, or property range",
        "inputSchema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Material name or grade (e.g., 'DP780', 'aluminum 6061')"},
                "min_yield": {"type": "number", "description": "Minimum yield strength in MPa"},
                "max_density": {"type": "number", "description": "Maximum density in kg/m3"}
            },
            "required": ["query"]
        }
    },
    {
        "name": "get_design_guideline",
        "description": "Get engineering design guidelines for a component or discipline",
        "inputSchema": {
            "type": "object",
            "properties": {
                "component": {"type": "string", "description": "Component name (e.g., 'B-pillar', 'roof rail', 'dash panel')"},
                "discipline": {"type": "string", "enum": ["crash", "nvh", "durability", "stiffness", "weight"],
                               "description": "Engineering discipline"}
            },
            "required": ["component", "discipline"]
        }
    },
    {
        "name": "find_past_projects",
        "description": "Search archive of past simulation projects and optimization studies",
        "inputSchema": {
            "type": "object",
            "properties": {
                "vehicle_type": {"type": "string", "description": "Vehicle type (sedan, SUV, truck, EV)"},
                "discipline": {"type": "string", "description": "Simulation discipline"},
                "keyword": {"type": "string", "description": "Search keyword"}
            }
        }
    }
]

RESOURCES = [
    {"uri": "materials://steel", "name": "Steel Material Library", "mimeType": "application/json"},
    {"uri": "materials://aluminum", "name": "Aluminum Material Library", "mimeType": "application/json"},
    {"uri": "guidelines://crash", "name": "Crash Design Guidelines", "mimeType": "text/markdown"},
    {"uri": "guidelines://nvh", "name": "NVH Design Guidelines", "mimeType": "text/markdown"},
]
```

---

## 6. Potential Q&A

**Q: Does MeshWorks have a public API?**
> Not a traditional REST API. It has Process Automation (Record → Create-GUI → Plumb → Publish) and batch mode execution. MCP servers would wrap these mechanisms.

**Q: What language should MCP servers be built in?**
> Python is recommended — MCP SDKs exist for Python, and it integrates well with scientific/engineering tools (NumPy, SciPy for results parsing).

**Q: Can this work without modifying MeshWorks itself?**
> Yes. The Knowledge Base, Results Analyzer, and Model Explorer can all work by reading files (solver decks, results files, documents) without any MeshWorks code changes. The Job Orchestrator would use MeshWorks' existing batch mode interface.

**Q: Which AI host would this connect to?**
> Any MCP-compatible host: Claude Desktop, Cursor, Windsurf, or a custom engineering chat UI. The MCP protocol is host-agnostic.

---

*Last updated: 2026-05-06*

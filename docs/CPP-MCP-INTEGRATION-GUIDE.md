# Building MCP Servers for C++ Applications (DEP Morpher)

> **Question**: DEP Morpher is a C++ application — how do I build an MCP server for it and integrate?

---

## The Key Insight

MCP is a **protocol** (JSON-RPC 2.0), not a language-specific framework. Your MCP server doesn't need to be written in C++ just because Morpher is C++. You have 4 architecture patterns to choose from:

```
┌─────────────────────────────────────────────────────────┐
│                    AI Host (Claude, Cursor, etc.)        │
│                         │                                │
│                    MCP Protocol                          │
│                    (JSON-RPC 2.0)                        │
│                         │                                │
│              ┌──────────┴──────────┐                     │
│              │   MCP Server Layer  │  ← You build this   │
│              │  (any language)     │                      │
│              └──────────┬──────────┘                     │
│                         │                                │
│              ┌──────────┴──────────┐                     │
│              │   DEP Morpher (C++) │  ← Existing app     │
│              └─────────────────────┘                     │
└─────────────────────────────────────────────────────────┘
```

---

## 4 Architecture Patterns

### Pattern 1: Python/TypeScript Bridge (⭐ Recommended for DEP)

Write the MCP server in Python or TypeScript. It communicates with the C++ Morpher app via **subprocess calls, file I/O, or a thin REST/gRPC API**.

```
┌──────────┐    MCP/JSON-RPC    ┌──────────────────┐    subprocess/    ┌──────────────┐
│ AI Host  │◄──────────────────►│ MCP Server       │    files/IPC     │ DEP Morpher  │
│ (Claude) │    stdio or SSE    │ (Python)         │◄───────────────►│ (C++ binary) │
└──────────┘                    └──────────────────┘                  └──────────────┘
```

**How it works with DEP Morpher:**

```python
# mcp_morpher_server.py — Python MCP server wrapping DEP Morpher C++
import subprocess
import json
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("dep-morpher")

@mcp.tool()
def create_morph_job(model_path: str, parameters: dict) -> str:
    """Create a morphing job by invoking Morpher's batch CLI."""
    
    # Write parameter file for the C++ app
    param_file = f"/tmp/morph_params_{hash(model_path)}.json"
    with open(param_file, "w") as f:
        json.dump(parameters, f)
    
    # Call the C++ binary as a subprocess
    result = subprocess.run(
        ["meshworks", "--batch", "--morph",
         "--model", model_path,
         "--params", param_file],
        capture_output=True, text=True, timeout=300
    )
    
    if result.returncode != 0:
        return f"Morph job failed: {result.stderr}"
    
    return f"Morph job created: {result.stdout}"

@mcp.tool()
def get_model_summary(model_file: str) -> dict:
    """Parse an FE model file (Nastran .bdf, LS-DYNA .k) and return summary."""
    
    # Option A: Call a C++ parser binary
    result = subprocess.run(
        ["morpher-parser", "--summary", model_file],
        capture_output=True, text=True, timeout=60
    )
    return json.loads(result.stdout)

@mcp.tool()
def check_mesh_quality(model_file: str, part_name: str) -> dict:
    """Run mesh quality checks on a specific part."""
    
    result = subprocess.run(
        ["meshworks", "--batch", "--quality-check",
         "--model", model_file,
         "--part", part_name,
         "--output-format", "json"],
        capture_output=True, text=True, timeout=120
    )
    return json.loads(result.stdout)

@mcp.resource("model://summary")
def model_summary() -> str:
    """Return current model overview."""
    # Read the last model summary from a known location
    with open("/data/current_model/summary.json") as f:
        return f.read()

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

**Pros:**
- Fastest to build — mature MCP SDKs in Python/TypeScript
- Easy to parse solver deck files (.bdf, .k, .odb) with Python's scientific libraries
- No changes to the C++ Morpher codebase
- Easy to test and debug

**Cons:**
- Extra process hop (Python → subprocess → C++)
- Serialization overhead for large datasets

**Best for:** MCP Servers #1 (Job Orchestrator), #3 (Results Analyzer), #4 (Knowledge Base), #6 (CAD-CAE Bridge)

---

### Pattern 2: Native C++ MCP Server (Embedded)

Embed the MCP protocol directly into your C++ application using a C++ MCP SDK.

```
┌──────────┐    MCP/JSON-RPC    ┌──────────────────────────────────┐
│ AI Host  │◄──────────────────►│ DEP Morpher (C++)                │
│ (Claude) │    stdio or SSE    │   └── MCP Server (embedded)     │
└──────────┘                    │       └── Tools → internal APIs  │
                                └──────────────────────────────────┘
```

**Using `cpp-mcp` library:**

```cpp
// morpher_mcp_server.cpp
#include "mcp/server.h"     // from hkr04/cpp-mcp
#include "morpher/api.h"     // your internal Morpher API

#include <nlohmann/json.hpp>

using json = nlohmann::json;

// Tool: Get model summary from internal Morpher data structures
json get_model_summary(const json& params, const std::string& session_id) {
    std::string model_path = params.at("model_path").get<std::string>();
    
    // Direct access to Morpher's internal C++ API — no serialization overhead
    auto model = morpher::Model::load(model_path);
    
    json summary = {
        {"element_count", model->getElementCount()},
        {"node_count", model->getNodeCount()},
        {"part_count", model->getPartCount()},
        {"solver", model->getSolverType()},
        {"parts", json::array()}
    };
    
    for (const auto& part : model->getParts()) {
        summary["parts"].push_back({
            {"name", part.getName()},
            {"material", part.getMaterial().getName()},
            {"element_type", part.getElementType()},
            {"thickness", part.getThickness()}
        });
    }
    
    return {{{"type", "text"}, {"text", summary.dump(2)}}};
}

// Tool: Run mesh quality check
json check_mesh_quality(const json& params, const std::string& session_id) {
    std::string model_path = params.at("model_path").get<std::string>();
    std::string part_name = params.at("part_name").get<std::string>();
    
    auto model = morpher::Model::load(model_path);
    auto quality = model->checkMeshQuality(part_name);
    
    json result = {
        {"part", part_name},
        {"element_count", quality.elementCount},
        {"min_aspect_ratio", quality.minAspectRatio},
        {"max_warpage", quality.maxWarpage},
        {"min_jacobian", quality.minJacobian},
        {"failed_elements", quality.failedCount},
        {"pass", quality.failedCount == 0}
    };
    
    return {{{"type", "text"}, {"text", result.dump(2)}}};
}

int main() {
    // Redirect all logs to stderr (CRITICAL for stdio transport)
    std::setvbuf(stdout, nullptr, _IONBF, 0);  // unbuffered stdout
    
    mcp::Server server("dep-morpher", "1.0.0");
    
    // Register tools with schemas
    server.add_tool(
        "get_model_summary",
        "Get element/node/part count and structure of an FE model",
        {{"model_path", {{"type", "string"}, {"description", "Path to FE model file"}}}},
        get_model_summary
    );
    
    server.add_tool(
        "check_mesh_quality",
        "Run mesh quality checks (aspect ratio, warpage, jacobian) on a part",
        {
            {"model_path", {{"type", "string"}, {"description", "Path to FE model"}}},
            {"part_name", {{"type", "string"}, {"description", "Name of the part to check"}}}
        },
        check_mesh_quality
    );
    
    // Run on stdio transport (for Claude Desktop, Cursor, etc.)
    server.run_stdio();
    
    return 0;
}
```

**CMake setup:**

```cmake
cmake_minimum_required(VERSION 3.16)
project(dep-morpher-mcp)

# Fetch cpp-mcp SDK
include(FetchContent)
FetchContent_Declare(
    cpp_mcp
    GIT_REPOSITORY https://github.com/hkr04/cpp-mcp.git
    GIT_TAG main
)
FetchContent_MakeAvailable(cpp_mcp)

# Fetch nlohmann/json
FetchContent_Declare(
    json
    GIT_REPOSITORY https://github.com/nlohmann/json.git
    GIT_TAG v3.11.3
)
FetchContent_MakeAvailable(json)

add_executable(morpher-mcp-server morpher_mcp_server.cpp)
target_link_libraries(morpher-mcp-server
    cpp_mcp
    nlohmann_json::nlohmann_json
    morpher_core       # your existing Morpher library
)
```

**Pros:**
- Zero serialization overhead — direct access to Morpher's in-memory data structures
- Single binary deployment
- Maximum performance for large FE models (100K+ elements)

**Cons:**
- Must link against Morpher's C++ libraries
- C++ MCP SDKs are community-maintained (less mature than Python/TS)
- Harder to iterate and debug
- Must be rebuilt when Morpher API changes

**Best for:** MCP Server #2 (Model Explorer) — where direct memory access to model data is critical for performance

---

### Pattern 3: Sidecar Adapter (for Containerized/Server Deployments)

Run a separate MCP server process alongside the Morpher process, communicating via IPC.

```
┌──────────┐    MCP/JSON-RPC    ┌──────────────────┐   gRPC/REST/   ┌──────────────┐
│ AI Host  │◄──────────────────►│ MCP Sidecar      │   Unix Socket  │ DEP Morpher  │
│ (Claude) │    HTTP/SSE        │ (Python/Go)      │◄──────────────►│ (C++ server) │
└──────────┘                    └──────────────────┘                └──────────────┘
                                      ▲
                                      │ Also reads
                                      ▼
                                ┌──────────────┐
                                │ Shared Files  │
                                │ (.bdf, .k,    │
                                │  results)     │
                                └──────────────┘
```

**Best for:** When Morpher runs as a long-lived server process or in a Docker/K8s environment

---

### Pattern 4: C++ Library with Python Bindings (pybind11)

Expose critical Morpher C++ functions to Python via bindings, then build the MCP server in Python with native speed.

```
┌──────────┐    MCP/JSON-RPC    ┌──────────────────────────────────┐
│ AI Host  │◄──────────────────►│ MCP Server (Python)              │
│ (Claude) │    stdio           │   └── import morpher_bindings    │
└──────────┘                    │       └── C++ via pybind11       │
                                └──────────────────────────────────┘
```

```cpp
// morpher_bindings.cpp — Expose C++ API to Python via pybind11
#include <pybind11/pybind11.h>
#include <pybind11/stl.h>
#include "morpher/api.h"

namespace py = pybind11;

PYBIND11_MODULE(morpher_bindings, m) {
    m.doc() = "DEP Morpher Python bindings";
    
    py::class_<morpher::Model>(m, "Model")
        .def_static("load", &morpher::Model::load)
        .def("getElementCount", &morpher::Model::getElementCount)
        .def("getNodeCount", &morpher::Model::getNodeCount)
        .def("getPartCount", &morpher::Model::getPartCount)
        .def("getSolverType", &morpher::Model::getSolverType)
        .def("getParts", &morpher::Model::getParts)
        .def("checkMeshQuality", &morpher::Model::checkMeshQuality);
    
    py::class_<morpher::Part>(m, "Part")
        .def("getName", &morpher::Part::getName)
        .def("getMaterial", &morpher::Part::getMaterial)
        .def("getThickness", &morpher::Part::getThickness);
    
    // Expose batch job submission
    m.def("submit_batch", &morpher::submitBatch,
          "Submit a batch morphing job",
          py::arg("model_path"), py::arg("params"));
}
```

Then in Python:

```python
# mcp_server.py — Python MCP server with C++ speed
from mcp.server.fastmcp import FastMCP
import morpher_bindings as morpher  # C++ under the hood!

mcp = FastMCP("dep-morpher")

@mcp.tool()
def get_model_summary(model_path: str) -> dict:
    """Get FE model summary — runs at C++ speed via pybind11."""
    model = morpher.Model.load(model_path)
    return {
        "elements": model.getElementCount(),
        "nodes": model.getNodeCount(),
        "parts": model.getPartCount(),
        "solver": model.getSolverType()
    }
```

**Pros:**
- Best of both worlds — Python MCP ergonomics + C++ performance
- Direct access to Morpher internals (no subprocess overhead)
- Easy to test and iterate in Python

**Cons:**
- Requires building pybind11 bindings (one-time effort)
- Must maintain bindings when C++ API changes
- Build complexity (CMake + Python packaging)

**Best for:** When you need both high performance AND rapid MCP development

---

## Recommendation for DEP Morpher

Given that MeshWorks/Morpher has **batch mode execution** and **process automation** already, here's the recommended approach by MCP server:

| MCP Server | Pattern | Rationale |
|------------|---------|-----------|
| **#1 Job Orchestrator** | 🟢 Pattern 1 (Python Bridge) | Wraps existing batch CLI — no C++ changes needed |
| **#2 Model Explorer** | 🟡 Pattern 4 (pybind11) or Pattern 2 (Native C++) | Direct memory access needed for large models |
| **#3 Results Analyzer** | 🟢 Pattern 1 (Python Bridge) | Python excels at numerical post-processing (NumPy/SciPy) |
| **#4 Knowledge Base** | 🟢 Pattern 1 (Python Bridge) | Pure data — no C++ dependency at all |
| **#5 Parametric Design** | 🟡 Pattern 4 (pybind11) | Needs C++ morph parameter API for real-time preview |
| **#6 CAD-CAE Bridge** | 🟢 Pattern 1 (Python Bridge) | File-based workflow — subprocess is fine |

### Start here: Pattern 1 (Python Bridge)

```bash
# Quickest path to a working MCP server
pip install mcp

# Create your first tool that calls the Morpher CLI
python mcp_morpher_server.py
```

As you mature, upgrade performance-critical servers (Model Explorer, Parametric Design) to Pattern 4 (pybind11) or Pattern 2 (native C++).

---

## C++ MCP Libraries Reference

| Library | Transport | Stars | Notes |
|---------|-----------|-------|-------|
| [hkr04/cpp-mcp](https://github.com/hkr04/cpp-mcp) | stdio + SSE | ~500+ | Lightweight, idiomatic C++17, nlohmann/json |
| [GopherSecurity/gopher-mcp](https://github.com/GopherSecurity/gopher-mcp) | stdio + HTTP | ~200+ | Enterprise-grade, TLS, rate limiting, C API |
| [peppemas/mcp_server](https://github.com/peppemas/mcp_server) | stdio + HTTP | ~100+ | Plugin architecture with dynamic loading |

---

## Critical C++ MCP Gotchas

### 1. stdout corruption (stdio transport)
```cpp
// ❌ BAD: logs on stdout corrupt the JSON-RPC stream
std::cout << "Loading model..." << std::endl;

// ✅ GOOD: all logs go to stderr
std::cerr << "Loading model..." << std::endl;
```

### 2. Unbuffered output
```cpp
// MUST set unbuffered stdout or messages will be delayed
std::setvbuf(stdout, nullptr, _IONBF, 0);
```

### 3. Signal handling for graceful shutdown
```cpp
#include <csignal>
std::atomic<bool> running{true};
void signal_handler(int sig) { running = false; }

int main() {
    std::signal(SIGTERM, signal_handler);
    std::signal(SIGINT, signal_handler);
    // ... run MCP server loop checking `running`
}
```

---

*Last updated: 2026-05-25*

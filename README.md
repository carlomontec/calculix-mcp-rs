# calculix-mcp

[![CI](https://github.com/carlomontec/calculix-mcp-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/carlomontec/calculix-mcp-rs/actions/workflows/ci.yml)
[![Rust](https://img.shields.io/badge/language-Rust-orange.svg)](https://www.rust-lang.org/)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-server-6E56CF.svg)](https://modelcontextprotocol.io/)
[![CalculiX](https://img.shields.io/badge/CalculiX-native-2E7D32.svg)](http://www.calculix.de/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

## Introduction

`calculix-mcp-rs` is a Rust workspace providing a Model Context Protocol (MCP) server (`calculix-mcp`), a shared CalculiX file-format and solver-interface library (`cgx-core`), and a terminal post-processor (`cgx-top`). The server communicates via JSON-RPC over `stdio` using the Rust MCP SDK (`rmcp`) and `tokio`, and uses `memmap2` and `rayon` for lazy, parallel `.frd` parsing. It contains no embedded language model or surrogate model; it acts as a deterministic interface to local CalculiX (`ccx`, `cgx`) binaries and input/result files.

Through its 20 MCP tools (or directly via [`cgx-top`](#cgx-top-results-in-your-terminal)), it allows you to inspect and edit multi-file `.inp` decks across `*INCLUDE` trees, validate solid meshes and select faces or contact pairs, run CalculiX GraphiX (`.fbd`) scripts in batch mode, launch and monitor background `ccx` solves, diagnose convergence from `.sta`, `.cvg`, and `.json` logs, and query nodal extrema and stress invariants from ASCII or binary `.frd` files.

```mermaid
flowchart TB
    U(["User"])
    C["MCP client<br/>Claude Code · Antigravity · VS Code"]
    S["calculix-mcp<br/>20 tools · Rust · deterministic<br/>parses files · spawns ccx and cgx"]
    subgraph CX["CalculiX"]
        M["MultiSolver (ccx)<br/>MUMPS · Accelerate · PARDISO · SPOOLES<br/>JSON run report"]
        G["GraphiX GLFW (cgx)<br/>geometry · meshing"]
        F[("Model files<br/>.inp · .frd · .dat · .sta · .cvg")]
    end
    U -- "1 request" --> C
    C -- "2 JSON-RPC over stdio" --> S
    S -- "spawns<br/>in background" --> M
    S -- "runs batch scripts" --> G
    S -- "reads · writes<br/>new files only" --> F
    S -- "3 structured data<br/>(node id · step · file:line)" --> C
    C -- "4 response" --> U
```

## Related repositories

`calculix-mcp-rs` interfaces with two companion CalculiX repositories:

| Repository | Role |
|---|---|
| **calculix-mcp-rs** (this repository) | Rust MCP server (`calculix-mcp`), core library (`cgx-core`), and terminal post-processor (`cgx-top`) for deck inspection, mesh checks, face selection, solver jobs, convergence diagnosis, and `.frd` queries |
| [**CalculiX MultiSolver**](https://github.com/carlomontec/CalculiX-CrunchiX-MultiSolver) | Multi-platform edition of CalculiX CrunchiX (`ccx`) with selectable sparse solvers (MUMPS, Apple Accelerate, PARDISO, SPOOLES) and JSON run telemetry (`-j`) read by `calculix-mcp` for per-step convergence and timing reports |
| [**CalculiX GraphiX GLFW**](https://github.com/carlomontec/CalculiX-GraphiX-GLFW) | Multi-platform edition of CalculiX GraphiX (`cgx`) on GLFW, used by `cgx_run_batch` for headless geometry and meshing |

## Example: compressor rotor inspection

Excerpt from a session on the 7-sector compressor rotor benchmark (a 74,000-line deck and a 409 MB result file). Values are returned directly by the server's tools.

> **Prompt:** Is the rotor deck sound, and what did the last run give?
>
> **Tool calls:** `inp_inspect`, `mesh_check`, `frd_summary`
>
> **Reported values:**
>
> The deck is a cyclic-symmetry model (`*CYCLIC SYMMETRY MODEL, N=7`) in 5 files with no missing includes: a static preload step at line 47, followed by a perturbation frequency step at line 57.
> The mesh is one connected part of 10,816 C3D20R elements with no free nodes and no inverted elements; volume 8,130.8 and mass 2.15e-5 in deck units. The worst aspect ratio is 26.7, at elements 7888 and 7904.
> The result file holds the full 342,139-node expansion. Modes 1, 3, and 5 at nodal diameter 5 are at 8,310, 11,052, and 15,321. Their stress peaks are normalised mode-shape amplitudes, not physical stresses.

Deck facts come from `inp_inspect`, mesh metrics from `mesh_check`, and modal frequencies and the normalised-stress note from `frd_summary`.

Additional examples with raw tool output are in the [server README](crates/calculix-mcp/README.md); a tool-by-tool reference is in [docs/TOOLS.md](docs/TOOLS.md).

## Capabilities

- Parses existing `.inp` decks across their full `*INCLUDE` tree, including cyclic symmetry and modal results with mode number and nodal diameter.
- Indexes large ASCII and binary `.frd` files lazily; a 409 MB file is summarised in 0.6 s.
- Runs CalculiX GraphiX scripts for geometry and meshing (`cgx_run_batch`), identifies contact pairs (`mesh_contact_pairs`), and writes deck edits only to new files (`inp_edit`).
- Executes solves in private working directories in the background and cleans up child processes on cancellation or exit.
- Confines file operations to the configured models folder without shell execution, returning exact node IDs and computed values.

## Data provenance and boundaries

`calculix-mcp` does not generate, infer, or estimate simulation results. Any MCP client sits outside the server; the server itself executes deterministic parsing and solver orchestration.

| Output category | Source |
|---|---|
| Result values: displacements, stresses, frequencies, convergence | Parsed from CalculiX output files (`.frd`, `.dat`, `.sta`, `.cvg`) and the MultiSolver JSON report |
| Deck facts: cards, steps, sets, includes | Parsed from `.inp` files with file path and line number |
| Derived checks: von Mises, principal stresses, Tresca, volume, mass, aspect ratio | Computed from mesh coordinates and field data using fixed formulas (aspect ratio is longest over shortest corner-node edge) |
| Geometry and meshes | Produced by CalculiX GraphiX in batch mode |

**Interpretation notes:** Units match whatever system the deck uses, and physical meaning depends on the analysis type, step, and set. Tool responses include step, mode, nodal diameter, node ID, and set context, along with warnings where values are easily misread (for example, stresses in a perturbation frequency step are normalised mode-shape amplitudes).

## Implementation notes

- **Single native binary:** `cargo build --release` produces a standalone executable with no Python or Node runtime dependencies.
- **Lazy `.frd` indexing:** Large `.frd` files are memory-mapped (`memmap2`) and indexed lazily so only requested steps and sets are decoded, in parallel via `rayon`.
- **Fault-tolerant parsing:** Malformed or truncated input/result files return structured errors rather than panicking.
- **Shared core library:** `cgx-core` backs both `calculix-mcp` and `cgx-top`.
- **Typed MCP schemas:** Built on the official Rust MCP SDK (`rmcp`), `tokio` for async process management, and `schemars` for compile-time JSON schema generation from Rust types.

## Platforms

CI builds and tests the workspace on Linux x86_64, Linux arm64, macOS arm64 and Windows x86_64. On Linux it also builds CalculiX MultiSolver with MUMPS, installs stock `calculix-ccx`, and drives real solves through the server over stdio. Day-to-day use so far is on macOS. Apple Accelerate is macOS only; use MUMPS or PARDISO elsewhere. On Windows, cancelling a solve ends only its direct process.

`calculix-mcp` runs with stock CalculiX. With [CalculiX MultiSolver](https://github.com/carlomontec/CalculiX-CrunchiX-MultiSolver) it also gets a JSON report of every run (per-step convergence, solver, timings, mode tables), so job status and diagnosis are richer.

## Install and connect

```bash
git clone https://github.com/carlomontec/calculix-mcp-rs.git
cd calculix-mcp-rs
cargo build --release -p calculix-mcp
```

Register the server with your client. For Claude Code:

```bash
claude mcp add --scope user calculix -- /abs/path/to/calculix-mcp --ccx mumps=/abs/path/to/CalculiX
```

or share it with a project in `.mcp.json`:

```json
{
  "mcpServers": {
    "calculix": {
      "type": "stdio",
      "command": "/abs/path/to/calculix-mcp",
      "args": ["--ccx", "mumps=/abs/path/to/CalculiX"]
    }
  }
}
```

The same block works for Antigravity (`~/.gemini/config/mcp_config.json`), VS Code with GitHub Copilot (`.mcp.json` or `~/.copilot/mcp-config.json`) and Claude Desktop. Add `--cgx PATH` to enable geometry and meshing. The models folder follows the folder you open, or you can tell the assistant where your models are.

Then ask in plain language:

```text
Check the mesh of run/bracket.inp before I solve it.
Solve run/bracket.inp with mumps and tell me when it is done.
What is the peak von Mises stress on set FILLET, and at which nodes?
```

All flags, client setups, platform notes, the safety model and limitations are in the [server README](crates/calculix-mcp/README.md).

## Tools

| Stage | Tools |
|---|---|
| Setup | `server_status`, `models_folder` |
| Decks | `inp_inspect`, `inp_cards`, `inp_card_help`, `inp_consolidate`, `inp_edit` |
| Geometry | `cgx_run_batch`, `cgx_help` |
| Mesh | `mesh_check`, `mesh_select`, `mesh_contact_pairs` |
| Solve | `ccx_solve`, `ccx_job_status`, `ccx_job_cancel`, `ccx_job_list`, `ccx_diagnose` |
| Results | `frd_summary`, `frd_sets`, `frd_query_set` |

What each tool does, with an example prompt and a real result: [docs/TOOLS.md](docs/TOOLS.md).

## cgx-top: results in your terminal

`cgx-top` is a small terminal tool on the same Rust library: no AI client, nothing to configure, works over SSH.

```bash
cargo build --release -p cgx-top

cgx-top results.frd                                 # interactive dashboard
cgx-top --summary results.frd                       # steps, fields, sets and extrema
cgx-top results.frd deck.inp -S BLADE_ROOT --mises  # von Mises history on a set (--principal, --disp, --csv)
cgx-top check deck.inp                              # include tree, sets, materials
cgx-top diagnose run/job                            # convergence verdict from .sta and .cvg
```

The dashboard on a modal beam with step 3 selected (a capture of the real screen):

```text
╭────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ cgx-top │ beam_modal.frd (237.19 KB) │ Nodes: 261 Elements: 32 Steps: 5 │ Set: [[ALL NODES]] (261 nodes (all))     │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭ Steps / Modes / Loads (5) [W/S, 1-9╮╭ Step Extrema & Invariant Details [Tab: All Fields] ──────────────────────────╮
│  Step 1   (t=1.310e4) DISP         ││Step 3 │ Incr 1 │ Value: 7.693814e4 │ DISP │ Set: [[ALL NODES]] (261 nodes)  ◄│
│  Step 2   (t=1.310e4) DISP         ││A/D cycle (0=ALL) ►                                                           │
│▶ Step 3   (t=7.694e4) DISP         ││──────────────────────────────────────────────────────────────────────────────│
│  Step 4   (t=7.694e4) DISP         ││● NODAL DISPLACEMENT (Field: DISP)                                            │
│  Step 5   (t=9.357e4) DISP         ││   Peak Magnitude (ALL): 8.066241e3 at Node #8  (Min: 0.0000e0)               │
│                                    ││   D1    min: -5.5923e3    (Node #173  )  │  max: 7.5018e3     (Node #25)     │
│                                    ││   D2    min: -1.4282e3    (Node #7    )  │  max: 1.1808e3     (Node #55)     │
│                                    ││   D3    min: -2.6019e3    (Node #6    )  │  max: 2.6019e3     (Node #8)      │
│                                    ││   ALL   min: 0.0000e0     (Node #94   )  │  max: 8.0662e3     (Node #8)      │
│                                    ││                                                                              │
│                                    ││● CAUCHY STRESS & INVARIANTS (Field: STRESS)                                  │
│                                    ││   von Mises: 2.214251e8 at Node #2                                           │
│                                    ││   S1 (Max Principal): 3.6240e8     (#2)  │  S3 (Min Principal): -3.6240e8    │
│                                    ││(#4)                                                                          │
╰────────────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────╯
╭ Peak von Mises Stress History across Steps [Filter: [ALL NODES]] ──────────────────────────────────────────────────╮
│    3.25e8 ┤                                                                                               ╭─────   │
│           │                                                                                    ╭──────────╯        │
│           │                                                 ╭──────────────────────────────────╯                   │
│    1.86e8 ┤                                           ╭─────╯                                                      │
│           │                                    ╭──────╯                                                            │
│           │                              ╭─────╯                                                                   │
│    4.67e7 ┤ ─────────────────────────────╯                                                                         │
│           └─────────────────────────────────────────────────────────────────────────────────────────────────────   │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 [W/S] Step   [A/D] Rotate Set   [0] All Nodes   [1-9] Jump Step   [Space] Set List   [Tab] Field   [?] Help   [q/Esc]
```

Press `?` in the dashboard for the key bindings.

## Roadmap

- [ ] Contour images rendered by CalculiX GraphiX
- [ ] `cgx-top --watch`: live view of a running solve
- [ ] Windows process-tree handling for cancelled solves

## Contributing

Bug reports, decks that break a tool, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for building, testing and style, and [SECURITY.md](SECURITY.md) for reporting vulnerabilities privately. Changes are listed in the [changelog](CHANGELOG.md).

## License

Copyright (C) 2026 Carlo Daniel Monjaraz Tec.

Licensed under the [GNU Affero General Public License v3.0](LICENSE) or later. You may use, modify and sell this software. If you distribute it, or let people use a modified version over a network, you must make the complete source available under the same license and keep the copyright notices.

The keyword-card reference (`crates/calculix-mcp/resources/ccx_cards.md`) is generated from the CalculiX manual, (C) Guido Dhondt, GNU GPL version 2 or later.

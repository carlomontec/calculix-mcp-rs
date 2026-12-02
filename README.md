# calculix-mcp

[![CI](https://github.com/carlomontec/calculix-mcp-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/carlomontec/calculix-mcp-rs/actions/workflows/ci.yml)
[![Rust](https://img.shields.io/badge/language-Rust-orange.svg)](https://www.rust-lang.org/)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-server-6E56CF.svg)](https://modelcontextprotocol.io/)
[![CalculiX](https://img.shields.io/badge/CalculiX-native-2E7D32.svg)](http://www.calculix.de/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

**Let an AI agent work on real CalculiX models.** `calculix-mcp` is a Model Context Protocol server that gives Claude, Antigravity or any MCP client direct access to your finite-element work: it builds geometry and meshes through CalculiX GraphiX, reads decks with their whole `*INCLUDE` tree and edits them into new files, checks the mesh, selects faces and finds contact pairs, runs the solver in the background, explains convergence problems, and quotes exact results with node ids from ASCII or binary `.frd` files.

There is no AI model inside the server: it is a plain interface that reads CalculiX files and runs ccx and cgx, so every number in an answer comes from CalculiX, not from the language model. It is written in Rust, works on the decks and result files you already have, and never asks the model to estimate a number it can compute. The repository also includes [`cgx-top`](#cgx-top-results-in-your-terminal), a small terminal tool for checking results by hand.

```mermaid
flowchart TB
    U(["You"])
    C["AI client<br/>Claude Code · Antigravity · VS Code<br/>asks and phrases"]
    S["calculix-mcp<br/>20 tools · no AI inside<br/>reads files<br/>runs ccx and cgx"]
    subgraph CX["CalculiX"]
        M["MultiSolver (ccx)<br/>MUMPS · Accelerate · PARDISO · SPOOLES<br/>JSON run report"]
        G["GraphiX GLFW (cgx)<br/>geometry · meshing"]
        F[("Your models<br/>.inp · .frd · .dat · .sta · .cvg")]
    end
    U -- "1 question" --> C
    C -- "2 tool call<br/>MCP over stdio" --> S
    S -- "solves<br/>in the background" --> M
    S -- "builds geometry<br/>and meshes" --> G
    S -- "reads · writes<br/>new files only" --> F
    S -- "3 CalculiX values<br/>node id · step · file line" --> C
    C -- "4 answer" --> U
```

## Part of a CalculiX toolchain

`calculix-mcp` is one of three projects that together give CalculiX a modern, scriptable workflow:

| Project | Role |
|---|---|
| **calculix-mcp-rs** (this repository) | The MCP server and the Rust library behind it: deck inspection, mesh checks and face selection, solver jobs, convergence diagnosis, result queries |
| [**CalculiX MultiSolver**](https://github.com/carlomontec/CalculiX-CrunchiX-MultiSolver) | A multi-platform edition of the CalculiX solver (CrunchiX) with selectable sparse solvers (MUMPS, Apple Accelerate, PARDISO, SPOOLES) and JSON run telemetry, which `calculix-mcp` reads to report each solve. With MUMPS or Accelerate it solved the rotor and NACA blade benchmarks 2 to 8 times faster than SPOOLES |
| [**CalculiX GraphiX GLFW**](https://github.com/carlomontec/CalculiX-GraphiX-GLFW) | A multi-platform edition of the CalculiX pre- and post-processor (GraphiX) on GLFW, whose batch mode `calculix-mcp` runs to build geometry and meshes, and whose command channel will let it render contour plots |

## What a session looks like

Condensed from a real Claude Code session on the 7-sector compressor rotor benchmark (a 74,000-line deck and a 409 MB result file). The numbers are the server's output.

> **You:** Is the rotor deck sound, and what did the last run give?
>
> **Agent** calls `inp_inspect`, `mesh_check` and `frd_summary`, then answers:
>
> The deck is a cyclic-symmetry model (`*CYCLIC SYMMETRY MODEL, N=7`) in 5 files with no missing includes: a static preload step at line 47, then a perturbation frequency step at line 57.
> The mesh is one connected part of 10,816 C3D20R elements with no free nodes and no inverted elements; volume 8,130.8 and mass 2.15e-5 in deck units. The worst aspect ratio is 26.7, at elements 7888 and 7904.
> The result file holds the full 342,139-node expansion. Modes 1, 3 and 5 at nodal diameter 5 are at 8,310, 11,052 and 15,321. Their stress peaks are normalised mode-shape amplitudes, not physical stresses.

The agent only asks and phrases. The deck facts come from `inp_inspect`, the mesh facts from `mesh_check`, and the frequencies and the remark about normalised stresses from `frd_summary`.

More examples, with the raw tool output, are in the [server README](crates/calculix-mcp/README.md); a plain-language guide to every tool is in [docs/TOOLS.md](docs/TOOLS.md).

## Highlights

- Works on existing decks: the whole `*INCLUDE` tree, cyclic symmetry, modal results with mode number and nodal diameter.
- Reads large ASCII and binary `.frd` files lazily; a 409 MB file is summarised in 0.6 s.
- Builds geometry and meshes through CalculiX GraphiX, finds contact pairs, and edits decks only by writing new files.
- Solves on a private copy of the deck in the background and always cleans up its processes.
- Confined to the models folder, no shell, and returns exact values with node ids instead of estimates.

## No AI inside

`calculix-mcp` does not generate, infer or estimate results. The AI client sits outside it and can be replaced by any MCP client; the server is plain, deterministic code.

| The server | Where it comes from |
|---|---|
| Result values: displacements, stresses, frequencies, convergence | Read from what CalculiX wrote: `.frd`, `.dat`, `.sta`, `.cvg` and the MultiSolver JSON report |
| Deck facts: cards, steps, sets, includes | Parsed from the `.inp` files, with file and line |
| Checks: von Mises, principal stresses, Tresca, element volume, mass, aspect ratio | Computed from the mesh and results with fixed formulas; the aspect ratio is the longest over the shortest corner-node edge of an element |
| Geometry and meshes | Built by CalculiX GraphiX in batch mode |

What it does not have: no language model, no training data, no surrogate model, no new physics.

**The numbers still need careful interpretation.** Units are whatever the deck uses, and what a value means depends on the analysis, the step and the set. The server returns the context with each number (step, mode, nodal diameter, node id, set) and adds notes where a value is easy to misread, for example that stresses from a frequency step are normalised mode-shape amplitudes, not physical stresses.

## Why Rust

- **One binary.** `cargo build --release` gives a single executable: no Python environment or Node runtime to install next to CalculiX, which helps on locked-down workstations and compute nodes.
- **Large result files.** `.frd` files run to gigabytes. The library indexes them lazily and reads only the steps and sets a question needs, in parallel.
- **Robust parsing.** The server reads files it did not write, some truncated or malformed. A bad file gives an error, not a crash.
- **One library, two front ends.** The same `cgx-core` crate drives the MCP server and `cgx-top`.
- **MCP support.** The official Rust MCP SDK (`rmcp`), `tokio` for background solver jobs, and tool schemas generated from the Rust types, so the schema cannot drift from the code.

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

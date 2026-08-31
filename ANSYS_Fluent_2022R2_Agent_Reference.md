# ANSYS Fluent 2022 R2 — Agent Reference Book

> **Purpose**: A concise, structured reference for an AI agent to operate ANSYS Fluent 2022 R2 via CLI, TUI, and journal files.  
> **Emphasis**: 2D, double precision, meshing, FSI, modeling.  
> **Sources**: Ansys Fluent User Guide, Theory Guide, Text Command List, Tutorial Guide (2022 R2–2025 R2), FluentTUIDoc (bilingual JSON), System Coupling docs.

---

## Table of Contents

1. [Starting Fluent](#1-starting-fluent)
2. [Journal Files](#2-journal-files)
3. [TUI Command Reference](#3-tui-command-reference)
4. [Meshing](#4-meshing)
5. [File I/O — Case, Data, Mesh, Export](#5-file-io--case-data-mesh-export)
6. [Modeling — Solver, Materials, Boundary Conditions](#6-modeling--solver-materials-boundary-conditions)
7. [Solution Setup & Monitoring](#7-solution-setup--monitoring)
8. [Post-Processing](#8-post-processing)
9. [FSI — Fluid-Structure Interaction](#9-fsi--fluid-structure-interaction)
10. [Command Line Options](#10-command-line-options)
11. [Common Journal File Patterns](#11-common-journal-file-patterns)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Starting Fluent

### Launcher Versions

| Command | Dimension | Precision |
|---------|-----------|-----------|
| `fluent 2d` | 2D | Single |
| `fluent 3d` | 3D | Single |
| `fluent 2ddp` | 2D | **Double** |
| `fluent 3ddp` | 3D | **Double** |

**For 2D double precision (most common for this agent)**:
```bash
fluent 2ddp -g -t4 -i run.jou
```

### Key Flags

| Flag | Meaning |
|------|---------|
| `-g` | Run without GUI (batch mode) |
| `-t<N>` | Number of parallel processes |
| `-i <file>` | Read and execute journal file |
| `-meshing` | Start in meshing mode |
| `-tm<N>` | Number of meshing processes |
| `-case <file>` | Read case file on startup |
| `-data` | Also read data file (with `-case`) |
| `-command="<tui>"` | Execute TUI command at startup |
| `-post` | Pre/post-processing only (no solve) |
| `-license=enterprise` | Set capability level |

### Meshing Mode

```bash
# Start in meshing mode with 4 processes
fluent 3ddp -meshing -tm4

# Combined: meshing with 4 processes, solution with 8
fluent 3ddp -meshing -tm4 -t8
```

**Note**: Meshing workspace always runs in double precision. You cannot switch from meshing to solution mode with a different number of processes on Windows.

### Double Precision — When to Use

- Geometry with disparate length scales (e.g., long thin pipe)
- Multiple enclosures connected via small-diameter pipes
- When single-precision residuals plateau above convergence criteria
- **Nodal coordinates are always stored in double precision** regardless of solver mode

---

## 2. Journal Files

### What They Are

A journal file (`.jou`) is a plain-text sequence of TUI/Scheme commands that Fluent executes sequentially. Equivalent to typing commands interactively.

### Creating Journal Files

**Method 1 — Record interactively**:
```
File → Write → Start Journal...
File → Write → Stop Journal
```
Or via TUI:
```
file/start-journal run.jou
file/stop-journal
```

**Method 2 — Write manually** in a text editor using TUI commands.

### Running Journal Files

**Batch mode** (no GUI):
```bash
fluent 2ddp -g -i run.jou > fluent.log 2>&1
```

**Interactive mode**:
```
File → Read → Journal...
```
Or via TUI:
```
file/read-journal run.jou
```

### Journal File Structure

```scheme
; Comments start with semicolon
; Read the case
/file/read-case "model.cas.h5"

; Initialize
/solve/initialize/initialize-flow

; Run iterations
/solve/iterate 500

; Save results
/file/write-data "model-final.dat.h5"
/file/write-case-data "model-final.cas.h5"

; Exit
/exit yes
```

### Important Rules

- Journal files contain **only commands**, not responses to prompts
- If Fluent expects user input (e.g., overwrite confirmation), the journal must include the response
- Use `file/confirm-overwrite? no` to suppress overwrite prompts
- Always end batch journals with `/exit yes`
- `file/set-tui-version` can be added for backward compatibility

---

## 3. TUI Command Reference

The Text User Interface (TUI) is a hierarchical menu system written in Scheme. Commands are organized as paths.

### 3.1 File Commands (`file/`)

| Command | Description |
|---------|-------------|
| `file/read-case "path"` | Read case file (mesh + settings) |
| `file/read-data "path"` | Read data file (solution) |
| `file/read-case-data "path"` | Read case and data together |
| `file/write-case "path"` | Write case file |
| `file/write-data "path"` | Write data file |
| `file/write-case-data "path"` | Write case + data |
| `file/read-mesh "path"` | Read mesh file |
| `file/write-mesh "path"` | Write mesh file |
| `file/read-journal "path"` | Read/execute journal file |
| `file/start-journal "path"` | Start recording journal |
| `file/stop-journal` | Stop recording journal |
| `file/start-transcript "path"` | Start recording transcript |
| `file/stop-transcript` | Stop recording transcript |
| `file/auto-save/root-name "name"` | Set auto-save root name |
| `file/auto-save/data-frequency <n>` | Auto-save data every N iterations |
| `file/auto-save/case-frequency <n>` | Auto-save case every N iterations |
| `file/binary-files? yes/no` | Binary or ASCII output |
| `file/cff-files? yes/no` | Use CFF format (binary only) |
| `file/confirm-overwrite? no` | Suppress overwrite prompts |
| `file/set-tui-version "25.1.0"` | Backward compatibility |
| `file/import/` | Import mesh from external formats |
| `file/export/` | Export data (CSV, CGNS, etc.) |

**Import submenu** (`file/import/`):
- `file/import/fluent-2d-mesh` — Read 2D mesh into 3D version
- `file/import/gambit-vol-mesh` — GAMBIT volume mesh
- `file/import/cad` — CAD geometry import
- `file/import/cgns-vol-mesh` — CGNS volume mesh
- `file/import/ansys-vol-mesh` — Ansys volume mesh
- `file/import/nastran-vol-mesh` — NASTRAN volume mesh
- `file/import/hypermesh-vol-mesh` — HYPERMESH volume mesh

**Export submenu** (`file/export/`):
- `file/export/cgns` — CGNS format
- `file/export/ascii` — ASCII data
- `file/export/system-coupling-definition-file-settings/` — System coupling SCP

**FSI** (`file/fsi/`):
- `file/fsi/` — Enters the fluid-structure interaction menu (for mapping structural data)

### 3.2 Define Commands (`define/`)

**Models** (`define/models/`):
- `define/models/solver/pressure-based` — Pressure-based solver
- `define/models/solver/density-based` — Density-based solver
- `define/models/viscous/laminar` — Laminar flow
- `define/models/viscous/k-epsilon` — k-ε turbulence model
- `define/models/viscous/k-omega` — k-ω turbulence model
- `define/models/viscous/sst` — SST k-ω model
- `define/models/viscous/spalart-allmaras` — Spalart-Allmaras
- `define/models/energy? yes/no` — Enable energy equation
- `define/models/multiphase/model` — Multiphase model (VOF, Eulerian, Mixture)
- `define/models/discrete-phase/model` — Discrete Phase Model (DPM)

**Dynamic Mesh** (`define/dynamic-mesh/`):
- `define/dynamic-mesh/dynamic-mesh` — Enable dynamic mesh
- `define/dynamic-mesh/zones/create` — Create dynamic mesh zone
- `define/dynamic-mesh/zones/delete` — Delete dynamic mesh zone
- `define/dynamic-mesh/smoothing-method` — Set smoothing method (spring, diffusion, linearly-elastic-solid)
- `define/dynamic-mesh/remeshing-method` — Set remeshing method (local, global, 2.5D)
- `define/dynamic-mesh/overset? yes/no` — Enable overset meshing

**Materials** (`define/materials/`):
- `define/materials/change-create` — Create/edit material
- `define/materials/copy` — Copy material from database
- `define/materials/delete` — Delete material

**Boundary Conditions** (`define/boundary-conditions/`):
- `define/boundary-conditions/velocity-inlet` — Set velocity inlet BC
- `define/boundary-conditions/pressure-outlet` — Set pressure outlet BC
- `define/boundary-conditions/wall` — Set wall BC
- `define/boundary-conditions/symmetry` — Set symmetry BC
- `define/boundary-conditions/axis` — Set axis BC (2D axisymmetric)
- `define/boundary-conditions/periodic` — Set periodic BC
- `define/boundary-conditions/pressure-far-field` — Far-field BC (compressible)
- `define/boundary-conditions/mass-flow-inlet` — Mass flow inlet BC

**Cell Zone Conditions** (`define/cell-zone-conditions/`):
- `define/cell-zone-conditions/fluid` — Set fluid zone properties
- `define/cell-zone-conditions/solid` — Set solid zone properties

**Operating Conditions** (`define/operating-conditions/`):
- `define/operating-conditions/operating-pressure` — Set operating pressure
- `define/operating-conditions/gravity? yes/no` — Enable gravity
- `define/operating-conditions/gravity/acceleration` — Set gravity vector

**Other define menus**:
- `define/custom-field-functions/` — Custom field functions
- `define/injections/` — DPM injections
- `define/named-expressions/` — Named expressions
- `define/parameters/` — Parameters
- `define/phases/` — Multiphase phases
- `define/profiles/` — Boundary profiles
- `define/reference-frames/` — Reference frames
- `define/units` — Set unit system
- `define/user-defined/` — UDFs and UDS

### 3.3 Solve Commands (`solve/`)

**Initialization** (`solve/initialize/`):
- `solve/initialize/initialize-flow` — Standard initialization
- `solve/initialize/hyb-initialization` — Hybrid initialization
- `solve/initialize/fmg-initialization` — Full Multi-Grid initialization
- `solve/initialize/set/` — Set initialization values

**Iterate** (`solve/iterate/`):
- `solve/iterate <N>` — Run N iterations

**Monitors** (`solve/monitors/`):
- `solve/monitors/residual/convergence-criteria` — Set residual convergence
- `solve/monitors/residual/reporting` — Enable residual reporting
- `solve/monitors/surface/set-monitor` — Create surface monitor
- `solve/monitors/volume/set-monitor` — Create volume monitor

**Transient** (`solve/set/`):
- `solve/set/time-step` — Set time step size
- `solve/set/max-time` — Set maximum simulation time
- `solve/set/max-iterations` — Set max iterations per time step

### 3.4 Report Commands (`report/`)

- `report/surface-integrals` — Surface integral reports
- `report/volume-integrals` — Volume integral reports
- `report/forces` — Force reports (lift, drag, moment)
- `report/fluxes` — Flux reports (mass, heat)
- `report/discrete-phase` — DPM reports

### 3.5 Display Commands (`display/`)

- `display/contour/` — Contour plots
- `display/vector/` — Vector plots
- `display/pathlines/` — Pathlines
- `display/mesh/` — Mesh display
- `display/view/` — View settings

### 3.6 Surface Commands (`surface/`)

- `surface/iso-surface` — Create iso-surface
- `surface/plane-slice` — Create plane slice
- `surface/line-surface` — Create line surface
- `surface/point-surface` — Create point surface
- `surface/group-surfaces` — Group surfaces

### 3.7 Mesh Commands (`mesh/`)

- `mesh/modify/` — Modify mesh
- `mesh/scale` — Scale mesh
- `mesh/translate` — Translate mesh
- `mesh/rotate` — Rotate mesh
- `mesh/check` — Check mesh quality
- `mesh/quality` — Mesh quality metrics
- `mesh/repair/` — Mesh repair
- `mesh/adapt/` — Mesh adaptation
- `mesh/partition/` — Mesh partitioning (parallel)

### 3.8 Exit

- `exit` — Exit Fluent
- `exit yes` — Exit without confirmation

---

## 4. Meshing

### Meshing Mode

Fluent has two meshing workflows:
1. **Watertight Geometry Workflow** — For clean CAD geometry (recommended starting point)
2. **Fault-Tolerant Workflow** — For geometry with gaps, overlaps, or defects

### Starting Meshing Mode

```bash
fluent 3ddp -meshing -tm4
```

**Important**: Meshing mode requires `3d` or `3ddp` (not 2D). You cannot switch from meshing to solution mode with a different number of processes on Windows.

### Watertight Geometry Workflow (Step by Step)

The Watertight Geometry workflow is the standard approach for clean CAD:

| Step | Action | Key TUI Commands |
|------|--------|-----------------|
| 1 | Import CAD geometry | `file/import/cad` |
| 2 | Add local sizing (optional) | `scoped-sizing/create/` |
| 3 | Create surface mesh | `mesh/surface-mesh/generate` |
| 4 | Describe geometry (fluid/solid regions) | `geometry/describe/` |
| 5 | Update boundaries | `boundary/update` |
| 6 | Update regions | `region/update` |
| 7 | Add boundary layers (optional) | `boundary/add-boundary-layer` |
| 8 | Generate volume mesh | `mesh/volume-mesh/generate` |
| 9 | Check mesh quality | `mesh/check`, `mesh/quality` |
| 10 | Switch to solution mode | `switch-to-solution-mode` |

### Key Meshing TUI Commands

**File I/O** (`file/`):
- `file/import/cad` — Import CAD geometry
- `file/import/cad-options/` — CAD import options (tessellation, merge nodes, etc.)
- `file/read-mesh` — Read existing mesh
- `file/write-mesh` — Write mesh file

**Boundary** (`boundary/`):
- `boundary/create/` — Create boundary zones
- `boundary/modify/` — Modify boundary zones
- `boundary/merge` — Merge boundary zones
- `boundary/split` — Split boundary zones
- `boundary/auto-slit-faces` — Auto-slit boundary faces
- `boundary/check-boundary-mesh` — Check boundary mesh quality

**Mesh** (`mesh/`):
- `mesh/modify/` — Modify mesh
- `mesh/scale` — Scale mesh
- `mesh/check` — Check mesh
- `mesh/quality` — Mesh quality metrics
- `mesh/repair/` — Repair mesh
- `mesh/adapt/` — Adapt mesh

**Objects** (`objects/`) — Object-based meshing:
- `objects/cad-assemblies/` — CAD assembly management
- `objects/create/` — Create mesh objects
- `objects/update/` — Update mesh objects

**Scoped Sizing** (`scoped-sizing/`):
- `scoped-sizing/create/` — Create scoped size controls
- `scoped-sizing/delete/` — Delete scoped size controls

**Size Functions** (`size-functions/`):
- `size-functions/global` — Global size settings
- `size-functions/compute` — Compute size field

**Switch to Solution**:
- `switch-to-solution-mode` — Transfer mesh to solver

### Watertight Geometry Workflow Steps

1. Import CAD geometry (`file/import/cad`)
2. Add local sizing (optional)
3. Create surface mesh
4. Describe geometry (fluid/solid regions)
5. Update boundaries
6. Update regions
7. Add boundary layers (optional)
8. Generate volume mesh
9. Switch to solution mode (`switch-to-solution-mode`)

### Mesh Quality Metrics

- **Orthogonality** — Most important; > 0.1 for all cells, > 0.2 preferred
- **Skewness** — < 0.95 for all cells, < 0.75 preferred
- **Aspect Ratio** — < 20 for most flows, < 5 for boundary layers
- **Cell Volume** — No negative volumes, smooth transitions

---

## 5. File I/O — Case, Data, Mesh, Export

### File Types

| Extension | Contents |
|-----------|----------|
| `.cas` / `.cas.h5` | Mesh + settings (boundary conditions, models, materials, solver settings) |
| `.dat` / `.dat.h5` | Solution data (velocity, pressure, temperature, turbulence quantities) |
| `.msh` / `.msh.gz` | Mesh only (no boundary conditions) |
| `.jou` | Journal file (TUI commands) |
| `.trn` | Transcript file (input + output log) |
| `.scp` | System coupling definition file |

### Reading Files

```scheme
; Read case (mesh + settings)
/file/read-case "model.cas.h5"

; Read data (solution)
/file/read-data "model.dat.h5"

; Read both together
/file/read-case-data "model.cas.h5"

; Read mesh only (loses boundary conditions)
/file/read-mesh "model.msh"

; Read 2D mesh into 3D version
/file/import/fluent-2d-mesh "model2d.msh"
```

### Writing Files

```scheme
; Write case
/file/write-case "output.cas.h5"

; Write data
/file/write-data "output.dat.h5"

; Write case + data together
/file/write-case-data "output.cas.h5"

; Write mesh
/file/write-mesh "output.msh"
```

### Auto-Save

```scheme
/file/auto-save/root-name "run"
/file/auto-save/data-frequency 100
/file/auto-save/case-frequency 500
/file/auto-save/append-file-name-with iteration
/file/auto-save/max-files 10
```

### Export Formats

```scheme
; Export to CGNS
/file/export/cgns "output.cgns"

; Export surface data to ASCII
/file/export/ascii "surface_data.csv"

; Export system coupling definition
/file/export/system-coupling-definition-file-settings/
```

### CFF (Common Fluids Format)

- Modern default format (`.cas.h5`, `.dat.h5`)
- Always binary
- Supports compression: `file/cffio-options/compression-level 0-9`
- I/O modes: `HOST`, `NODE0`, `PARALLEL INDEPENDENT`, `PARALLEL COLLECTIVE`
- Single-precision data option: `file/cffio-options/single-precision-data? yes`

---

## 6. Modeling — Solver, Materials, Boundary Conditions

### Solver Selection

```scheme
; Pressure-based (incompressible/weakly compressible)
/define/models/solver/pressure-based

; Density-based (compressible flows)
/define/models/solver/density-based
```

### Viscous Models

```scheme
; Laminar
/define/models/viscous/laminar

; k-Standard
/define/models/viscous/k-epsilon
/define/models/viscous/k-epsilon/standard
/define/models/viscous/k-epsilon/realizable
/define/models/viscous/k-epsilon/rng

; k-Omega
/define/models/viscous/k-omega
/define/models/viscous/k-omega/sst

; Spalart-Allmaras (1-equation, aerospace)
/define/models/viscous/spalart-allmaras

; Reynolds Stress (RSM)
/define/models/viscous/reynolds-stress

; Large Eddy Simulation (LES)
/define/models/viscous/les
```

### Energy Equation

```scheme
/define/models/energy? yes
```

### Materials

```scheme
; Create/edit material
/define/materials/change-create

; Copy from database
/define/materials/copy air air_copy
```

### Boundary Conditions

**2D-specific BCs**:
- `velocity-inlet` — Specified velocity magnitude/direction
- `pressure-outlet` — Specified static pressure
- `wall` — No-slip, slip, or specified shear
- `symmetry` — Zero normal velocity and flux (2D axisymmetric or planar symmetry)
- `axis` — Axis of rotation (2D axisymmetric only)
- `pressure-far-field` — Compressible flows (Mach number + static conditions)
- `mass-flow-inlet` — Specified mass flow rate

**Setting BC values** (example for velocity inlet):
```scheme
/define/boundary-conditions/velocity-inlet inlet
; Then set: velocity magnitude, turbulence parameters, temperature, etc.
```

### Cell Zone Conditions

```scheme
; Fluid zone
/define/cell-zone-conditions/fluid fluid_zone
; Set: material, source terms, porous zone, etc.

; Solid zone (for conjugate heat transfer or FSI)
/define/cell-zone-conditions/solid solid_zone
; Set: material, source terms
```

### Operating Conditions

```scheme
; Set operating pressure (default: 101325 Pa)
/define/operating-conditions/operating-pressure 101325

; Set gravity
/define/operating-conditions/gravity yes
/define/operating-conditions/gravity/acceleration 0 -9.81 0
```

---

## 7. Solution Setup & Monitoring

### Initialization

```scheme
; Standard initialization (uses BC values)
/solve/initialize/initialize-flow

; Hybrid initialization (recommended for complex flows)
/solve/initialize/hyb-initialization

; FMG initialization (good for difficult cases)
/solve/initialize/fmg-initialization

; Set specific initialization values
/solve/initialize/set/...
```

### Iteration

```scheme
; Run steady-state iterations
/solve/iterate 1000

; Run transient time steps
/solve/dual-time-iterate <time_steps> <inner_iterations>
```

### Convergence Monitoring

```scheme
; Set residual convergence criteria
/solve/monitors/residual/convergence-criteria 1e-6 1e-6 1e-6 1e-6 1e-6 1e-6

; Enable residual plotting
/solve/monitors/residual/reporting yes

; Create surface monitor (e.g., average pressure on outlet)
/solve/monitors/surface/set-monitor
; Choose: outlet, average, static-pressure, etc.

; Create volume monitor
/solve/monitors/volume/set-monitor
```

### Transient Setup

```scheme
; Enable transient solver
/define/models/solver/transient

; Set time step
/solve/set/time-step 0.001

; Set max iterations per time step
/solve/set/max-iterations 20

; Set total time
/solve/set/max-time 1.0
```

### Solution Controls

```scheme
; Under-relaxation factors
/solve/set/under-relaxation/pressure 0.3
/solve/set/under-relaxation/momentum 0.7
/solve/set/under-relaxation/turbulent-kinetic-energy 0.8

; Discretization schemes
/solve/discretization/scheme/pressure second-order
/solve/discretization/scheme/momentum second-order-upwind
/solve/discretization/scheme/turbulent-kinetic-energy second-order-upwind

; Pressure-velocity coupling
/solve/set/p-v-coupling simple
/solve/set/p-v-coupling coupled
/solve/set/p-v-coupling piso
```

---

## 8. Post-Processing

### Contour Plots

```scheme
; Velocity magnitude contours
/display/contour/velocity-magnitude

; Pressure contours
/display/contour/static-pressure

; Temperature contours
/display/contour/temperature
```

### Vector Plots

```scheme
; Velocity vectors
/display/vector/velocity
```

### Surface Creation

```scheme
; Create plane surface
/surface/plane-slice xy-plane 0

; Create iso-surface
/surface/iso-surface velocity-magnitude 5.0

; Create line surface (for XY plots)
/surface/line-surface line-1 x1 y1 z1 x2 y2 z2
```

### XY Plots

```scheme
; Plot along a line
/plot/plot/xy-plot
; Choose: line surface, y-axis function, x-axis function
```

### Report Definitions

```scheme
; Create report definition
/solve/monitors/report-definitions/set-monitor

; Surface report (average pressure)
/report/surface-integrals area-weighted-average static-pressure outlet

; Volume report (average temperature)
/report/volume-integrals volume-average temperature fluid_zone

; Force report (drag coefficient)
/report/forces/coefficient-drag wall_flap
```

### Export Data

```scheme
; Export surface data to CSV
/file/export/ascii "surface_data.csv"
; Choose: surface, field variable, location

; Export XY plot data
/plot/export/xy-plot "profile.csv"
```

---

## 9. FSI — Fluid-Structure Interaction

### Types of FSI

1. **One-Way FSI** — Fluid results mapped to structural solver (no feedback)
2. **Two-Way FSI (Intrinsic)** — Fluent performs both fluid and structural calculations
3. **Two-Way FSI (System Coupling)** — Fluent + Mechanical coupled via System Coupling

### Intrinsic FSI (Within Fluent)

**Prerequisites**:
- 2D planar model
- Quadrilateral and/or triangular cells only
- Conformal mesh between fluid and solid zones

**Setup Steps**:

```scheme
; 1. Enable structural model
/define/models/structure/model
/define/models/structure/linear-elasticity

; 2. Define solid material (Young's modulus, Poisson's ratio, density)
/define/materials/change-create silicone-rubber
; Set: density 1600, Young's modulus 1e6, Poisson's ratio 0.47

; 3. Set cell zone conditions for solid
/define/cell-zone-conditions/solid solid_zone
; Set: material = silicone-rubber

; 4. Set structural boundary conditions on walls
/define/boundary-conditions/wall flap_attach
; Structure tab: Node X-Displacement = 0, Node Y-Displacement = 0 (fixed)

; 5. Enable dynamic mesh for FSI
/define/dynamic-mesh/dynamic-mesh
/define/dynamic-mesh/zones/create fluid_zone
/define/dynamic-mesh/zones/create solid_zone

; 6. Set transient solver
/define/models/solver/transient

; 7. Initialize and run
/solve/initialize/initialize-flow
/solve/dual-time-iterate 1000 20
```

### System Coupling FSI

**Setup**:
```bash
# Start Fluent for system coupling
fluent 3ddp -schost="machine1.domain.com" -scport=1234 -scname="Solution1"
```

**TUI commands**:
```scheme
; Initialize
solve/initialize/initialize-flow

; Start system coupling
(sc-solve)
```

**System Coupling Workflow**:
1. Set up Fluent case (fluid zones, BCs, solver settings)
2. Set up Mechanical case (structural model, material, BCs)
3. Create System Coupling setup in Workbench
4. Define data transfers (force, displacement)
5. Set coupling time step and end time
6. Run coupled simulation

**System Coupling TUI**:
- `(sc-solve)` — Start system coupling solve
- `file/export/system-coupling-definition-file-settings/` — Export SCP file
- `file/fsi/` — FSI data mapping menu

### FSI Best Practices

- Start with steady-state fluid solution first
- Use small time steps initially
- Monitor both fluid residuals and structural convergence
- Check mesh quality at interface
- Use dynamic mesh smoothing and remeshing

---

## 10. Command Line Options

### Complete Reference

| Option | Description |
|--------|-------------|
| `2d` / `3d` / `2ddp` / `3ddp` | Solver version |
| `-g` | No GUI (batch mode) |
| `-gr` | No graphics |
| `-t<N>` | Number of processes |
| `-i <file>` | Execute journal file |
| `-meshing` | Start in meshing mode |
| `-tm<N>` | Number of meshing processes |
| `-case <file>` | Read case on startup |
| `-data` | Read data with case |
| `-command="<tui>"` | Execute TUI command |
| `-license=enterprise` | Set license level |
| `-mpi=<name>` | MPI implementation |
| `-nm` | No mesh display |
| `-post` | Pre/post only |
| `-r` | List releases |
| `-r<x>` | Run specific release |
| `-env` | List environment variables |
| `-setenv="<var>=<value>"` | Set environment variable |
| `-geometry <WxH+X+Y>` | Window geometry |
| `-h<heap>` | Heap size |
| `-sifile=<name>` | Remote visualization |
| `-scheduler=<name>` | Job scheduler |
| `-scheduler_queue=<name>` | Queue name |

### Examples

```bash
# 2D double precision, batch, 4 cores, journal
fluent 2ddp -g -t4 -i run.jou

# 2D double precision, batch, journal with log
fluent 2ddp -g -i run.jou > run.log 2>&1

# Meshing mode, 4 processes
fluent 3ddp -meshing -tm4

# Meshing + solution combined
fluent 3ddp -meshing -tm4 -t8

# Execute commands at startup
fluent 2ddp -command="file/read-case model.cas.h5" -command="solve/iterate 100"

# Read case and data on startup
fluent 2ddp -case model.cas.h5 -data
```

---

## 11. Common Journal File Patterns

### Pattern 1: Basic Steady-State Run

```scheme
; Basic steady-state simulation
/file/read-case "model.cas.h5"
/solve/initialize/hyb-initialization
/solve/iterate 1000
/file/write-data "model-final.dat.h5"
/file/write-case-data "model-final.cas.h5"
/exit yes
```

### Pattern 2: Parameter Sweep

```scheme
; Parameter sweep over inlet velocities
/file/read-case "model.cas.h5"

; Set inlet velocity to 5 m/s
/define/boundary-conditions/velocity-inlet inlet
; (set velocity magnitude = 5)

/solve/initialize/initialize-flow
/solve/iterate 500
/file/write-data "model_v5.dat.h5"

; Set inlet velocity to 10 m/s
/define/boundary-conditions/velocity-inlet inlet
; (set velocity magnitude = 10)

/solve/initialize/initialize-flow
/solve/iterate 500
/file/write-data "model_v10.dat.h5"

/exit yes
```

### Pattern 3: Transient Simulation

```scheme
; Transient simulation
/file/read-case "model.cas.h5"
/define/models/solver/transient
/solve/set/time-step 0.001
/solve/set/max-iterations 20
/solve/initialize/initialize-flow
/solve/dual-time-iterate 1000 20
/file/write-data "model-transient.dat.h5"
/exit yes
```

### Pattern 4: Auto-Save During Run

```scheme
; Run with auto-save
/file/read-case "model.cas.h5"
/file/auto-save/root-name "run"
/file/auto-save/data-frequency 100
/file/auto-save/case-frequency 500
/file/auto-save/append-file-name-with iteration
/solve/initialize/initialize-flow
/solve/iterate 5000
/exit yes
```

### Pattern 5: Export Results

```scheme
; Export surface data
/file/read-case-data "model.cas.h5"
/file/export/ascii "outlet_data.csv"
; Choose: outlet surface, velocity magnitude, static pressure
/exit yes
```

### Pattern 6: Meshing Workflow

```scheme
; Watertight geometry meshing
/file/import/cad "geometry.step"
; Set import options
/file/import/cad-options/tessellation cad-faceting
/file/import/cad-options/merge-nodes? yes

; Create surface mesh
/mesh/surface-mesh/generate

; Describe geometry
/geometry/describe/fluid-regions
/geometry/describe/solid-regions

; Update boundaries
/boundary/update

; Generate volume mesh
/mesh/volume-mesh/generate

; Check mesh quality
/mesh/check
/mesh/quality

; Write mesh
/file/write-mesh "model.msh"

; Switch to solution mode
switch-to-solution-mode
/exit yes
```

### Pattern 7: FSI Setup

```scheme
; Intrinsic FSI setup
/file/read-case "flap.cas.h5"

; Enable structural model
/define/models/structure/model
/define/models/structure/linear-elasticity

; Set solid material
/define/materials/change-create silicone-rubber
; density 1600, Young's modulus 1e6, Poisson's ratio 0.47

; Set cell zone
/define/cell-zone-conditions/solid solid.5
; material = silicone-rubber

; Set structural BCs
/define/boundary-conditions/wall flap_attach
; Node X-Displacement = 0, Node Y-Displacement = 0

; Enable dynamic mesh
/define/dynamic-mesh/dynamic-mesh
/define/dynamic-mesh/zones/create fluid_zone
/define/dynamic-mesh/zones/create solid_zone

; Transient setup
/define/models/solver/transient
/solve/set/time-step 0.0001
/solve/set/max-iterations 20

; Initialize and run
/solve/initialize/initialize-flow
/solve/dual-time-iterate 1000 20
/file/write-data "fsi-result.dat.h5"
/exit yes
```

---

## 12. Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Journal stops at prompt | Unanswered confirmation | Add `file/confirm-overwrite? no` or include expected response |
| Case file won't read | Wrong version | Use `file/set-tui-version` or re-export from correct version |
| Mesh import fails | Format mismatch | Check `file/import/` options, try `file/read-mesh` instead of `file/read-case` |
| Negative volume cells | Poor mesh quality | Check mesh quality, use `mesh/repair/`, refine |
| Solution diverges | Bad initialization | Use hybrid initialization, reduce under-relaxation |
| Residuals plateau | Insufficient iterations or mesh quality | Refine mesh, check BCs, increase iterations |
| FSI diverges | Time step too large | Reduce time step, check structural BCs |
| Parallel run fails | MPI configuration | Check `-t` flag, network settings, license |

### Mesh Quality Checks

```scheme
; Check mesh
/mesh/check

; Quality metrics
/mesh/quality
; Look for: orthogonality > 0.1, skewness < 0.95, aspect ratio < 20
```

### Convergence Issues

```scheme
; Reduce under-relaxation
/solve/set/under-relaxation/pressure 0.2
/solve/set/under-relaxation/momentum 0.5

; Use coupled solver
/solve/set/p-v-coupling coupled

; Check residual criteria
/solve/monitors/residual/convergence-criteria
```

### File Compatibility

- `.cas.h5` / `.dat.h5` = CFF format (modern, binary)
- `.cas` / `.dat` = Legacy format (ASCII or binary)
- Use `file/cff-files? yes` for modern format
- Use `file/binary-files? yes` for binary legacy format

---

## Appendix A: Quick Command Lookup

### Starting a Run
```
fluent 2ddp -g -t4 -i run.jou > run.log 2>&1
```

### Reading Files
```
file/read-case "model.cas.h5"
file/read-data "model.dat.h5"
file/read-mesh "model.msh"
```

### Writing Files
```
file/write-case "output.cas.h5"
file/write-data "output.dat.h5"
file/write-case-data "output.cas.h5"
```

### Initialization
```
solve/initialize/hyb-initialization
```

### Solving
```
solve/iterate 1000
solve/dual-time-iterate 1000 20
```

### Exiting
```
exit yes
```

---

## Appendix B: File Structure for Agent Runs

```
project/
├── input/
│   ├── geometry.step       # CAD geometry
│   ├── model.cas.h5        # Case file (mesh + settings)
│   └── model.dat.h5        # Data file (optional, for restart)
├── journals/
│   ├── mesh.jou            # Meshing journal
│   ├── solve.jou           # Solution journal
│   └── postprocess.jou     # Post-processing journal
├── runs/
│   ├── run-001/
│   │   ├── fluent.log      # Console output
│   │   ├── run.jou         # Copy of journal used
│   │   ├── output.cas.h5   # Output case
│   │   └── output.dat.h5   # Output data
│   └── run-002/
└── reports/
    ├── residuals.png
    └── forces.csv
```

---

## Appendix C: Environment Variables

| Variable | Purpose |
|----------|---------|
| `ANSYSLMD_LICENSE_FILE` | License server |
| `FLUENT_ARCH` | Architecture |
| `HOOPS_PICTURE` | Graphics driver |
| `CORTEX_PRE` | Server-side rendering |

---

*Generated from ANSYS Fluent documentation (2022 R2–2025 R2). For the most current documentation, visit https://ansyshelp.ansys.com.*

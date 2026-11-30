<div align="center">

# Surfcam CAM Software — 2–5 Axis Toolpath & CNC Programming for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://wagnersilvalhr.github.io/surfcam-cam-software/)

[![powershell-7](https://img.shields.io/badge/Powershell--7-7%2B-ec4899?style=flat&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/Installs-1.2K-f472b6?style=flat&labelColor=0d1117)]() [![score](https://img.shields.io/badge/Score-4.7%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/Checks-Ok-2ea44f?style=flat&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Windows_10_%2F_11-db2777?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Surfcam CAM Software is a Windows 10/11 machining application that transforms solid models and 2D geometry into verified NC programs across 2-axis through 5-axis operations. The toolpath engine generates roughing and finishing passes with associative regeneration, so edits to source geometry propagate through downstream operations without rebuilding the session. Integrated feed and speed calculation draws on material and tool libraries to produce machine-ready parameters, while configurable post processors convert verified paths into G-code tailored to each CNC control. CNC programmers can validate stock removal and gouge detection in simulation before exporting programs to the shop floor.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Associative Toolpath Engine** — Regenerates downstream operations automatically when source geometry, stock definition, or fixture offsets change, preserving operation order and parameters across edits.

- **2-Axis Through 5-Axis Toolpath Generation** — Produces roughing, finishing, rest-machining, and continuous multi-axis paths from a single part file, with support for indexed 3+2 setups and simultaneous 5-axis contouring.

- **Solid Model Import** — Reads native and neutral solid formats, retains feature topology for selection-driven programming, and validates model integrity before toolpath computation begins.

- **Stock Simulation and Gouge Detection** — Renders material removal in 3D, flags gouges, undercuts, and rapid collisions, and reports residual stock per operation prior to post-processor output.

- **Feed and Speed Calculation** — Computes cutting parameters from tool material, workpiece material, and operation type, with per-machine and per-material overrides stored in the tool library.

- **Configurable Post-Processor Output** — Exposes editable post sources so machine-specific G-code, M-codes, and work offsets can be tuned, with a shared library path for multi-seat shops.

- **Tool and Holder Library Management** — Stores cutters, holders, and associated parameters per machine group, with shared library synchronization across seats.

- **NC Verification Reporting** — Exports per-operation reports containing cycle time estimates, tool lists, and stock removal summaries for sign-off before programs reach the floor.

- **Batch Post Export** — Posts multiple operations or part files sequentially through the command-line helper without launching the graphical interface, suitable for scheduled or unattended output.

## How It Works

Surfcam operates as a geometry-to-machine pipeline built around an associative toolpath engine. Each stage is deterministic and re-runnable, so a change at any point propagates forward without invalidating downstream work.

**1. Model Import and Stock Definition**
The application accepts 2D wireframe, surface, and solid model data through its import layer, tessellating solids into an internal B-rep representation for toolpath computation. The programmer defines stock as a bounding box, extruded profile, or imported body, and assigns work coordinate systems that map directly to machine offsets.

**2. Toolpath Generation**
The CAM kernel computes roughing and finishing paths across a range of strategies, from 2-axis contouring through continuous 5-axis surfacing. Feeds and speeds are derived from material group, cutter geometry, and holder clearance, with the tool library supplying default cutting parameters per operation. Toolpaths remain associative: editing source geometry or stock triggers regeneration of dependent operations while preserving user-defined parameters.

**3. Simulation and Verification**
Before any output is produced, the verification module renders material removal against the defined stock, checking for gouges, undercuts, and rapid-traverse collisions with fixtures and holders. Simulation detail is adjustable, trading render fidelity for memory use on large surfacing models. Reports summarize cycle time, tool usage, and stock removal per operation.

**4. Post-Processor Output**
Verified operations are translated into machine-specific NC code through editable post-processors. The post library is shared across seats, and each post exposes the G-code and M-code mapping required for a given control. Output can be produced interactively or in batch through the command-line helper, which reads saved part files and writes programs to a target directory while optionally running the verification pass first.

**5. Session and Data Management**
Part files, preferences, and caches are organized under standard Windows application data paths, with shared post and tool libraries residing in a common program data location so multiple programmers draw from a single source of truth. Session logs and simulation diagnostics are retained for troubleshooting, and auto-save intervals guard against lost work during long toolpath computations.

## Compatibility

Surfcam CAM Software is engineered for native operation on 64-bit Windows 10 (version 21H2 or later) and Windows 11 (version 23H2 or later). The application runs as a standard desktop executable and does not require a separate runtime, container, or virtualized environment. Both physical workstations and shop-floor terminals are supported, provided the display adapter exposes a DirectX 11 feature level and the system drive holds sufficient space for the toolpath cache and part archives.

Toolpath generation, solid model import, feed and speed calculation, and post-processor output all execute locally on the workstation. No network connection is required for core CAM operations; connectivity is needed only when the installation points at a shared post library, a shared tool and holder library, or a centralized license server. For multi-seat shops, the shared libraries can reside on a network share that every seat maps through the Post library path and Tool library path settings, letting machinists and programmers draw from a single authoritative source of machine profiles and cutter data.

The post-processor layer is machine-agnostic by design. Bundled posts target common mill, lathe, and wire EDM control families, and the editable post sources accept custom machine profiles for controllers not covered out of the box. Because posts are plain source files rather than compiled binaries, a shop can tune G-code and M-code output for a specific machine without rebuilding the application, and can carry those tuned posts forward across workstations by copying them into the shared library.

Simulation and verification scale with available hardware. On integrated graphics, stock removal rendering runs at reduced detail; on a dedicated GPU with adequate video memory, continuous 5-axis simulation and gouge checking remain responsive even on dense 3D surfacing models. Larger assemblies benefit from additional system memory, and the toolpath compute cache can be relocated to a faster drive when part archives grow. The command-line export helper shares the same compatibility surface as the GUI: it reads the same shared post library and user preferences, so batch posting behaves consistently with interactive posting on the same machine.

Surfcam CAM Software is distributed as a self-contained desktop build; no external site, package manager, or linked resource is required to obtain or run it. Compatibility with future Windows feature updates is maintained through the standard stable update channel, and shops that prefer to validate changes before rollout can switch to the preview channel to test new builds against their existing posts and machine profiles.

## FAQ

### Does Surfcam support simultaneous editing of a single part file?

No. A part file is single-user by design. For parallel programming, duplicate the part into separate files, divide operations by fixture or feature group, and reconcile the results through the shared post-processor and tool libraries rather than editing the same file in place.

### How can a verified post-processor be redistributed to additional seats?

Place the post source in the shared library under the program data posts directory, then configure each workstation's Post library path setting to reference that shared location. Validate the post with a single test export on the destination machine before rolling it out across the shop.

### Why does a command-line post succeed while a GUI post of the same part fails?

The command-line helper loads the shared post library and persisted preferences, but it does not inherit temporary overrides held in an active GUI session. Specify the post library path explicitly with the corresponding flag and confirm the post revision matches the one used in the GUI before comparing results.

### How does simulation detail level affect verification performance?

Higher detail levels increase VRAM consumption and extend stock removal computation time on large 3D surfacing models. For routine sign-off, Medium provides a practical balance; reserve High for final verification of contoured or multi-axis operations where gouge detection tolerance is critical.

### Can tool and holder libraries be shared across multiple workstations?

Yes. Point each seat's tool library path at the shared program data location so cutters, holders and feeds and speeds remain consistent shop-wide. Changes made by one programmer propagate to all seats on the next application launch.

### What causes a posted NC file to diverge from the simulated toolpath?

Divergence typically originates in an edited post-processor or a stale machine profile. Revert to the bundled post and re-export to isolate the source, compare the modified post against the baseline in the shared library, and verify rotary axis and work offset definitions in the machine profile before re-running the verification pass.

### Is associative regeneration available for all operation types?

Associativity applies to operations linked to source geometry and stock definitions, including milling, turning and wire EDM paths. Editing the underlying model triggers downstream regeneration without rebuilding the session; operations with manually detached geometry must be refreshed individually.

## Disclaimer

Surfcam CAM Software is provided as a professional toolpath authoring environment, and its use carries specific technical responsibilities that the operator retains at all times. The software generates machine instructions from user-supplied geometry, tool definitions and post-processor configurations; it does not independently validate that a produced NC program is safe for a given machine, fixture or material. Every posted output should be reviewed and dry-run before it reaches production equipment.

Toolpath calculation and simulation results depend on the accuracy of imported solid models, stock definitions, tool libraries and post-processor sources. Discrepancies in any of these inputs can propagate into the final G-code. The bundled verification module assists with gouge, undercut and rapid-collision detection, but it is a supplementary check rather than a substitute for operator judgment or machine-side proving.

Post-processor files are user-editable by design. Modifications to post sources, machine profiles or feed and speed tables are the sole responsibility of the programmer who applies them. Surfcam CAM Software does not warrant that altered post output will match any specific controller dialect, and any custom post should be validated against a known-good program on the target machine before shop-wide release.

License administration, shared library permissions and network share configuration fall under the responsibility of the deploying organization. Seat availability, post library visibility and tool library integrity depend on correct configuration of the paths documented in the Compatibility and FAQ sections.

The software is supplied for legitimate CAM programming and machining workflows. Operators are expected to comply with all applicable machine safety standards, shop procedures and licensing terms. Surfcam CAM Software accepts no liability for machine damage, scrapped parts, personal injury or production loss arising from the use, misconfiguration or modification of the software or its generated output.

## License

Surfcam CAM Software is distributed under the MIT License, a permissive open-source license that grants all users the right to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software without restriction. The license requires that the original copyright notice and permission notice be included in all copies or substantial portions of the software, ensuring attribution is preserved across derivative works. The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. This licensing model supports both commercial and non-commercial deployment, allowing machine shops, educational institutions, and independent CNC programmers to integrate the toolpath generation and post-processor output capabilities into their workflows without licensing fees or seat restrictions. Redistribution of modified builds is permitted provided the license terms are carried forward, and no additional restrictions may be imposed on downstream recipients.
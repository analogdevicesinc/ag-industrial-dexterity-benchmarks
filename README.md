# AG Industrial Dexterity Benchmarks

This repository, maintained by the **Analog Garage** (Analog Devices' advanced R&D lab), contains a suite of **Industrial Dexterity Benchmarks** being prepared for open source release. Each benchmark defines a real-world robotic manipulation task commonly found in industrial settings, and includes hardware fabrication files, assembly instructions, media, and scoring rubrics — everything needed to reproduce and evaluate the task independently.

---

## Benchmarks

- **Datacenter Cable Manipulation** (`datacenter-cable-manipulation/`) — Manipulation of cables in a datacenter rack environment.
- **Automotive Cable Harness** (`automotive-cable-harness/`) — Assembly and routing of an automotive-style cable harness.
- **Gearbox Assembly** (`gearbox-assembly/`) — Precision assembly of gearbox components.

---

## Repository Structure

Each benchmark follows the same layout:

```
<benchmark-name>/
├── BOM.csv                 # Bill of materials
├── LICENSE
├── instructions.md         # Task instructions
├── scoring_metrics.md      # Scoring rubric and pass/fail criteria
├── fabrication/            # .3mf (3D models), .dxf (2D cut plates)
├── media/                  # .png images, .mp4 videos
└── source/                 # .SLDPRT/.SLDASM/.SLDDRW source + STEP AP214 export
```

---

## Git LFS

This repository uses [Git Large File Storage (LFS)](https://git-lfs.github.com/) to manage large binary assets (`.3mf`, `.dxf`, `.step`, `.sldprt`, `.sldasm`, `.jpg`, `.mp4`, etc.).

**Install Git LFS before cloning:**

```sh
git lfs install
```

Then clone as normal. Without Git LFS installed, large files will not be downloaded correctly.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

---

## License

Each benchmark has its own `LICENSE` file located in its respective subdirectory. Refer to the individual `LICENSE` files for the terms governing use of each benchmark's contents.

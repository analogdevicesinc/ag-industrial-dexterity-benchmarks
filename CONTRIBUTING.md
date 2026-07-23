# Contributing to AG Industrial Dexterity Benchmarks

## Getting Started

This repository uses **Git LFS** to manage large binary files (CAD, media, and other binary assets). You must install Git LFS before cloning — otherwise large files will not be downloaded correctly.

1. Install Git LFS on your machine:
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git lfs install
   ```
2. Clone the repository:
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git clone <repository-url>
   ```
3. After cloning, pull all LFS-tracked files:
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git lfs pull
   ```

If you cloned before installing Git LFS, run `git lfs install` and then `git lfs pull` to fetch the missing files.

---

## Repository Structure

Each benchmark lives in its own top-level folder. The expected layout for a benchmark folder is:

```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
<benchmark-name>/
├── BOM.csv                 # Bill of materials — part numbers, quantities, suppliers
├── LICENSE                 # License governing this benchmark's content
├── fabrication/            # Fabrication-ready outputs (.3mf, .dxf)
├── instructions.md         # Step-by-step task instructions for operators
├── media/                  # Photos and video of the benchmark (.jpg, .mp4)
├── scoring_metrics.md      # Quantitative scoring rubric and pass/fail criteria
└── source/                 # Original CAD source files (.SLDPRT, .SLDASM, .step)
```

---

## File Format Requirements

### Fabrication Files

- Use **`.3mf`** for all 3D printable models. `.3mf` preserves print settings and is the preferred exchange format.
- Use **`.dxf`** for all 2D cut plates (laser cut, waterjet, etc.).
- **Do NOT commit `.stl` files as primary fabrication outputs.** `.stl` is acceptable only as a mesh reference (e.g., for collision geometry or visualization). It must not be the authoritative output for anything that goes to a printer or CNC.

### Source CAD

- Include the original **SolidWorks** part and assembly files (`.SLDPRT`, `.SLDASM`, `.SLDDRW`) so that geometry can be modified downstream.
- Also include a **STEP AP214 export** of the full assembly (`.step`). The STEP file must conform to **STEP AP214** — not AP203 or any other variant. This is the neutral exchange format for contributors without SolidWorks. Include SolidWorks drawing files (`.SLDDRW`) when present.
- Both the native SolidWorks files and the STEP export are required. One does not substitute for the other.

### Media

- **Images**: `.jpg` only. Avoid PNG for photographs — it produces unnecessarily large files.
- **Video**: `.mp4` only.

### Documentation

- `instructions.md` and `scoring_metrics.md` are written in **Markdown**. Do not submit PDFs.
- Markdown keeps documentation in version control as plain text, making diffs and reviews meaningful.
- Diagrams and figures referenced in documentation should be placed in `media/` and linked from the Markdown file.

---

## CRITICAL: Avoiding Licensed 3D Models

> [!WARNING]
> **Do NOT include any licensed 3D models in this repository.** This includes, but is not limited to, models downloaded from McMaster-Carr, Grainger, or any other supplier CAD library. These models are licensed for personal use only and cannot be redistributed. All geometry in this repository must be original work or explicitly open-licensed. Replace any supplier components with simplified, original geometry, or reference them by part number in the BOM only.

If a purchased or off-the-shelf component needs to be represented in the assembly, add it to `BOM.csv` with its part number and supplier. Do not model it from a supplier download. If a geometric placeholder is necessary for fit/clearance purposes, create a simplified original model (e.g., a bare rectangular extrusion or cylinder) that contains no supplier-proprietary detail.

---

## Submitting Changes

1. **Create a branch** for your work. Do not commit directly to `main`.
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git checkout -b <your-branch-name>
   ```
2. **Write clear commit messages.** State what changed and why, not just what files were touched.
3. **Do not force-add large files without LFS.** The `.gitattributes` file configures LFS tracking automatically — if you add a tracked file type, Git will route it through LFS without any extra steps. Never use `git add --force` or `GIT_LFS_SKIP_SMUDGE` to bypass this.
4. **Open a pull request** against `main`. Include a description of what changed and why the change is needed. Reference any relevant benchmark, part number, or issue.

---

## Releases

### How releases work

A GitHub Actions workflow (`.github/workflows/release.yml`) builds and publishes releases automatically. Pushing a version tag (e.g. `v1.0.0`) triggers the workflow, which:

1. Converts all `.md` files in each benchmark folder (instructions, scoring metrics, BOM notes, etc.) to PDF using **pandoc** and **tectonic**.
2. Packages each benchmark folder into its own `.zip` archive — for example, `datacenter-cable-manipulation-v1.0.0.zip` — containing both the original Markdown source files and the generated PDFs.
3. Publishes the per-benchmark zips as assets on a GitHub Release tied to that tag.

### Cutting a release

1. Tag the commit you want to release:
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git tag v1.0.0
   ```
2. Push the tag to the remote:
   ```ag-industrial-dexterity-benchmarks/.gitattributes#L1-1
   git push origin v1.0.0
   ```
3. The workflow fires automatically. Monitor its progress in the **Actions** tab of the repository.

Do not create releases by hand through the GitHub UI. Let the workflow do it — manual releases will be missing the generated PDFs and may have inconsistent asset names.

### Testing the workflow without cutting a real release

The workflow supports a `workflow_dispatch` manual trigger. Use it from the **Actions** tab to run the full build-and-package pipeline without pushing a tag. Set `prerelease: true` when prompted so the result is clearly marked as a test artifact and does not appear as the latest release. This avoids polluting the tag history with throwaway version numbers.

### What is inside each zip

Each zip contains the full benchmark folder exactly as it appears in the repository, with one addition: PDFs generated from the Markdown documentation files are placed alongside their Markdown sources. The zip structure mirrors the folder structure described in [Repository Structure](#repository-structure) above.

Git LFS-tracked binary files — CAD, images, video — are included as their actual content, not as LFS pointer files. The workflow runs `git lfs pull` before packaging, so recipients of the zip do not need Git LFS installed to use the assets.

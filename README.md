<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=26&duration=3200&pause=1400&amp;color=E6EDF3&amp;center=true&amp;vCenter=true&amp;width=620&amp;lines=Dental+CAD+Developer;STL+Repair+%26+Fusion;Native+C%2B%2B+CAD+Tools;Dental-Safe+Mesh+Repair" />
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=26&duration=3200&amp;pause=1400&amp;color=0B1220&amp;center=true&amp;vCenter=true&amp;width=620&amp;lines=Dental+CAD+Developer;STL+Repair+%26+Fusion;Native+C%2B%2B+CAD+Tools;Dental-Safe+Mesh+Repair" alt="Dental CAD developer: STL repair and fusion, native C++ CAD tools, dental-safe mesh repair" />
</picture>

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-1E3A8A?style=flat-square)](https://github.com/IIINouRIII/dental-stl-fixer-pro/blob/main/LICENSE)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

</div>

I am a software developer for dental laboratories. My work sits where
**digital dentistry meets geometry**: STL files that must be exact, meshes that
must be watertight, and CAD data that a milling machine can trust. I build the
tools that fix those files without touching the anatomy of a restoration.

I write the mesh engine myself. Python and `trimesh` for analysis and repair,
`manifold3d` for boolean fusion, native C++ for the parts where speed and
memory matter. On top I build the interfaces: React, TypeScript and Three.js
for inspection, FastAPI for the service layer, Docker for a clean deployment.

## Currently building

### [Dental STL Fixer Pro](https://github.com/IIINouRIII/dental-stl-fixer-pro)

A dental STL analysis, repair and fusion tool. One STL can hide several
disconnected bodies — a crown and its abutment in one file. The tool detects
every shell, fuses the parts, repairs small holes, validates the result and
exports one clean, CAD-ready mesh. Dental-safe means: geometry is repaired,
anatomy is never smoothed.

`React` · `TypeScript` · `Tailwind CSS` · `Three.js` · `FastAPI` · `trimesh` ·
`manifold3d` · `SQLite` · `Docker`

[Repository](https://github.com/IIINouRIII/dental-stl-fixer-pro) · [Issues](https://github.com/IIINouRIII/dental-stl-fixer-pro/issues) · [Tests](https://github.com/IIINouRIII/dental-stl-fixer-pro/tree/main/tests)

**Next on the roadmap:** a proper CI pipeline for the Python test suite, release
artefacts for the Docker image, and a comparison view for before/after repair.

### Private work

Native C++ CAD for removable partial denture frameworks. In progress, not
public.

## How I work

- **The anatomy is the requirement.** A repair that moves a margin is a bug,
  not a fix.
- **Measure, then assert.** Every geometric claim gets a test: volume, shell
  count, edge manifoldness, the measured gap between two shells.
- **Small surface, real errors.** Clear messages, the measured number in the
  message, and a one-click fix where it exists.
- **Self-hosted by default.** Patient data stays inside the deployment the
  laboratory controls.

## Toolbox

| Area | Tools |
| --- | --- |
| Languages | C++, Python, TypeScript, SQL |
| Mesh and geometry | trimesh, manifold3d, numpy, scipy, Open3D |
| Backend | FastAPI, Pydantic, SQLAlchemy, SQLite, uvicorn |
| Frontend | React, Vite, Tailwind CSS, Three.js |
| Build and deploy | CMake, Docker, pytest, Render |

## GitHub

<div align="center">

<img width="480" alt="GitHub statistics for IIINouRIII: commits, pull requests, stars and rank" src="https://github-stats-extended.vercel.app/api?username=IIINouRIII&show_icons=true&theme=transparent&hide_border=true&rank_icon=github" />

<img width="480" alt="Most used languages in the public repositories: Python, TypeScript and C++" src="https://github-stats-extended.vercel.app/api/top-langs/?username=IIINouRIII&layout=compact&langs_count=8&theme=transparent&hide_border=true" />

<img width="480" alt="Contribution streak: current streak, longest streak and total contributions" src="https://streak-stats.demolab.com?user=IIINouRIII&theme=transparent&hide_border=true&disable_animations=true" />

<img width="800" alt="Contribution activity graph for the last 31 days" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=IIINouRIII&theme=github-compact&hide_border=true&area=true" />

</div>

## Open source

- `dental-stl-fixer-pro` is licensed **GPL-3.0**. Use it, change it, share your
  changes.
- Bug reports are welcome as issues. Include the STL size, the measured gap and
  the step where it failed.

## Contact

- **Work and questions:** open an issue on
  [Dental STL Fixer Pro](https://github.com/IIINouRIII/dental-stl-fixer-pro/issues).
- **Web:** [IIINouRIII.github.io](https://IIINouRIII.github.io)

<sub>All measurements in this profile come from the repositories themselves.
No private client data is shown.</sub>

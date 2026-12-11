# NShik

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=26&duration=3200&amp;pause=1400&amp;color=2F81F7&amp;center=true&amp;vCenter=true&amp;width=620&amp;lines=Geometry+Software+Engineer;Mesh+Repair+%26+Cad+Kernels;C%2B%2B+%C2%B7+Python+%C2%B7+TypeScript;Dental+CAD+Specialist" alt="Geometry software engineer: mesh repair and CAD kernels, C++, Python, TypeScript, dental CAD specialist" />

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-1E3A8A?style=flat-square)](https://github.com/IIINouRIII/dental-stl-fixer-pro/blob/main/LICENSE)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

</div>

I build software where **3D geometry has to be exact**: mesh analysis and
repair, boolean fusion, CAD data that a machine can trust, and the interfaces
that make those tools usable by people who are not engineers.

**Dental CAD is my specialisation, not my whole background.** A tooth, a
framework or a printed part — the hard problems are the same: broken meshes,
open shells, close tolerances, and results that must be reproducible. I work on
the engine and on the product around it.

## Focus

- **Mesh processing** — analysis, repair, watertightness, shell separation,
  measurement of real gaps in millimetres.
- **CAD and geometry kernels** — boolean union, topology repair, native C++ where
  speed and memory matter.
- **Product engineering** — React and Three.js inspection views, FastAPI
  services, Docker deployments, tests in the repository.
- **Domain depth** — dental laboratory workflows: crowns, abutments, partial
  denture frameworks, dental-safe repair rules.

## Selected work

### [STL Doctor](https://github.com/IIINouRIII/stl-doctor)

Open source (MIT). A browser-only mesh report: drop an STL and get triangles,
real size in millimetres, volume, separate shells, watertightness, open edges
and non-manifold edges. No upload, no install, no account. One page, no
dependencies, 21 browser checks and 9 Node checks for the parser, the geometry
maths and the interface.

`Vanilla JS` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/stl-doctor/) · [Repository](https://github.com/IIINouRIII/stl-doctor)

### [Wall Check](https://github.com/IIINouRIII/wall-check)

Open source (MIT). Wall thickness for an STL in the browser. At every sampled
face a ray crosses the wall and the result becomes a colour map, next to the
thinnest wall, the median and the share of the area under your limit. The core
is C++ — parser, uniform grid, 3D DDA ray walk — compiled to WebAssembly
without emscripten; the same source also builds a command line tool with JSON
output. 13 native checks, 7 wasm checks and 12 browser checks.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/wall-check/) · [Repository](https://github.com/IIINouRIII/wall-check)

### [Fit Check](https://github.com/IIINouRIII/fit-check)

Open source (MIT). Two STLs and one question: do they fit? Every sampled face
of part A is measured to the nearest point on part B, so the page reports the
smallest gap, the median gap and the faces that touch or sit inside B. The
closest point search runs in C++ on a uniform grid, compiled to WebAssembly. 20
native checks, 7 wasm checks and 11 browser checks.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/fit-check/) · [Repository](https://github.com/IIINouRIII/fit-check)

### [Unit Doctor](https://github.com/IIINouRIII/unit-doctor)

Open source (MIT). An STL has no unit. Drop a file and the page shows the size,
volume and surface area, guesses millimetres, micrometres, inches, centimetres
or metres from the largest side, and writes the mesh back in millimetres with a
recomputed normal per face. The core is C++ compiled to WebAssembly. 31 native
checks, 8 wasm checks and 15 browser checks.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/unit-doctor/) · [Repository](https://github.com/IIINouRIII/unit-doctor)

### [Overhang Check](https://github.com/IIINouRIII/overhang-check)

Open source (MIT). Which faces of an STL need support before a print. Every
face gets an angle from the horizontal, the ones under your limit are painted
red, and the page reports the share of the surface they cover. The core is C++
compiled to WebAssembly, with no maths library inside. 19 native checks, 7 wasm
checks and 12 browser checks.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/overhang-check/) · [Repository](https://github.com/IIINouRIII/overhang-check)

### [Margin Check](https://github.com/IIINouRIII/margin-check)

Open source (MIT). A margin line as a thin STL tube. Drop the point list that
exocad writes as `.xyz`, or a 3Shape `.pts` cloud: the points are sorted by
nearest neighbour when the file is a cloud, the loop is closed, a Catmull-Rom
spline is swept with a round profile at the thickness you pick, and the tube
comes out as a binary STL. The core is C++ compiled to WebAssembly, with no
maths library inside. 24 native checks, 8 wasm checks and 19 browser checks.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/margin-check/) · [Repository](https://github.com/IIINouRIII/margin-check)

### [Tune Check](https://github.com/IIINouRIII/tune-check)

Open source (MIT). A chromatic tuner in the browser. Play one note, or drop a
WAV file, and the page shows the note, the cents from that note and the input
level. The pitch detector is YIN in C++ compiled to WebAssembly, with its own
`log2` and `sin` so the build links no maths library; an A4 setting of 440,
442 or 415 Hz moves the note table. 33 native checks, 12 wasm checks and 21
browser checks, plus three WAV samples.

`C++` · `WebAssembly` · `Canvas 2D` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/tune-check/) · [Repository](https://github.com/IIINouRIII/tune-check)

### [Zone Check](https://github.com/IIINouRIII/zone-check)

Open source (MIT). The hour that works for every city. Pick the cities and the
working hours: the page shows every hour of the day in local time and marks the
hour that fits the most people. Dates, offsets and three daylight rules (EU, US,
Australia) are computed in C++ compiled to WebAssembly, with Howard Hinnant's
day-number arithmetic and no library. 56 native checks, 15 wasm checks and 33
browser checks.

`C++` · `WebAssembly` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/zone-check/) · [Repository](https://github.com/IIINouRIII/zone-check)

### [Contrast Check](https://github.com/IIINouRIII/contrast-check)

Open source (MIT). Does this text colour pass? Two colours in, and the page
gives the WCAG ratio, the AA and AAA verdicts for normal and large text, and the
nearest text colour that reaches your target. The maths — sRGB to linear light,
the ratio, OKLab distance and a binary search for the fix — is C++ compiled to
WebAssembly, with its own `pow`, `log2` and cube root. 42 native checks, 15 wasm
checks and 35 browser checks.

`C++` · `WebAssembly` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/contrast-check/) · [Repository](https://github.com/IIINouRIII/contrast-check)

### [Lock Check](https://github.com/IIINouRIII/lock-check)

Open source (MIT). A page behind a password: the text is encrypted with
AES-GCM 256 and PBKDF2-SHA-256 (310 000 rounds) in WebCrypto, and the download
is one HTML file that holds only ciphertext. No server, no key to store, no
build step — it runs on GitHub Pages. 8 Node checks and 19 browser checks,
including a real generated page opened in an iframe.

`WebCrypto` · `Vanilla JS` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/lock-check/) · [Repository](https://github.com/IIINouRIII/lock-check)

### [Members](https://github.com/IIINouRIII/members)

Open source (MIT). A static page with email and password sign-in: Supabase
handles the account, the session survives a reload, and row-level rules keep
each user's notes private. Until a project is connected the page shows a setup
card instead of a broken form. 22 browser checks against a test double.

`Supabase` · `Row-level security` · `Vanilla JS` · `GitHub Pages`

[Live app](https://iiinouriii.github.io/members/) · [Repository](https://github.com/IIINouRIII/members)

### [Dental STL Fixer Pro](https://github.com/IIINouRIII/dental-stl-fixer-pro)

Open source (GPL-3.0). A dental STL analysis, repair and fusion tool. One file
can hide several disconnected bodies — a crown and its abutment in one STL. The
tool detects every shell, fuses the parts, repairs small holes, validates the
result and exports one clean, CAD-ready mesh. Anatomy is never smoothed.

`React` · `TypeScript` · `Tailwind CSS` · `Three.js` · `FastAPI` · `trimesh` ·
`manifold3d` · `SQLite` · `Docker`

[Repository](https://github.com/IIINouRIII/dental-stl-fixer-pro) · [Issues](https://github.com/IIINouRIII/dental-stl-fixer-pro/issues) · [Tests](https://github.com/IIINouRIII/dental-stl-fixer-pro/tree/main/tests)

**Roadmap:** CI for the Python test suite, release artefacts for the Docker
image, before/after comparison view.

### Native C++ CAD — private

CAD for removable partial denture frameworks. In progress, not public. It is
where I work on kernel-level geometry: exact offsets, intersections, and
performance on real laboratory cases.

## How I work

- **The anatomy is the requirement.** A repair that moves a margin is a bug, not
  a fix.
- **Measure, then assert.** Every geometric claim gets a test: volume, shell
  count, edge manifoldness, the measured gap between two shells.
- **Small surface, real errors.** Clear messages, the measured number in the
  message, a one-click fix where it exists.
- **Self-hosted by default.** Patient data stays inside the deployment the
  laboratory controls.

## Toolbox

| Area | Tools |
| --- | --- |
| Languages | C++, Python, TypeScript, SQL |
| Mesh and geometry | trimesh, manifold3d, pymeshfix, numpy, scipy |
| Backend | FastAPI, Pydantic, SQLAlchemy, SQLite, uvicorn |
| Frontend | React, Vite, Tailwind CSS, Three.js |
| Build and deploy | CMake, Docker, pytest, Render |

## GitHub

<div align="center">

<img width="480" alt="GitHub statistics for IIINouRIII: commits, pull requests, stars and rank" src="https://github-stats-extended.vercel.app/api?username=IIINouRIII&show_icons=true&theme=transparent&hide_border=true&rank_icon=github" />

<img width="480" alt="Most used languages in the public repositories: Python, TypeScript and C++" src="https://github-stats-extended.vercel.app/api/top-langs/?username=IIINouRIII&layout=compact&langs_count=8&theme=transparent&hide_border=true" />

<img width="480" alt="Contribution streak: current streak, longest streak and total contributions" src="https://streak-stats.demolab.com?user=IIINouRIII&theme=transparent&hide_border=true&disable_animations=true" />

<img width="480" alt="Contribution activity graph for the last 31 days" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=IIINouRIII&theme=github-compact&hide_border=true&area=true" />

</div>

## Open source

- `dental-stl-fixer-pro` is licensed **GPL-3.0**. Use it, change it, share your
  changes.
- Bug reports are welcome as issues. Include the STL size, the measured gap and
  the step where it failed.

## Upstream fixes

Open pull requests to other STL projects. Each one has a reproduction and a
test:

- [node-stl #40](https://github.com/johannesboyne/node-stl/pull/40) — format
  detection for ASCII names with non-ASCII characters and binary files with
  trailing bytes.
- [JSCAD #1505](https://github.com/jscad/OpenJSCAD.org/pull/1505) — one geometry
  per solid when reading a multi-solid ASCII STL.
- [mesh-process #1](https://github.com/tinkerology/mesh-process/pull/1) — ASCII
  STL files whose solid name is not ASCII.

## Contact

- **Work and questions:** open an issue on
  [Dental STL Fixer Pro](https://github.com/IIINouRIII/dental-stl-fixer-pro/issues).
- **Web:** [IIINouRIII.github.io](https://iiinouriii.github.io)

<sub>All measurements in this profile come from the repositories themselves. No
private client data is shown.</sub>

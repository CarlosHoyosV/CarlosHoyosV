# Carlos Hoyos (`@CarlosHoyosV`)

**Mechanical Engineer | CAD Design, Structural FEA & Engineering Automation**

IPN ESIME Azcapotzalco (Mexico City) · Academic Exchange at Universidad Politécnica de Madrid (UPM - ETSII) · Bilingual (Spanish Native / English C1)

---

## Engineering Focus

I design, validate, and document mechanical components and structural assemblies, combining classical mechanical engineering with automated CAD/CAE workflows in Python.

* **CAD & Manufacturing Deliverables:** Parametric 3D modeling and 2D technical drafting in **AutoCAD** and **FreeCAD**, delivering industry-standard files (`.STEP`, `.IGES`, `.DWG`, `.DXF`, `.STL`), Bills of Materials (BOM), and GD&T documentation.
* **Structural Simulation & Optimization:** Finite Element Analysis (CalculiX `ccx`, Gmsh, ANSYS Structural) and Structural Topology Optimization focused on stiffness-to-weight efficiency, CNC manufacturability, and Factor of Safety verification.
* **Engineering Automation & Technical Publishing:** Custom Python pipelines for automated CAD/FEA scripting, computer vision kinematics, and single-source LaTeX documentation compliant with **NOM-008-SE-2021** metrology standards.

---

## Technical Stack

| Domain | Tools, Formats & Standards |
| :--- | :--- |
| **CAD & Drafting** | AutoCAD (2D/3D), FreeCAD (PartDesign, Assembly, Python API) |
| **Industry Deliverables** | `.STEP`, `.IGES`, `.DWG`, `.DXF`, `.STL`, GD&T Drawings, BOMs |
| **CAE & Simulation** | FreeCAD FEM (CalculiX `ccx`, Gmsh), ANSYS Structural FEA, Structural Topology Optimization |
| **Programming & Automation** | Python (NumPy, SciPy, Pandas), Automated CAD/FEA Scripting (Python), Git/GitHub Actions |
| **Technical Documentation** | LaTeX (XeLaTeX, `siunitx`), Markdown, Vector Technical Schematics |

---

## Featured Engineering Work

### 1. [cad-engineering-portfolio](https://github.com/CarlosHoyosV/cad-engineering-portfolio) — Interactive 3D CAD & FEA Case Studies
Parametric mechanical and structural case studies built from engineering specifications, with standard CAD exports (`.STEP`, `.DXF`, `.STL`), structural FEA validation, and an interactive browser-based 3D viewer.

* **Live 3D Portfolio Viewer:** [carloshoyosv.github.io/cad-engineering-portfolio](https://carloshoyosv.github.io/cad-engineering-portfolio/)
* **Case Study 01:** Parametric Cantilever Jib Crane — AISI A36 structural steel, analytical + CalculiX FEA verification, Factor of Safety and mass-efficiency comparison.

### 2. [bolted-joint-design-engine](https://github.com/CarlosHoyosV/bolted-joint-design-engine) — Parametric Fastener Selection, CAD & 3-Level FEA
Deterministic Python engineering pipeline for ISO 261/262 × ISO 898-1 fastener selection, CIELAB-verified SVG/TikZ diagrams, FreeCAD 3D CAD exports (`.STEP`, `.DXF`, `.STL`), and 3-level CalculiX FEA verification (Analytical + Linear Elastic + Nonlinear Contact & Thermal Preload).

* **Live Interactive Dashboard:** [carloshoyosv.github.io/bolted-joint-design-engine](https://carloshoyosv.github.io/bolted-joint-design-engine/) (`v1.0.0`, zero-CDN static site)
* **Case Study 01:** Axial-Loaded Bolted Joint — 46-candidate ISO matrix, $30^\circ$ Rotscher pressure cones, nonlinear contact separation curve.
* **Case Study 02:** Eccentric Wall-Mounted 3-Bolt Bracket — Friction-carried (Mode A) vs. eccentric shear (Mode B) with $\mu = 0.40$ vs. $\mu = 0.01$ slip FEA.
* **Case Study 03:** Fatigue-Loaded Multi-Material Pressure Flange — Goodman/Gerber/ASME/Langer fatigue verification and soft-gasket stiffness collapse FEA.

### 3. [applied-engineering-math](https://github.com/CarlosHoyosV/applied-engineering-math) — Interactive Engineering Mathematics Labs
Dependency-free computational laboratories in pure Python 3.11+ (`22` CI-verified unit tests) and self-contained HTML5/SVG (zero CDN), connecting continuum mechanics, structural dynamics, and variational PDEs with industrial design decisions.

* **Live Interactive Labs Hub:** [carloshoyosv.github.io/applied-engineering-math](https://carloshoyosv.github.io/applied-engineering-math/)
* **Lab 01:** Cauchy Stress Tensor, 2D/3D Mohr's Circle & Eigenvalues → von Mises vs. Tresca yield envelopes.
* **Lab 02:** Damped 1-DOF / 2-DOF Oscillator, modal eigenproblem, TMD antiresonance, Bode FRF & Radix-2 FFT.
* **Lab 03:** Variational weak form (Rayleigh–Ritz / Galerkin $P_1$ FEM) & 2D heat conduction PDE / Fourier series (`inferno`/`viridis`).

### 4. [fea-verification-and-mesh-benchmarks](https://github.com/CarlosHoyosV/fea-verification-and-mesh-benchmarks) — Deterministic FEA Verification Suite *(in progress)*
Repository foundation and CI/CD pipeline (`MIT`, CIELAB palette, isotropic material constants, `unittest` suite) established for 5 classical CalculiX benchmarks: mesh convergence & Roache GCI (`C3D4`/`C3D10`/`C3D20R`), $90^\circ$ singularity vs. fillets (`Kt`), matrix stiffness vs. 3D FEA, Euler/C-channel buckling (`*BUCKLE`), and CNC-filtered topology optimization.

---

## Background & Research

* **International Symposium Presenter:** Presented structural topology optimization research at the *1st International Symposium of IPN Students in the UK*, Queen Mary University of London (QMUL), 2024.
* **Repository Scope:** Public repositories highlight reproducible, standards-based engineering benchmarks and CAD/FEA deliverables; proprietary R&D and internal engineering tools remain private.

---

<details>
<summary>Resumen en Español (Perfil Profesional)</summary>

<br>

Ingeniero Mecánico por el Instituto Politécnico Nacional (ESIME Azcapotzalco) con intercambio académico en la Universidad Politécnica de Madrid (UPM - ETSII). Bilingüe (Español nativo / Inglés C1).

Especializado en diseño mecánico paramétrico y dibujo técnico (**AutoCAD 2D/3D** y **FreeCAD**), análisis estructural por elementos finitos (**CalculiX**, **ANSYS**, **optimización topológica estructural**) y automatización de flujos de ingeniería en **Python**. Todos los entregables CAD se generan en formatos estándar de la industria (`.STEP`, `.IGES`, `.DWG`, `.DXF`, `.STL`) listos para manufactura o interoperabilidad con cualquier suite comercial.

Los repositorios públicos incluyen **3 demos interactivos en vivo** (visor CAD 3D, dashboard ISO de uniones atornilladas y 3 laboratorios de matemáticas aplicadas en HTML5/SVG sin CDN) además de la base en desarrollo de la suite de verificación FEA (`C3D4`/`C3D10`/`C3D20R`, GCI, singularidades y pandeo).

</details>

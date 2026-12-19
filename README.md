# Two-Stage Spur Gear Reducer Gearbox — ANSYS Static Structural FEA

Static Structural Finite Element Analysis (FEA) of the two-stage spur gear reducer gearbox shaft in **ANSYS Workbench 2027 R1 (Student)**, evaluating **Equivalent (von-Mises) Stress**, **Total Deformation**, and **Safety Factor**.

- **3D CAD Source Repository:** [Two-Stage-Spur-Gear-Reducer-Gearbox-SolidWorks](https://github.com/huzaifashoaib777-ai/Two-Stage-Spur-Gear-Reducer-Gearbox-SolidWorks-)
- **Full Solved Project Archive:** [`Gear Box.wbpz`](Gear%20Box.wbpz) *(7.76 MB — includes geometry, mesh, setup, and solved `file.rst` results)*

---

## Simulation Setup

| Parameter | Value |
| :--- | :--- |
| **Software** | ANSYS Workbench 2027 R1 Student (MAPDL Solver) |
| **Source CAD** | `Two Stage Reducer Gearbox Assembly.IGS` → DesignModeler (`Geom.agdb`) |
| **Analysis Type** | Static Structural |
| **Material** | Structural Steel ($E = 200\text{ GPa}$, $\rho = 7850\text{ kg/m}^3$) |
| **Mesh** | `10,722` nodes / `5,642` elements |
| **Boundary Conditions** | Fixed Support, Remote Moment, Remote Displacement |

---

## Results Summary

| Metric | Minimum | Maximum | Average |
| :--- | :---: | :---: | :---: |
| **Equivalent (von-Mises) Stress (MPa)** | `6.1197 × 10⁻⁶` | `0.04359` | `2.8931 × 10⁻³` |
| **Total Deformation (mm)** | `0.00000` | `2.9203 × 10⁻⁵` | `3.1876 × 10⁻⁶` |
| **Safety Factor (Stress Tool)** | `15` *(max display cap)* | `15` | `15` |

### Equivalent (von-Mises) Stress
[Gear%20Box%20stress%20.jpg]

### Total Deformation
[Gear%20Box%20total%20deformation%20.jpg]

### Safety Factor
[Gear%20Box%20Safety%20Factor.jpg]

---

## How to Open & Reproduce

1. Download or clone this repository.
2. Open **ANSYS Workbench** (2027 R1 or newer).
3. Go to **File → Restore Archive...** and select `Gear Box.wbpz`.
4. Double-click **Results** under **Static Structural (B)** to view all solved contour plots directly (or click **Update Project** to re-solve).

## Author

**Huzaifa Shoaib** — Mechatronics Engineering, CEME, NUST  
GitHub: [@huzaifashoaib777-ai](https://github.com/huzaifashoaib777-ai)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

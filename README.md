# Scientific Visualizations Portfolio

This repository contains verified engineering documentation and rendering pipelines built using the Exodus II database format to analyze transient multi-variable structural mechanics simulations.

## Project: Non-Linear Buckling Dynamic Analysis (Strain & Kinematic Mapping)
* **Software Environment:** ParaView v6.1.1 (Windows MSVC AMD64)
* **Dataset Target:** `can.ex2` (Finite Element Method Simulation)
* **Deformation Mapping:** Transformed standard block data to the Equivalent Plastic Strain (EQPS) scalar tensor field, optimizing a continuous scientific color ramp to isolate peak shear strain anomalies under compressive loads.
* **Kinematic Vector Superimposition:** Layered a continuous 3D Glyph filter array across the mesh boundaries. Configured arrow primitive orientation and scale dimensions to dynamic localized Velocity (VEL) magnitude parameters.

### Project Deliverables
* [📥 Download Replication Pipeline State File (.pvsm)](./can_displacement_pipeline.pvsm)
* High-resolution spatial simulation output frame shown below:

![Kinetic Analysis](./advanced_vector_analysis.png)

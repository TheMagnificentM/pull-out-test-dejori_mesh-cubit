# 3D Pull-Out Test (Headed Stud) - Cubit Mesh

This repository contains a Coreform Cubit journal file (`.jou`) and the generated finite element mesh (`.cdb`) for a pull-out test experimental setup according to Dejori.

## Overview
The model represents a steel anchor embedded in a concrete block with steel supports. The script handles the complete geometry creation, partitioning, and hexahedral meshing (HEX20 elements). 

It generates three main element blocks to allow for direct and easy material assignment:
* `concrete`
* `steel_supports`
* `steel_anchor`

## Boundary Conditions & Sets
To ensure the mesh can be directly used in the subsequent finite element analysis, the journal file pre-defines all necessary nodesets and sidesets:
* **Supports & Symmetries:** Boundary conditions for the supports (`bc_left`, `bc_right`, `x_fix`) and symmetry planes (`z_symm`).
* **Loads & Kinematics:** Sets for load application (`load`) and anchor displacement tracking (`displacement_anchor`).
* **Contacts:** Explicitly separated interfaces between the steel anchor and the concrete. These are divided into "left" and "right" sides, as well as vertical and horizontal segments, providing both Nodesets and Sidesets for precise contact definitions in the solver.

## Usage
To generate or modify the mesh, run the journal file ("VA1_EBT6_MOOSE.jou") in Coreform Cubit.

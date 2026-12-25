# Thermal Conductivity Data for Porous Spinodoids

This repository contains the finite element (FE) dataset used to train the feed-forward neural network in the following paper:

S. Yildiz and P. Acar, "Inverse design of spinodoids for thermal anisotropy," *Machine Learning: Engineering*, in revision.

The dataset has 600 porous spinodoid designs. Each design is defined by three cone angles and a relative density. The outputs are the effective thermal conductivities along the three Cartesian directions, computed with FE analysis and volume averaging. The base material is Ti-6Al-4V with a thermal conductivity of 6.7 W/m°C, and the pores are treated as thermally insulated.

## Files

| File | Content | Unit |
|---|---|---|
| `design_parameters_inputs.txt` | Cone angles `theta_1`, `theta_2`, `theta_3`, and relative density `rho` (one header line, then 600 rows) | degrees; `rho` is dimensionless |
| `qx_values_output_1.txt` | Effective thermal conductivity along the x-direction (600 rows, no header) | W/m°C |
| `qy_values_output_2.txt` | Effective thermal conductivity along the y-direction (600 rows, no header) | W/m°C |
| `qz_values_output_3.txt` | Effective thermal conductivity along the z-direction (600 rows, no header) | W/m°C |

The rows of the four files correspond to each other. Row *i* of each output file belongs to the design in row *i* of the input file, after its header line.

## Design parameters

- Each cone angle is either 0° (inactive cone) or between 15° and 90°.
- The relative density is between 0.3 and 0.8.

## Citation

If you use this dataset, please cite the paper above. The full reference will be added after publication.

## Acknowledgment

This study is supported by the National Science Foundation (NSF) CAREER Award CMMI-2236947 and by the Department of Defense through the Future Additive Interdisciplinary Manufacturing (FAIM) project. This material is based upon work supported by the National Defense Education Program (NDEP) for Science, Technology, Engineering, and Mathematics (STEM) Education, Outreach, and Workforce Initiative Programs under Grant No. HQ0034231004. The views expressed in written materials or publications, and/or made by speakers, moderators, and presenters, do not necessarily reflect the official policies of the Department of Defense nor does mention of trade names, commercial practices, or organizations imply endorsement by the U.S. Government.

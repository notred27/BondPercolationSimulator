# Bond Percolation

Bond percolation is a sub-area of graph theory and probability theory that studies the properties of random subgraphs that emerge when edges in specific graphs are
independently kept with some probability p. For specific graphs, there are certain values of p at which infinitely connected clusters suddenly appear. This is called 
a graph's _critical probability_ (denoted $p_c$).

<img src ="Figures/f1.png" width="600px" maxWidth="600px" />

While proving exact values for $p_c$ can be hard, we can estimate this value through computer simulations. The code in this repository can be used to estimate these values for 
certain graphs, and provide interactive simulations for people to better understand percolation.

<img src ="Figures/est_probs.png" width="600px" maxWidth="600px" />



| Lattice  | Known $p_c$ | Simulated $p_c$
| ------------- | :-------------: | :-------------: |
| Triangle | $2\sin(\frac{\pi}{18})$ | 0.3287 |
| Square ($L^2$)  | $\frac{1}{2}$ | 0.4853 |
| Cube ($L^3$) | $\approx 0.2488$  | 0.2549 |
| Complete Graph ($K_{50}$)  | $\frac{1}{50}$ | 0.0274 |
| Complete Graph ($K_{100}$)  | $\frac{1}{100}$ | 0.0127 |
| Complete Graph ($K_{150}$)  | $\frac{1}{150}$ | 0.0076 |

You can read more about this topic [in the final report this code was created for](Math_Final_Report.pdf).

## Features
- Simulates Bond Percolation: Runs simulations on finite 2D square, triangle, 3D cube, and complete graphs

- Interactive Visualization: Includes interactive simulations to demonstrate the phase transition phenomenon where large components suddenly appear

- Component Size Analysis: Records and averages the size of the connected component containing the origin as edge probability p varies

![Cube Lattice](Figures/cube_lattice.png)

## How to Run

Python is required to run this project. To install the necessary libraries, first run
```
pip install -r requirements.txt
```

To explore the interactive simulations:
```
python Interactive/InteractiveGraphs.py
python Interactive/CompleteGraphs.py
```

To plot the saved estimates, run the plotting scripts from their folder, since they read the `.csv` files by relative path:
```
cd PlotEstimates
python plot_data.py
python plot_cg_data.py
```

## Project Layout

- **Interactive**: Contains the code for interactive simulations such as
  -  `InteractiveGraphs.py` which simulates bond percolation on the square, triangle, and cube lattices, and
  -  `CompleteGraphs.py` which simulates bond percolation on a complete graph (a.k.a., the Erdős–Rényi model)

- **GenerateData**: Contains scripts to simulate bond percolation on different lattices and generate `.csv` files containing this data
- **PlotEstimates**: Contains scripts to plot calculated estimates alongside the known values of $p_c$

## Simulation Settings

The scripts in `GenerateData` are currently set to:

| Script | Graph size | Values of p | Trials per value |
| --- | :---: | :---: | :---: |
| `square_sim.py` | 200 × 200 | 30, from 0.1 to 0.9 | 30 |
| `triangle_sim.py` | 200 × 200 | 30, from 0.1 to 1.0 | 30 |
| `cube_sim.py` | 35 × 35 × 35 | 30, from 0.1 to 0.4 | 30 |
| `cg_sim.py` | 150 vertices | 1000, from 0 to 0.15 | 100 |

The lattice scripts record the mean size of the cluster containing the center vertex. The complete graph script records the mean fraction of vertices in the largest component.

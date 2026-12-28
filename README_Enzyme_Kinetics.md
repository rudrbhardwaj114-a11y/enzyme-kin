# Enzyme Kinetics: Michaelis–Menten Parameter Estimation

## Project overview

This project analyses enzyme reaction-rate data using the Michaelis–Menten equation. It estimates the kinetic parameters **Vmax** and **Km**, compares non-linear fitting with the Lineweaver–Burk method, and demonstrates the effect of competitive inhibition.

The notebook uses the reaction-rate data supplied in the assignment. The competitive-inhibitor curve is simulated for demonstration and is not experimental data.

## Objectives

1. Plot reaction velocity against substrate concentration.
2. Fit the Michaelis–Menten equation using `scipy.optimize.curve_fit`.
3. Estimate Vmax and Km, including approximate standard errors.
4. Create a Lineweaver–Burk plot and calculate its parameter estimates.
5. Simulate competitive inhibition and plot the inhibited curve beside the original curve.
6. Explain which estimation method is more reliable and why reciprocal plots can distort errors.

## Project files

- `Enzyme_Kinetics_Michaelis_Menten_Final.ipynb` — Main Jupyter/Google Colab notebook containing the data, calculations, plots, model fitting, comparison, and conclusion.
- `README.md` — Project description and instructions.

## Data used

| Substrate concentration [S] (mM) | Velocity v (µM/min) |
|---:|---:|
| 0.5 | 2.5 |
| 1 | 4.3 |
| 2 | 6.7 |
| 4 | 9.0 |
| 8 | 10.8 |
| 16 | 11.9 |
| 32 | 12.5 |

## Tools and libraries

- Python 3
- NumPy
- Pandas
- Matplotlib
- SciPy (`scipy.optimize.curve_fit` and `scipy.stats.linregress`)

Install the required libraries in a local Python environment:

```bash
pip install numpy pandas matplotlib scipy
```

## How to run

### Google Colab

1. Download `Enzyme_Kinetics_Michaelis_Menten_Final.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook**.
4. Upload the notebook.
5. Select **Runtime → Run all**.
6. Wait for the calculations, tables, and plots to appear.

### Jupyter Notebook or JupyterLab

1. Install Python 3 and the required libraries.
2. Open the notebook in Jupyter.
3. Run all cells from top to bottom.

## Methods

### 1. Michaelis–Menten model

The equation used is:

```text
v = (Vmax * [S]) / (Km + [S])
```

- `v`: reaction velocity (µM/min)
- `Vmax`: maximum reaction velocity (µM/min)
- `[S]`: substrate concentration (mM)
- `Km`: Michaelis constant (mM)

The notebook uses non-linear curve fitting on the original data. Approximate standard errors are obtained from the covariance matrix returned by `curve_fit`.

### 2. Lineweaver–Burk method

The reciprocal form is:

```text
1/v = (Km/Vmax) * (1/[S]) + 1/Vmax
```

A linear regression of `1/v` against `1/[S]` is used to estimate Vmax and Km.

### 3. Competitive inhibition

The simulated competitive-inhibition equation is:

```text
v = (Vmax * [S]) / (alpha * Km + [S])
alpha = 1 + [I]/Ki
```

In the simple competitive-inhibition model, apparent Km increases while Vmax remains unchanged. The notebook uses illustrative inhibitor values to demonstrate this effect; no inhibitor measurements were supplied in the assignment.

## Expected outputs

The notebook generates:

- A scatter plot of reaction velocity against substrate concentration.
- A non-linear Michaelis–Menten fitted curve.
- A Lineweaver–Burk reciprocal plot.
- A table comparing Vmax and Km estimates from both methods.
- A plot comparing the original and simulated competitive-inhibition curves.
- A written explanation of the methods and their limitations.

## Which fitting method is preferred?

Non-linear Michaelis–Menten fitting is generally preferred for parameter estimation because it fits the original velocity data directly. The Lineweaver–Burk method takes reciprocals, which can magnify errors at low velocities and give low-substrate observations disproportionate influence. The reciprocal plot is useful for visualization and comparison, but its estimates can be more sensitive to measurement error.

## Conclusion

This project uses Python to estimate enzyme kinetic parameters from reaction-rate data. It compares non-linear Michaelis–Menten fitting with Lineweaver–Burk linearization and demonstrates how competitive inhibition increases apparent Km without changing Vmax in the simple model. The results illustrate why fitting the original, untransformed data is generally the preferred approach.

## Submission note

The dataset provided in the assignment is used for the main parameter estimation. The competitive-inhibition curve is simulated. Add your name, course, institution, and submission date if required before publishing or submitting the project.

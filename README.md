# Lorenz63 🌀

## 📝 Description

The Lorenz system is a simplified model for atmospheric convection introduced by Edward Lorenz in 1963. It consists of three ODEs:

$$\frac{dx}{dt} = \sigma(y − x)$$
$$\frac{dy}{dt} = x(\rho − z) − y$$
$$\frac{dz}{dt} = xy − \beta z$$


This project explores numerical solutions and the chaotic behavior of the Lorenz attractor.

## ⚙️ Installation

1. Clone the repository
   ```bash
   git clone https://github.com/lucasamtaylor01/Lorenz63.git
   cd Lorenz63
   ```
2. Install the dependencies

   **Linux/macOS:**
   ```bash
   python3 -m venv .venv && source .venv/bin/activate && pip install numpy scipy matplotlib plotly pandas tabulate scikit-learn jupyter
   ```
   **Windows (PowerShell)**
   ```powershell
   python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install numpy scipy matplotlib plotly pandas tabulate scikit-learn jupyter
   ```
3. Open the notebooks in `02_src/` (`Lorenz.ipynb`, `Lorenzvar.ipynb`)

## 🚀 Features

- RK4 integration of the Lorenz system
- 2D/3D trajectory plots
- Sensitivity to initial conditions
- Least squares analysis of divergence

## 📁 Project Structure

```
Lorenz63/
├── 01_report/ # PDF and LaTeX report (documentation and analysis)
├── 02_src/ # Source code (Jupyter notebooks, Python scripts)
├── LICENSE # MIT License
└── README.md # Project documentation
```

## 🛠 Dependencies

This project uses the following Python libraries:

- [`numpy`](https://numpy.org/) — numerical computing and array operations
- [`scipy`](https://scipy.org/) — solving ODEs and cubic spline interpolation
- [`matplotlib`](https://matplotlib.org/) — 2D and 3D plotting
- [`plotly`](https://plotly.com/python/) — interactive 3D visualizations
- [`pandas`](https://pandas.pydata.org/) — organizing and exporting data tables
- [`tabulate`](https://pypi.org/project/tabulate/) — rendering tables in notebook-friendly formats
- [`scikit-learn`](https://scikit-learn.org/) — performance metrics (MAE, MSE, explained variance)

## 👥 Authors

- **[Julio Cezar de Moura Lima](https://github.com/Juliocezar7253)**
- **[Lucas Amaral Taylor](https://github.com/lucasamtaylor01)**


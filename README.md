<div align="center">

<img src="docs/readme/hero-banner.png" alt="GRIDMATH 3D - original illustrated smart-grid banner" width="100%" />

### Numerical Intelligence for Smart Grid Demand Forecasting and Optimal Energy Dispatch

**Forecast demand · Optimize generation · Explore a weather-responsive digital twin**

**[🚀 Launch Live Platform](https://gridmath-3d.onrender.com/)** &nbsp;•&nbsp; **[🏙️ Explore the 3D City](https://gridmath-3d.onrender.com/smart-city)** &nbsp;•&nbsp; **[🧮 Mathematics Lab](https://gridmath-3d.onrender.com/mathematics)** &nbsp;•&nbsp; **[📊 Forecasting](https://gridmath-3d.onrender.com/forecasting)**

`React 19` · `TypeScript` · `Vite 8` · `Three.js` · `React Three Fiber` · `Tailwind CSS 4` · `Math.js` · `KaTeX` · `Vitest` · `Render`

</div>

---

## ✨ The idea

**GRIDMATH 3D** is a mathematics-first smart-energy simulation platform. It brings together numerical demand forecasting, constrained energy dispatch, and a responsive 3D smart city so that each engineering decision can be explored through **equations, calculations, and visual outcomes**.

Instead of presenting predictions as isolated numbers, GRIDMATH 3D links **input data → mathematical forecasting → optimization → city visualization → numerical evaluation** in a single workflow.

> [!IMPORTANT]
> **Data provenance:** The built-in scenarios and default load histories are **synthetic demonstration data**, not live utility measurements. The platform supports user-provided CSV datasets for forecasting. Figures displayed in the demo must not be interpreted as real-time grid telemetry.

## 🧩 Three core modules

<div align="center">
  <img src="docs/readme/core-modules.png" alt="Three connected GRIDMATH 3D modules: Numerical Forecasting, Optimal Energy Dispatch, and 3D Smart City" width="100%" />
</div>

| Core module | Purpose | What users can explore |
|:--|:--|:--|
| 🔵 **01 · Numerical Demand Forecasting** | Estimate short-term load using numerical methods. | Interpolation, regression, 24-hour forecast, residuals and forecasting errors. |
| 🟢 **02 · Optimal Energy Dispatch** | Allocate generation and storage with mathematical constraints. | Least-cost dispatch, solar/wind availability, thermal ramp limits, battery state of charge, emissions and scenario comparisons. |
| 🟣 **03 · 3D Smart City Digital Twin** | Turn computational results into a spatial energy story. | Generation sites, residential/commercial/industrial loads, power flow, time-of-day effects and weather-responsive scenarios. |

<details>
<summary><strong>🔍 Explore the numerical experiments</strong></summary>

| Experiment | Mathematical focus |
|:--|:--|
| Newton's divided differences | Estimating values between known observations |
| Gaussian elimination with partial pivoting | Solving linear systems and checking residuals |
| Householder QR least squares | Fitting stable regression models |
| Finite-difference differentiation | Estimating how quickly demand changes |
| Trapezoidal and Simpson's quadrature | Estimating integrated energy consumption |
| Linear programming | Minimizing dispatch cost under constraints |

</details>

## 🔄 How the system works

<div align="center">
  <img src="docs/readme/system-workflow.png" alt="Five-stage pipeline: Input Data, Forecast, Optimize, Simulate and Evaluate" width="100%" />
</div>

The forecasting results feed the dispatch optimizer. The dispatch solution then controls how energy sources and demand are represented in the city. Numerical diagnostics help explain **why a result was produced**, rather than simply displaying the result.

## ∑ Built on numerical mathematics

<div align="center">
  <img src="docs/readme/numerical-methods.png" alt="Original mathematical concept illustration covering forecasting, optimization and validation" width="100%" />
</div>

| Mathematical model | Interpretation |
|:--|:--|
| $\widehat{D}(t)=a+bt$ | Introductory least-squares demand model; the forecasting laboratory also supports multiple predictors and temporal features. |
| $\min \sum_t \sum_g c_gP_{g,t}\,\Delta t$ | Basic multi-period generation-cost objective; the actual dispatch workspace incorporates additional operating terms and constraints. |
| $\sum_g P_{g,t}+B_t^{\mathrm{dis}}-B_t^{\mathrm{ch}}+U_t=D_t$ | Hourly supply-demand balance, with an explicit unmet-demand variable $U_t$ when necessary. |
| $\mathrm{RMSE}=\sqrt{\frac{1}{n}\sum_{i=1}^n(D_i-\widehat D_i)^2}$ | Forecast error evaluation on reference observations. |

<details>
<summary><strong>📐 What makes the mathematical pipeline verifiable?</strong></summary>

- **Explainable steps:** KaTeX equations and intermediate solver states in the mathematics laboratory.
- **Numerical diagnostics:** residual checks, error metrics and constraint evaluation.
- **Controlled comparisons:** evaluate alternative dispatch strategies under comparable conditions.
- **Reproducible scenarios:** use explicit inputs and exportable results instead of invented live telemetry.

</details>

## 🌆 Explore the application

| Workspace | What it does | Link |
|:--|:--|:--|
| 🎛️ **Command Center** | Scenario controls, summary metrics and synchronized 24-hour overview. | [Open](https://gridmath-3d.onrender.com/dashboard) |
| 🏙️ **3D Digital Twin** | Interactive city districts, energy infrastructure and environmental scenarios. | [Open](https://gridmath-3d.onrender.com/smart-city) |
| 🧮 **Mathematics Lab** | Equations, numerical solvers and geometric visualizations. | [Open](https://gridmath-3d.onrender.com/mathematics) |
| 📈 **Demand Forecasting** | CSV input, load forecasts, model coefficients and error analysis. | [Open](https://gridmath-3d.onrender.com/forecasting) |
| ⚡ **Optimal Dispatch** | Capacity constraints, optimized source allocation and cost analysis. | [Open](https://gridmath-3d.onrender.com/dispatch) |
| 🧪 **Experiments & Twin** | Scenario comparisons, sensitivity studies and reproducible experiments. | [Open](https://gridmath-3d.onrender.com/experiments) |
| 📄 **Scientific Reports** | Mathematical results and exportable analysis. | [Open](https://gridmath-3d.onrender.com/reports) |

## 🌤️ Scenarios and visual behavior

The platform supports scenario-driven exploration of electricity demand and generation, including **normal weekday, summer peak, cloudy conditions, high-wind supply, thermal outage, evening peak, industrial surge, and battery depletion**. The 3D environment can reflect time-of-day and weather conditions independently of the interface's light/dark theme.

**A simulated digital twin is a decision-support visualization, not a live power-grid control system.**

## 🏗️ Engineering stack

| Layer | Verified project technologies |
|:--|:--|
| Interface | React 19 · TypeScript · Vite 8 · Tailwind CSS 4 |
| 3D | Three.js · React Three Fiber · Drei |
| Mathematics | Pure TypeScript solvers · Math.js · KaTeX |
| Routing / state | React Router · Zustand |
| Validation | TypeScript type-checking · Vitest |
| Distribution | GitHub · Render Static Site |

## 🚀 Run locally

**Prerequisites:** a compatible Node.js version and npm (or Bun) installed.

```bash
git clone https://github.com/gabrieljason938-wq/GridMath-3D.git
cd GridMath-3D
npm install
npm run dev
```

Open **http://localhost:3000**.

### Build and quality checks

```bash
npm run lint       # TypeScript type-check (tsc --noEmit)
npm test           # Vitest test suite
npm run build      # Production build in dist/
npm run preview    # Preview the production build
```

> [!TIP]
> If you prefer Bun, the repository also includes `bun.lock`; use `bun install`, `bun run dev` and `bun run build`.

## 📚 Documentation and reproducibility

The repository includes a `docs/` directory with project methodology and implementation documentation. For an academic presentation, validate results with your own input dataset and report **numerical error, dispatch feasibility, units, baseline comparison and model assumptions**.

**Units:** demand and generation in **MW**; integrated energy in **MWh**; tariffs and operating costs in **INR**. Built-in data is synthetic unless explicitly replaced by a user dataset.

## 🧭 Future directions

- Connect measured utility or smart-meter datasets with documented provenance.
- Extend weather forecasts and uncertainty analysis.
- Add richer battery degradation and network constraints.
- Evaluate multi-area grids and broader scenario sensitivity.

---

<div align="center">

### Built to make mathematics visible.

**GRIDMATH 3D — Forecast smarter. Dispatch efficiently. Visualize the future.**

Maintained by **[A. Jason Gabriel](https://github.com/gabrieljason938-wq)** · [Source Repository](https://github.com/gabrieljason938-wq/GridMath-3D) · [Live App](https://gridmath-3d.onrender.com/)

<sub>Original illustrative graphics are included locally in <code>docs/readme/</code>. No screenshots, external banner services or Mermaid rendering dependencies.</sub>

</div>

# UK Clean Energy & Carbon Intensity Transition Analysis (2000–2025)

An exploratory data analysis in Python examining how the UK's electricity generation mix and carbon intensity have evolved from 2000 to 2025, benchmarked against major peer economies.

## Why This Project
Understanding the pace of power-sector decarbonisation—and where fossil-fuel reliance remains—is foundational to clean energy transition analysis, climate risk assessment, and sustainable finance.

## Dataset & Tools
- **Source:** [Our World in Data – Energy Dataset](https://github.com/owid/energy-data) (`owid-energy-data.csv`)
- **Tools:** Python (`pandas`, `matplotlib`), Google Colab

## Key Findings (2000–2025)
- **Renewables Surge:** UK renewable electricity share rose from **2.6% in 2000 to 52.0% in 2025** (+49.3 percentage points), led by **wind power (29.4%)** alongside **solar (6.6%)**.
- **Coal Phase-Out & Decarbonisation:** UK coal generation dropped from **31.8% to 0.1%**, driving a **58.3% reduction** in electricity carbon intensity (**522 → 217 gCO2/kWh**).
- **Remaining Transition Gap:** Natural gas still accounted for **31.1%** of UK electricity in 2025 (down from 39.3% in 2000), highlighting the ongoing need for storage, grid flexibility, and distributed clean energy.
- **Peer Benchmark:** On renewable electricity share, the UK outperformed **France, the United States, and India** while trailing leaders such as Denmark *(note: France maintains lower overall grid carbon intensity due to nuclear baseload, showing why renewable share and carbon intensity should be evaluated together)*.

## Visualizations
![UK Electricity Mix](chart_1_uk_electricity_mix.png)
![UK Carbon Intensity](chart_2_uk_carbon_intensity.png)
![Peer Benchmark](chart_3_peer_benchmark.png)

## Files
- `uk_clean_energy_transition.ipynb` — Full reproducible analysis notebook
- `chart_1_uk_electricity_mix.png`, `chart_2_uk_carbon_intensity.png`, `chart_3_peer_benchmark.png` — Exported visuals

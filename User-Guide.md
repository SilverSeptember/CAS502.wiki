## How to Use the Application

### Steps to set up

1. Clone the repository:
```bash
git clone https://github.com/SilverSeptember/CAS502.git
cd CAS502
```

2. Create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Launch the GUI:
```bash
python scripts/run_model.py
```

5. Run the test suite (optional, to verify everything is working):
```bash
python3 -m pytest -v
```

### GUI Guide
- Click **Run Simulation** to compute all three models (SIR, SIRS, and extended SIRS with demography and migration).
- Four tabbed plots appear on the left:
  1. **SIR vs SIRS** — Shows the proportion of the population infected
     over time for both models side by side. The SIR curve will always
     show a single epidemic wave that dies out permanently. The SIRS
     curve shows recurring waves because waning immunity and seasonality
     allow the disease to come back. Comparing the two illustrates why
     waning immunity matters for a disease like measles.
  2. **SIRS Proportion** — Shows I/N (infected as a fraction of total
     population) from the extended model that includes seasonality and
     vaccination. This plot reveals the long-term oscillating pattern
     of endemic measles — the disease never fully disappears but rises
     and falls with seasonal cycles.
  3. **Infected Count** — Shows the absolute number of infected
     individuals over time from the full model with demography,
     mortality, and importation. Unlike the proportion plots, this
     shows raw numbers so you can see the actual scale of outbreaks.
     Spikes may appear at importation pulse times (weeks 130 and 390
     by default) when external infections are introduced.
  4. **Coverage Sweep** — Shows how peak infection changes as
     vaccination coverage increases from 80% to 98%. The downward
     trend demonstrates that higher coverage reduces outbreak severity.
     The shape of this curve shows how close the population is to
     herd immunity — a steep drop indicates the threshold where
     vaccination becomes effective enough to suppress major outbreaks.
- The **Model Narrative** panel on the right displays all parameter values, derived epidemiological quantities, and key parameter relationships.
- Use **X-axis max (weeks)** + **Apply** to zoom the time-series plots (tabs 1–3).



### Editable Parameters
The toolbar lets you modify four parameters before running a simulation:
- **R0** — Basic reproduction number. For measles, typically 12–18. Higher values mean more transmissible. Default: 15.
- **gamma** — Recovery rate in 1/weeks. A value of 1.0 means an average infectious period of 1 week. Default: 1.0.
- **mu** - Natural death rate in 1/weeks. Default corresponds to a ~70-year lifespan.
- **nu** — Catch-up vaccination rate in 1/weeks. The rate at which susceptible individuals get vaccinated. Default: 0.005.

### Legacy Script
The original script ported from Jupyter can still be run directly:
```bash
python3 Epidemiology_Final_with_Migration_Final.py
```

On Windows, if Tcl/Tk is unavailable or not working properly:
```bash
MPLBACKEND=Agg python Epidemiology_Final_with_Migration_Final.py
```

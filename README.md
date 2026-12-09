# Hydrodynamics notebooks: currents and waves on a coral reef

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/ocanasilva/Coastal-Monitoring-Training_Day2_Hydrodynamics/main)

**Integrated Coastal Monitoring Training · Hydrodynamics session**

Four Jupyter notebooks that walk you through opening, checking, processing and plotting data from four common coastal instruments. All the data were collected at One Tree Reef (southern Great Barrier Reef) in 2024.

| Notebook | Instrument | What it measures | Time |
|---|---|---|---|
| `01_Vector_ADV.ipynb` | Nortek Vector (ADV) | Currents and pressure at one point | ~45 min |
| `02_ADCP.ipynb` | Nortek Signature1000 (ADCP) | Current profiles through the water column | ~45 min |
| `03_RBR_Pressure_Waves.ipynb` | RBR solo pressure transducer | Tide and waves on the reef | ~45 min |
| `04_Wave_Buoy.ipynb` | Sofar Spotter wave buoy | Offshore waves, and how much wave energy reaches three reef sites | ~40 min |

Work through them **in order**: each notebook builds on ideas from the previous one. Each notebook can also be run on its own, as it only uses files in `data/`.

The notebooks are saved **with all results already showing**. Even if you cannot install Python, you can open them and read every explanation and plot. To view them without installing anything, upload a notebook to [nbviewer.org](https://nbviewer.org) or open it in Google Colab.

---

## The paper behind the data

The data were used in:

> Meoded-Stern, L., Silva, A.P., Foo, S.A., Waller, A., Byrne, M., Vila-Concejo, A. (2025). Reef geomorphology, hydrodynamic energy and coral morphology influence recovery after bleaching. *Marine Environmental Research* 212, 107554. https://doi.org/10.1016/j.marenvres.2025.107554

The paper is open access (CC BY 4.0). A copy is in the `paper/` folder, with the Supplementary Material. **Table S1** in the Supplementary Material lists every instrument, where it was deployed and how it was set up. Section 2.4 of the paper describes the processing that these notebooks teach.

---

## Setting up (do this before the workshop if you can)

### Option A: Anaconda (recommended)

1. Install **Anaconda** or **Miniconda** from https://www.anaconda.com/download (free).
2. Open the **Anaconda Prompt** (Windows) or a **Terminal** (Mac/Linux).
3. Go to this folder. For example, if you copied it to your Desktop:
   ```
   cd Desktop/Hydrodynamics_Notebooks
   ```
4. Create the environment (this needs internet and takes 5–10 minutes, once only):
   ```
   conda env create -f environment.yml
   ```
5. Every time you want to use the notebooks:
   ```
   conda activate hydro-workshop
   jupyter lab
   ```
   JupyterLab opens in your web browser. Double-click a notebook in the left panel to open it.

### Option B: pip

If you already have Python 3.11:
```
python -m venv hydro-env
hydro-env\Scripts\activate          (Windows)
source hydro-env/bin/activate       (Mac/Linux)
pip install -r requirements.txt
jupyter lab
```

### Why the package versions are fixed

The notebooks use `dolfyn` version 1.3.0, the same version used in the paper. It only works with older versions of `numpy`, `scipy` and `setuptools`, so `environment.yml` and `requirements.txt` fix those versions. If you install the packages some other way and see an error such as `cannot import name 'cumtrapz'` or `No module named 'pkg_resources'`, this is the reason: use the environment file.

---

## What is in this folder

```
Hydrodynamics_Notebooks/
├── README.md                     this file
├── environment.yml               package list for Anaconda
├── requirements.txt              package list for pip
├── 01_Vector_ADV.ipynb
├── 02_ADCP.ipynb
├── 03_RBR_Pressure_Waves.ipynb
├── 04_Wave_Buoy.ipynb
├── data/
│   ├── vector/    GUTTER1_15_18_Nov.VEC              raw Vector file, the Gutter, 15–18 Nov 2024 (30 MB)
│   ├── adcp/      ADCP_GreenPoint_18Nov_1min.nc      ADCP, Green Point, 18–19 Nov 2024, 1-minute averages
│   │              ADCP_GreenPoint_raw_10min.nc       10 minutes of raw 4 Hz ADCP pings
│   ├── rbr/       RBR_GreenPoint_18Nov_8Hz.csv       pressure, Green Point, 18 Nov 2024, 8 Hz (30 MB)
│   ├── wavebuoy/  SPOT-30855C_..._wave.csv           Spotter export, 15–26 Nov 2024
│   │              WaveBuoy-DPE_cleaned.csv           quality-controlled buoy data, Apr–Jul 2024
│   └── reef_sites/                                   pressure at three reef sites, 17 Nov 2024, 06:00–12:00
│                  GreenPoint_RBR_17Nov_06-12.csv     RBR, Green Point, 8 Hz
│                  SharkAlley_Vector_17Nov_06-12.csv  Vector pressure, Shark Alley, 4 Hz
│                  Gutter_Vector_17Nov_06-12.csv      Vector pressure, the Gutter, 4 Hz
├── images/                       instrument photos and location maps used in the notebooks
├── paper/                        the paper and its Supplementary Material
└── outputs/                      created when you run the notebooks (your results go here)
```

**About the example data.** To keep the files small and the notebooks fast, some datasets are shorter than the full deployments:
- **ADCP:** the original files were 1–2 GB each. The example covers 26 hours, already rotated to East–North–Up with `dolfyn`, with the 4 Hz pings averaged into 1-minute ensembles. Notebook 2 shows the code used to make it.
- **RBR:** 24 hours from an 11-day record.
- **Reef sites (Notebook 4):** six hours of pressure from three sites at the same time, used to compare the wave energy reaching each site. Only the time and pressure columns were kept.
- **Vector** and **Spotter:** the original files, unchanged.

**Methods used in these notebooks.** A few choices worth knowing about:
- **Wave types** are separated by period: infragravity waves 20–300 s, swell 8–20 s and wind waves 3–8 s. The 8 s split matches the one the Spotter uses (0.127 Hz).
- **Wave spectra** are calculated from 30-minute bursts, using 7.5-minute segments, as in the paper.
- **Wave heights** from the pressure sensors are not corrected for the loss of wave signal with depth, as in the paper. This keeps the method simple; the trade-off is that the heights of the shortest waves are slightly underestimated (see the note on depth in Notebook 3).
- **Wind** in the Spotter file is **estimated from the shortest waves**, not measured: the buoy has no wind sensor (Voermans et al., 2020).

---

## Tips

- Run cells in order with **Shift + Enter**. If things get confusing, use **Kernel → Restart Kernel and Run All Cells**.
- Notebook 1 takes about a minute to run, because the raw Vector file holds one million measurements. The others take a few seconds.
- Cells marked **✏️ Try it yourself** are for experimenting. You cannot damage the data: the notebooks never change the files in `data/`.
- To use your own data, put your file in the `data/` folder and change the file name in the cell that opens it. You will probably also need to change the dates used for clipping.

## Credits

Notebooks prepared by Liav Meoded-Stern and Ana Paula da Silva, Geocoastal Research Group, School of Geosciences, The University of Sydney. Offshore wave data processed by the Coastal and Marine Science team, NSW Department of Climate Change, Energy, the Environment and Water (Kinsela et al., 2024). Maps use the Allen Coral Atlas (2020; CC BY 4.0). Please cite the paper above if you use these data or methods.

## References

- Allen Coral Atlas (2020). Imagery, maps and monitoring of the world's tropical coral reefs. https://doi.org/10.5281/zenodo.3833242
- Kinsela, M.A., et al. (2024). Nearshore wave buoy data from southeastern Australia for coastal research and management. *Scientific Data* 11, 190.
- Meoded-Stern, L., et al. (2025). See "The paper behind the data" above.
- Voermans, J.J., Smit, P.B., Janssen, T.T., & Babanin, A.V. (2020). Estimating wind speed and direction using wave spectra. *Journal of Geophysical Research: Oceans* 125(2), e2019JC015717. https://doi.org/10.1029/2019JC015717

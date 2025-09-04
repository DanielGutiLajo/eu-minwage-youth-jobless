# GHCN Climate Analysis

This repository contains workflows and tools for analyzing raw climate data from NOAA's **Global Historical Climatology Network (GHCN-M v4)**.

Data source: [NOAA NCEI GHCN v4 FTP](https://www.ncei.noaa.gov/pub/data/ghcn/daily/)

---

## Project structure

```markdown
ghcn-climate-analysis/
├── data/           # raw and processed datasets (excluded from git)
├── notebooks/      # Jupyter notebooks for data exploration and visualization
├── scripts/        # Python/R scripts for data processing
├── results/        # generated figures, tables, and outputs
├── README.md       # project description
├── LICENSE         # open source license information
└── .gitignore      # ignore large files (raw datasets, archives, etc.)
```

---

## Usage

1. **Download raw data** from NOAA’s FTP:  
   - [hhttps://www.ncei.noaa.gov/pub/data/ghcn/daily/](https://www.ncei.noaa.gov/pub/data/ghcn/daily/)

   For this project, the focus is on the **unadjusted (raw) dataset**:  
   - `ghcnm.tavg.latest.qcu.tar.gz` → unadjusted monthly average temperature  
   - `ghcnm.station.inventory.v4` → station metadata  
   - `ghcnm.readme.txt` → documentation of file formats 

2. **Place the data** inside the `data/` directory. This folder is ignored by git.  

3. Run the provided **notebooks** or **scripts** for:  
   - Extracting and cleaning raw station data  
   - Aggregating and transforming climate variables  
   - Producing visualizations and statistical summaries  

---

## Examples of analysis

- Temperature trends over time (global or regional)  
- Spatial distribution of stations and variable coverage  
- Comparisons of precipitation and temperature anomalies  
- Exploration of data quality flags and station metadata  

---

## Notes

- Raw GHCN datasets are **large**.  
- This repository does not host the data directly; it provides workflows to obtain and analyze them.  
- Only lightweight processed outputs or samples are versioned.  

---

## License

This project is released under the MIT License.  
Data is provided by NOAA NCEI (public domain).

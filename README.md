# Pathogen Archive

An interactive historical epidemiology and geospatial diffusion platform modeling the global and sub-national spread of ten major bacterial and viral outbreaks.

Built as an interdisciplinary collaboration bridging **computational data visualization** and **pathogen biology**, **Pathogen Archive** pairs geocoded historical outbreak timelines, transmission vectors, and comparative epidemiological metrics ($R_0$, case fatality rates, and incidence time-series) with a lightweight, cartography-inspired web interface.

---

## Key Features

- **Geospatial Diffusion Atlas (`Canvas` + `D3.js` + `TopoJSON`)**
  - Renders Natural Earth country polygons with coastal bathymetry halos, pan/zoom navigation, and interactive country hit-testing.
  - **Arc-Length Parameterized Route Animation:** Resamples quadratic transmission arcs into 64 equidistant screen segments so animated diffusion vectors advance at constant velocity without Bézier apex distortion.
  - **Zero-Overlap Radial Label Solver:** Uses an 8-directional bounding-box collision solver with automatic hairline leader lines to prevent overlapping country and locality tags.
- **Sub-National Locality Drill-Down**
  - Selecting any affected territory highlights its national boundary and unlocks a filterable register of recorded **States/Provinces, Cities, and Counties/Districts** with decimal coordinates and historical arrival notes.
- **Taxonomic Filtering & Biological Profiles**
  - Organizes **10 historical outbreaks** across **Bacteria (5)** and **Viruses (5)**, pairing historical context with causative agent taxonomy, reservoir ecology, transmission mechanisms, and primary literature citations.
- **Comparative Epidemiology & Time-Series Charts**
  - **Figure I (Historical Incidence Series):** Interactive SVG time-series plots showing documented mortality or case counts across each outbreak's span.
  - **Figure II (Cross-Pathogen Matrix):** Proportional comparisons of basic reproduction numbers ($R_0$) and case fatality rates (CFR).
  - **Table I (Chronological Manifest):** Searchable tabular ledger linking historical diffusion notes directly to map coordinates, plus one-click JSON dataset export.

---

## Covered Pathogens & Outbreaks

### Bacteria

| Outbreak | Period | Causative Agent | Origin / Index Zone |
| :--- | :--- | :--- | :--- |
| **Black Death (Second Plague Pandemic)** | 1338–1353 | *Yersinia pestis* | Issyk-Kul, Central Asia |
| **White Plague (Industrial Tuberculosis)** | 1780–1900 | *Mycobacterium tuberculosis* | Industrial Britain |
| **Third Cholera Pandemic** | 1846–1860 | *Vibrio cholerae* O1 Classical | Ganges-Brahmaputra Delta |
| **Great Pox (Early Modern Syphilis)** | 1494–1515 | *Treponema pallidum* subsp. *pallidum* | Naples / Atlantic Ports |
| **Medieval Leprosy (Hansen's Disease)** | 1050–1350 | *Mycobacterium leprae* | Levant / E. Mediterranean |

### Viruses

| Outbreak | Period | Causative Agent | Origin / Index Zone |
| :--- | :--- | :--- | :--- |
| **Smallpox (Columbian Exchange)** | 1518–1535 | *Variola virus* | Seville → Hispaniola |
| **1918 Influenza Pandemic (H1N1)** | Mar 1918–Apr 1920 | Influenza A virus (H1N1) | Kansas / Western Front |
| **HIV/AIDS Global Pandemic** | 1920–Present | Human Immunodeficiency Virus (HIV-1) | Sangha / Congo River Basin |
| **20th-Century Polio Epidemics** | 1905–1962 | Poliovirus (*Enterovirus C*) | Stockholm & Småland, Sweden |
| **COVID-19 Global Pandemic** | Dec 2019–2023 | SARS-CoV-2 (*Betacoronavirus*) | Wuhan, Hubei, China |

---

## Project Architecture & Performance

The application is engineered as a zero-build, single-file web application (`index.html`) for instant deployment on static hosts such as GitHub Pages:

- **Offscreen Static Map Buffer:** Base ocean, graticule, bathymetry shelf halos, and country borders are rasterized to an offscreen `<canvas>` only on viewport resize or zoom/pan events, enabling 60fps animation frames via a single `drawImage()` blit.
- **Responsive Desktop & Mobile Layout:** Adapts automatically between a split-pane desktop layout and a stacked touch-optimized mobile viewport (`≤ 820px`).

---

## Getting Started

### Local Preview

Because the map fetches `countries-110m.json` from the World Atlas CDN, open `index.html` directly in any modern browser or serve it locally:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/pathogen-archive.git
cd pathogen-archive

# Serve locally with Python
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

### Deploying to GitHub Pages

1. Push `index.html` and `README.md` to the `main` branch of your GitHub repository.
2. Navigate to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` / `/ (root)`, and click **Save**.

---

## Data Sources & Methodology

- **Genomic & Taxonomic Reference:** NCBI GenBank & Taxonomy Browser.
- **Palaeogenomics & Plague:** Spyrou et al., *Nature* (2022), *"The source of the Black Death in fourteenth-century central Eurasia"*; Benedictow, *The Black Death 1346–1353* (2004).
- **19th-Century Cholera & Tuberculosis:** John Snow, *On the Mode of Communication of Cholera* (1855); Robert Koch, *Berliner Klinische Wochenschrift* (1882).
- **20th- & 21st-Century Viral Pandemics:** Taubenberger & Morens, *Emerging Infectious Diseases* (2006); Worobey et al., *Science* (2014); CDC National Notifiable Diseases Surveillance System & WHO Global Health Observatory.

---

## Contributors

- **Data Science & Visualization:** Geospatial projection pipeline, arc-length route parameterization, collision-free label solver, and interactive time-series charts.
- **Biology & Epidemiological Research:** Pathogen taxonomy, reservoir and vector characterization, $R_0$/CFR parameter curation, and primary-source verification.

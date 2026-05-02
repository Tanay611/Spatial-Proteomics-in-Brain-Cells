# Spatial Proteomics in the High-Fat-Diet vs Control-Diet Mouse Brain

> Comparative immunofluorescence analysis of microglia and immune-cell responses in C57BL/6J mouse brain tissue using imaging-based spatial proteomics.

**Project:** Course-based research project (Group 5), MSc Medical Biotechnology · KTH Royal Institute of Technology · SciLifeLab, Stockholm
**Status:** In progress (Mar 2026 – present)
**Author:** Tanay Bavchikar

---

## Background

Obesity is an increasingly serious global health concern, linked to gut-microbiota dysbiosis, chronic intestinal inflammation, and metabolic syndrome — all promoted by a high-fat diet (HFD). Beyond these systemic effects, poor diet has harmful consequences for **brain health**: HFD has been associated with an increased risk of Alzheimer's disease, with proposed mechanisms including insulin resistance, oxidative stress, **neuroinflammation**, and disruption of blood–brain-barrier integrity.

**Microglia** — the resident immune cells of the central nervous system — play a central role in mediating diet-induced neuroinflammation. This project investigates whether and how an HFD alters microglial and immune-cell responses in the murine brain, using **imaging-based spatial proteomics**.

## Aim

> Use immunofluorescence staining, microscopy, and quantitative image analysis to compare microglia density, morphology, and spatial organisation between **high-fat-diet** and **control-diet** mouse brain tissue, and interpret the differences in light of recent neuroinflammation literature.

## Experimental design

- **Animal model:** Female C57BL/6J mice
- **Diet groups:**
  - **HFD** (D12492, 60 % kcal from fat) for 13 weeks
  - **Control diet** (D12450J, 10 % kcal from fat) for 13 weeks
- **Tissue collection:** Mice sacrificed at 18 weeks; brain tissue fresh-frozen and cryosectioned at 10 µm
- **Sample size:** 6 brain sections (3 HFD, 3 CD)
- All animal experiments conducted in accordance with Directive 2010/63/EU.

## Methods

### Wet lab
- Tissue fixation (4 % PFA), photobleaching, and **immunofluorescence staining** targeting protein markers of microglia and immune cells
- Mounting with DAPI; image acquisition by fluorescence microscopy
- See `protocols/IF_staining_protocol.md` for the full step-by-step protocol

### Image analysis pipeline
1. **QuPath** — manual region-of-interest annotation across all six TIFF samples
2. **Python (Jupyter)** pipeline (provided by mentor Iva, SciLifeLab):
   - Microglia segmentation and counting
   - Density-heatmap generation per region
   - Spatial cluster analysis
3. **Statistical comparison** of microglia density and spatial distribution between HFD and CD cohorts

### Tools
| Step | Tool |
|------|------|
| Image visualisation | ImageJ / Fiji |
| Annotation & cell detection | QuPath |
| Quantitative analysis | Python (NumPy, pandas, scikit-image, matplotlib) in Jupyter |

## Repository structure

```
.
├── data/                       # raw and processed images (gitignored, available on request)
│   ├── raw/                    # original TIFF samples (3 HFD, 3 CD)
│   └── annotations/            # QuPath project files
├── notebooks/
│   ├── 01_segmentation.ipynb   # microglia detection & counting
│   ├── 02_heatmaps.ipynb       # density-map generation
│   └── 03_clustering.ipynb     # spatial cluster analysis
├── results/
│   ├── figures/                # exported plots and heatmaps
│   └── tables/                 # per-sample counts and cluster summaries
├── protocols/
│   └── IF_staining_protocol.md
├── requirements.txt
└── README.md
```

## Quick start

```bash
# clone and enter the repo
git clone https://github.com/Tanay611/<repo-name>.git
cd <repo-name>

# create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# launch Jupyter and run the notebooks in order
jupyter lab
```

> **Note on data:** raw TIFFs and QuPath project files are not included in the public repository. They are stored locally and can be made available on reasonable request, subject to course and lab data-sharing policies.

## Outputs

- Per-sample microglia count tables (HFD vs CD)
- Density heatmaps overlaid on tissue images
- Spatial-cluster maps and cluster-level statistics
- Comparative figures and a written discussion of HFD-induced changes in microglial localisation

## References

1. **Method of the Year 2024: Spatial proteomics.** *Nat Methods* **21**, 2195–2196 (2024). [link](https://www.nature.com/articles/s41592-024-02565-3)
2. Hases L, Stepanauskaite L, Birgersson M, et al. **High-fat diet and estrogen modulate the gut microbiota in a sex-dependent manner in mice.** *Commun Biol* **6**, 20 (2023). [link](https://www.nature.com/articles/s42003-022-04406-5)
3. Lin L, Basu R, Chatterjee D, et al. **Disease-associated astrocytes and microglia markers are upregulated in mice fed high-fat diet.** *Sci Rep* **13**, 12919 (2023). [link](https://www.nature.com/articles/s41598-023-39890-0)
4. Kim JD, Yoon NA, Jin S, Diano S. **Microglial UCP2 mediates inflammation and obesity induced by high-fat feeding.** *Cell Metab* **30**, 952–962 (2019). [link](https://www.cell.com/cell-metabolism/fulltext/S1550-4131(19)30439-5)

## Acknowledgements

- **Mentor:** Iva (SciLifeLab) — author of the Python image-analysis pipeline used in this project
- **Course staff:** SciLifeLab / KTH Medical Biotechnology programme (Group 5, 2026)
- The same animal cohort was previously used to study sex-dependent gut-microbiota changes in Hases et al., *Commun Biol* 2023.

## Contact

**Tanay Bavchikar**
MSc Medical Biotechnology · KTH Royal Institute of Technology
[tanaybavchikar@gmail.com](mailto:tanaybavchikar@gmail.com) · [linkedin.com/in/tanay-bavchikar](https://www.linkedin.com/in/tanay-bavchikar/) · [github.com/Tanay611](https://github.com/Tanay611)

---

*This is an ongoing course-based research project; results, figures, and conclusions will be added as the analysis progresses.*

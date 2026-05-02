# Spatial Proteomics in the High-Fat-Diet vs Control-Diet Mouse Brain
### Microglia and immune-cell responses

> Multiplexed-immunofluorescence study of microglial activation, astrogliosis, and neurovascular markers in the brain of female C57BL/6J mice fed a high-fat versus control diet.

**Project:** Course-based research project (**Group 5**), MSc Medical Biotechnology · KTH Royal Institute of Technology · SciLifeLab, Stockholm
**Mentor:** Iva Sutevski (SciLifeLab)
**Status:** In progress (Mar 2026 – present); final report due May 2026
**Author:** Tanay Bavchikar

---

## Background

Diet is a major *modifiable* exposure influencing systemic and neurological health. A high-fat diet (HFD) drives obesity, metabolic syndrome, insulin resistance, and cardiovascular disease, and is increasingly linked to **brain pathology** — cognitive impairment, accelerated neurodegeneration, and elevated risk of Alzheimer's disease. The proposed mechanism runs through **oxidative stress → neuroinflammation → insulin resistance → blood–brain-barrier dysfunction → neuronal dysfunction → cognitive impairment**.

This project sits at the **neuroinflammation** node of that chain, focusing specifically on **microglia** — the resident immune cells of the central nervous system — and infiltrating immune cells.

## Aim

> Use multiplexed immunofluorescence and quantitative image analysis to ask whether 13 weeks of high-fat diet activates microglia and astrocytes in the murine brain, and to characterise *where* in the tissue this activation occurs through spatial cluster analysis.

## Experimental design

| | |
|---|---|
| **Animal model** | Female C57BL/6J mice |
| **HFD group** | 60 % kcal from fat (D12492), 13 weeks |
| **Control diet (ND)** | 10 % kcal from fat (D12450J), 13 weeks |
| **Cohort** | 20 mice (10 per condition); this experiment uses **n = 3 per condition** |
| **Tissue collection** | Sacrificed at 18 weeks; brains fresh-frozen, OCT-embedded |
| **Sectioning** | Cryotome, ~10 µm sections |
| **Slides** | 6 sections total — 3 HFD, 3 ND, organised on two slides |

All animal work conducted in accordance with Directive 2010/63/EU.

## Antibody panel

Six-channel multiplexed immunofluorescence panel covering microglia activation, astrocyte reactivity, neuronal context, oligodendrocyte lineage, BBB integrity, and a nuclear counterstain.

| Marker | Cell / Structure | Biological readout |
|--------|------------------|--------------------|
| **MHC-II** | Activated microglia & infiltrating immune cells | **Primary readout — microglial / immune activation** |
| **GFAP** | Astrocytes | Astrogliosis / reactive-astrocyte phenotype |
| **NeuN** | Neurons (nuclear) | Neuronal density and tissue context |
| **Olig2** | Oligodendrocyte-lineage cells | White-matter / myelination integrity |
| **CLDN5** | Endothelial tight junctions | Blood–brain-barrier integrity (shared readout with Group 6) |
| **DAPI** | All nuclei | Cell segmentation, focus, and normalisation |

**Note on marker choice:** the panel uses **MHC-II** rather than pan-microglial markers (IBA1, P2Y12, TMEM119), so the readout is biased toward **activated, antigen-presenting microglia** — the population most relevant to diet-induced neuroinflammation.

## Methods

### Indirect immunofluorescence (Lab Day 2, 17 Apr)
1. **Fixation** — 4 % PFA (15 min, fume hood); aldehyde crosslinks proteins to preserve cellular architecture
2. **Photobleaching** — LED + H₂O₂/EDTA/NaOH solution to reduce tissue autofluorescence
3. **Permeabilisation** — Triton X-100 (solvent + detergent), enabling antibody access to intracellular epitopes
4. **Blocking** — TNB buffer / serum / BSA, preventing non-specific Fc-receptor binding
5. **Primary antibody incubation** — overnight, 4 °C, in humidity chamber
6. **Secondary antibody incubation** — Alexa Fluor-conjugated anti-species IgGs (AF488 / AF555 / AF647), 1:800 dilution, 90 min RT
7. **Mounting** — Fluoroshield with DAPI; image acquisition by fluorescence microscopy

Primary antibodies were selected to come from **distinct host species** (compatible secondary pairings), and fluorophores were chosen to minimise spectral bleed-through across channels.

### Image analysis (Lab Days 3 & 4, 24 / 29 Apr)
- **Visualisation:** ImageJ / Fiji and QuPath
- **Annotation:** manual region-of-interest selection in QuPath across all six sections (3 HFD + 3 ND)
- **Quantification (Python / Jupyter, pipeline by mentor Iva Sutevski):**
  - Cell segmentation using DAPI + cytoplasmic markers
  - MHC-II⁺ and GFAP⁺ cell counting per region
  - Density-heatmap generation
  - **Spatial cluster analysis** to test whether immune-cell activation is regionally localised (e.g., near BBB, in white matter) or diffuse

### Tools
| Step | Tool |
|------|------|
| Image visualisation | ImageJ / Fiji |
| Annotation & cell detection | QuPath |
| Quantitative analysis | Python (NumPy, pandas, scikit-image, matplotlib) in Jupyter |

## Repository structure

```
.
├── data/                       # raw and processed images (gitignored)
│   ├── raw/                    # original TIFF samples (3 HFD, 3 ND)
│   └── annotations/            # QuPath project files
├── notebooks/
│   ├── 01_segmentation.ipynb   # DAPI + marker segmentation, MHC-II / GFAP cell counting
│   ├── 02_heatmaps.ipynb       # density-map generation per channel
│   └── 03_clustering.ipynb     # spatial cluster analysis (HFD vs ND)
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
git clone https://github.com/Tanay611/<repo-name>.git
cd <repo-name>

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter lab
```

> **Data availability:** raw TIFFs and QuPath project files are not included in the public repository. They are stored locally and can be made available on reasonable request, subject to course and lab data-sharing policies.

## Outputs

- Per-sample MHC-II⁺ and GFAP⁺ cell-count tables (HFD vs ND)
- Channel-specific density heatmaps overlaid on tissue images
- Spatial-cluster maps and cluster-level summary statistics
- Comparative figures and a written discussion of HFD-induced changes in microglial and astrocyte activation

## Concepts at a glance

- **Spatial proteomics** asks not just *whether* a protein is expressed, but *where* in the tissue and in *which cells* — by combining antibody-based protein detection with imaging.
- **Multiplexed IF** scales conventional immunofluorescence (limited to ~3 channels) to dozens of markers via cyclic stain–image–elute rounds. This project uses 6-channel conventional IF as the foundation.
- **Resolution** in fluorescence microscopy is governed by the Abbe limit (`d ≈ λ/2NA`); higher numerical-aperture objectives and shorter wavelengths give better spatial detail.
- **Bleed-through** between fluorophore channels is the main technical pitfall; fluorophores in the panel must have well-separated excitation and emission spectra.
- **Microglial activation** is reflected by morphological change (ramified → amoeboid) and upregulation of MHC-II, alongside altered cytokine and reactive-oxygen-species output. The activated population co-occurs with reactive astrocytes (GFAP↑) in neuroinflammation.

## References

1. **Method of the Year 2024: Spatial proteomics.** *Nat Methods* **21**, 2195–2196 (2024). [link](https://www.nature.com/articles/s41592-024-02565-3)
2. Hases L, Stepanauskaite L, Birgersson M, et al. **High-fat diet and estrogen modulate the gut microbiota in a sex-dependent manner in mice.** *Commun Biol* **6**, 20 (2023). [link](https://www.nature.com/articles/s42003-022-04406-5)
3. Lin L, Basu R, Chatterjee D, et al. **Disease-associated astrocytes and microglia markers are upregulated in mice fed high-fat diet.** *Sci Rep* **13**, 12919 (2023). [link](https://www.nature.com/articles/s41598-023-39890-0)
4. Kim JD, Yoon NA, Jin S, Diano S. **Microglial UCP2 mediates inflammation and obesity induced by high-fat feeding.** *Cell Metab* **30**, 952–962 (2019). [link](https://www.cell.com/cell-metabolism/fulltext/S1550-4131(19)30439-5)

## Acknowledgements

- **Mentor:** Iva Sutevski (SciLifeLab) — author of the Python image-analysis pipeline used in this project
- **Course staff:** SciLifeLab / KTH Medical Biotechnology programme (Group 5, 2026)
- The animal cohort overlaps with the one used in Hases et al., *Commun Biol* 2023.

## Contact

**Tanay Bavchikar**
MSc Medical Biotechnology · KTH Royal Institute of Technology
[tanaybavchikar@gmail.com](mailto:tanaybavchikar@gmail.com) · [linkedin.com/in/tanay-bavchikar](https://www.linkedin.com/in/tanay-bavchikar/) · [github.com/Tanay611](https://github.com/Tanay611)

---

*This is an ongoing course-based research project; results, figures, and conclusions will be added as the analysis progresses.*

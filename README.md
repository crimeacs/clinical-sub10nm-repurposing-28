# 28 Unit-Verified Sub-10-nM Human Drug-Repurposing Leads Across Strategically Shelved Phase 2/3 Clinical Molecules

**Author:** Artemii Novoselov ([ORCID 0000-0002-4079-0807](https://orcid.org/0000-0002-4079-0807)) · **Contact:** [novoselov.artemii@gmail.com](mailto:novoselov.artemii@gmail.com)  
**2-Page Partnering Prospectus (PDF):** [`prospectus/clinical_sub10nm_repurposing_prospectus.pdf`](prospectus/clinical_sub10nm_repurposing_prospectus.pdf)  
**Machine-Readable Dossiers:** [`data/clinical_sub10nm_repurposing_28_partnering_dossier.tsv`](data/clinical_sub10nm_repurposing_28_partnering_dossier.tsv) · [`data/clinical_sub10nm_repurposing_28_partnering_dossier.json`](data/clinical_sub10nm_repurposing_28_partnering_dossier.json)

---

## Executive Summary

Clinical-stage small molecules discontinued in Phase 2 or Phase 3 solely for **strategic, commercial, or portfolio-realignment reasons**—after clearing Phase 1 human safety, GMP manufacturing, and multi-hundred-patient clinical dosing—represent the highest-leverage assets in translational medicine. However, two systemic defects in public chemogenomic archives obscure many of the strongest candidates:
1. **Uncurated mechanism omissions:** Sub-10-nM human target bioactivities present in primary ChEMBL `activities` tables are absent from curated `drug_mechanism` tables (`12 / 28 = 42.9%` of leads in this census), rendering them invisible to target-based platforms such as Open Targets and the Broad Drug Repurposing Hub (reported in [Open Targets Issue #4802](https://github.com/opentargets/issues/issues/4802)).
2. **1,000x (`uM <-> nM`) unit-transcription errors:** Assay unit inversions in ChEMBL (`38` whole-assay inversions, `433` cross-document outliers, and `255` same-document contradictions audited across all `24,527,044` ChEMBL 37 bioactivities via [`fastscan`](https://github.com/crimeacs/fastscan); see [Gist e17e547](https://gist.github.com/crimeacs/e17e547794ed0061c15c299438a31b80)) either fabricate false nanomolar hits or bury genuine picomolar clinical leads under false micromolar values.

Cross-joining **ChEMBL 37** (`24.53M` bioactivities), **ClinicalTrials.gov API v2** (verbatim non-safety `whyStopped` disclosures across `8,280` enrolled human trial subjects), **OpenFDA**, and **Open Targets Platform v4** human genetics isolates **28 unit-clean sub-10-nM wild-type human single-protein leads (`0.034–10.0 nM`, `pChEMBL 8.00–10.47`) across 15 Phase 2/3 clinical molecules and 27 human targets**:

| Metric | Verified Value |
| :--- | :--- |
| **Clinical Molecules & Leads** | **15 Phase 2/3 molecules** across **28 human target leads** (`27` distinct wild-type human proteins) |
| **Actionable Shelved Assets vs. Validation Controls** | **12 unapproved shelved/portfolio-halted molecules (`24` leads)** + **3 clinical validation positive controls (`4` leads)** |
| **Halted Clinical Trial Subject Safety Footprint** | **8,280 enrolled subjects** across the 15 reference non-safety-halted Phase 2/3 NCT trials (`0` toxicity halts) |
| **Hidden Mechanisms Omitted from ChEMBL 37 `/mechanism`** | **12 / 28 (`42.9%`)** (including `0` curated mechanism rows at all for **CC-90001** and **Atrasentan**) |
| **24.53M ChEMBL 37 `1,000x` Unit-Audit Status** | **28 / 28 (`100%`) verified unit-clean** (plus unit-bug rescue of **Serlopitant** `0.06 nM` vs erroneous `2.4 uM` entry) |
| **Human Genetic / Somatic Target Support (Open Targets v4)** | **17 / 28 (`60.7%`) score >= 0.725** · **14 / 28 (`50.0%`) score >= 0.80** (up to `0.983`) |

---

## Built-In Clinical Proof-of-Concept (3 Positive Controls Recovered Blindly)

Our blind selection pipeline independently surfaced three clinical molecules whose subsequent translational outcomes validate the exact repurposing filter:
1. **Atrasentan (`CHEMBL9194`, `EDNRA` `IC50 = 0.034 nM`, Open Targets genetics `0.926`):** Halted by AbbVie in Phase 3 (`NCT01858532`, `n = 5,107`) for *"Strategic considerations"* and still has **zero** rows in ChEMBL 37 `/mechanism`. In-licensed by Chinook/Novartis and **FDA-approved in April 2025 (*Vanrafia*)** for IgA nephropathy; next expansion thesis: FSGS & Alport nephropathy.
2. **Ecopipam (`CHEMBL298406`, `DRD1` `0.90 nM` / `DRD5` `2.0 nM`):** Halted in Phase 3 Lesch-Nyhan (`NCT01751802`) for *"commercial reasons"*; repurposed by Emalex Biosciences to positive Phase 3 efficacy in Tourette syndrome (`2026` FDA NDA review).
3. **Enobosarm (`CHEMBL1738889`, `AR` `Ki = 0.55 nM`, Open Targets genetics `0.983`):** Halted in Phase 3 breast cancer (`NCT05065411`) for *"Business decision"*; now advancing in Phase 2b (`PLATEAU`) for GLP-1-associated sarcopenia / lean muscle preservation.

---

## Six Priority Shelved-Asset Partnering Archetypes

1. **Uncurated Oral JNK1 Antifibrotic — `CC-90001` (`CHEMBL4847106`, Celgene/BMS, Phase 2 `n = 138`):** Halted post-acquisition (`NCT03142191`) for *"Business objectives have changed."* Potent human `MAPK8/JNK1` inhibitor (`IC50 = 8.4 nM`) with **zero ChEMBL 37 `/mechanism` rows**. Ready-made oral antifibrotic for MASH F2–F3 liver fibrosis and progressive interstitial lung disease.
2. **Ultra-Selective JAK2 Hematologic Lead — `BMS-911543` (`CHEMBL3545215`, BMS, Phase 1/2 `n = 98`):** Portfolio-halted (`NCT01236352`) functional JAK2 inhibitor (`Kd = 0.48 nM`, `>350x` selective over JAK1/JAK3; Open Targets genetic score `0.846`) for JAK1-sparing therapy in `JAK2-V617F` polycythemia vera and myelofibrosis.
3. **Unit-Audit-Rescued Picomolar NK1 Antagonist — `Serlopitant` (`CHEMBL447955`, Vyne/Menlo, Phase 3):** Oral `TACR1/NK1` antagonist (`IC50 = 0.060 nM`). Our 24.53M ChEMBL unit audit proved that a conflicting `2.4 uM` record (`CHEMBL4208108`) was a `1,000x` `nM -> uM` unit error, confirming `>1,000x` selectivity over NK2/NK3 for refractory chronic cough, PBC cholestatic pruritus, and neurogenic vasomotor hot flashes.
4. **Neuro-Axonal & Epigenetic Dual HDAC6/HDAC3 — `Ricolinostat` (`CHEMBL2364628`, Celgene/BMS, Phase 2 `n = 103`):** Halted for *"Change in business priorities"* (`NCT01997840`). Combines `1.0 nM` `HDAC6` (`0.725` genetic score) with **uncurated `1.43 nM` `HDAC3`**—enabling platelet-sparing trials in Charcot-Marie-Tooth `CMT2A` neuropathy, CIPN, HFpEF, and Friedreich ataxia *FXN* gene reactivation.
5. **Cardiorenal & Peripheral Microvascular GPCR Blockade — `Derenofylline` (`ADORA1` `1.0 nM`, OT `0.851`) & `Temanogrel` (`HTR2A` `4.9 nM`):** Non-xanthine renal afferent vasodilator Derenofylline (`NCT00744341`, `n = 46`) for hepatorenal syndrome and loop-diuretic-resistant cardiorenal congestion; peripherally restricted (non-CNS) 5-HT2A inverse agonist Temanogrel (`NCT04848220`, Arena/Pfizer) for Raynaud digital ulcers and preeclampsia.
6. **Hidden Sub-10-nM Kinase Polypharmacology — `BMS-754807` & `Masitinib`:** Beyond `IGF1R` (`0.96 nM`, oral thyroid eye disease candidate), `BMS-754807` carries **5 uncurated sub-10-nM human targets**: `NTRK2/TrkB` (`4.0 nM`), `MET` (`5.6 nM`, OT `0.920`), `NTRK1/TrkA` (`7.0 nM`, OT `0.941`), `AURKA` (`9.0 nM`), and `PLK4` (`10.0 nM`, `17q23 TRIM37` synthetic lethality). Similarly, `Masitinib` carries **4 uncurated sub-10-nM targets**: `ABL1` (`2.1 nM`), `SLC25A6` (`6.0 nM`), `CSF1R` (`7.6 nM`, OT `0.931`, microglial progressive MS/ALS), and `DDR1` (`8.7 nM`, Alport kidney fibrosis).

---

## Complete 28-Lead Master Partnering Schedule

| # | Molecule | Sponsor | Halted NCT (`n`) | Verbatim Non-Safety Halt | Human Target | Potency | ChEMBL MoA | OT Genetics | Recommended Repurposing Indication / Partnering Thesis |
|---:|:---|:---|:---|:---|:---|---:|:---:|---:|:---|
| 1 | [ATRASENTAN](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL9194/) (Ph3) | AbbVie | [NCT01858532](https://clinicaltrials.gov/study/NCT01858532) (n=5,107) | Strategic considerations | **EDNRA** (`CHEMBL252`) | 0.034 nM (IC50) | **Omitted** | **0.926** | `[Control]` Focal segmental glomerulosclerosis (FSGS) & Alport nephropathy |
| 2 | [SERLOPITANT](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL447955/) (Ph3) | Vyne Therapeutics Inc. | [NCT02975271](https://clinicaltrials.gov/study/NCT02975271) (n=1) | Business Reasons | **TACR1** (`CHEMBL249`) | 0.060 nM (IC50) | Curated | — | Chronic refractory cough, cholestatic pruritus (PBC), & neurogenic vasomotor hot flashes |
| 3 | [PRELADENANT](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL240624/) (Ph3) | Merck Sharp & Dohme LLC | [NCT01155479](https://clinicaltrials.gov/study/NCT01155479) (n=1,022) | Termininated for business reasons | **ADORA2A** (`CHEMBL251`) | 0.32 nM (Kd) | Curated | — | Adenosine-high renal cell carcinoma / NSCLC PD-1 rescue & radiation fibrosis |
| 4 | [BMS-911543](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL3545215/) (Ph2) | Bristol-Myers Squibb | [NCT01236352](https://clinicaltrials.gov/study/NCT01236352) (n=98) | Due to portfolio/business decisions by the sponsor | **JAK2** (`CHEMBL2971`) | 0.48 nM (Kd) | Curated | **0.846** | JAK2-V617F polycythemia vera & post-MPN myelofibrosis (>350x JAK2-selective over JAK1/3) |
| 5 | [APADENOSON](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1950649/) (Ph3) | Forest Laboratories | [NCT00380198](https://clinicaltrials.gov/study/NCT00380198) (n=1,500) | Business decision to end program | **ADORA2A** (`CHEMBL251`) | 0.50 nM (Ki) | Curated | — | Transient blood-brain barrier opening for CNS biologics & sickle-cell iNKT vaso-occlusive crisis |
| 6 | [ENOBOSARM](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1738889/) (Ph3) | Veru Inc. | [NCT05065411](https://clinicaltrials.gov/study/NCT05065411) (n=5) | Business decision | **AR** (`CHEMBL1871`) | 0.55 nM (Ki) | Curated | **0.983** | `[Control]` GLP-1 receptor agonist sarcopenia / lean muscle preservation in older obese adults |
| 7 | [ECOPIPAM](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL298406/) (Ph3) | Emalex Biosciences Inc. | [NCT01751802](https://clinicaltrials.gov/study/NCT01751802) (n=9) | Study terminated for commercial reasons | **DRD1** (`CHEMBL2056`) | 0.90 nM (Ki) | Curated | 0.231 | `[Control]` Pediatric/adult Tourette syndrome & childhood-onset fluency disorder |
| 8 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **IGF1R** (`CHEMBL1957`) | 0.96 nM (Kd) | Curated | **0.881** | Thyroid eye disease (oral teprotumumab alternative) & Ewing sarcoma |
| 9 | [DERENOFYLLINE](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL592435/) (Ph2) | Solvay Pharmaceuticals | [NCT00744341](https://clinicaltrials.gov/study/NCT00744341) (n=46) | This study was stopped 29OCT2009 due to strategic drug development considerations | **ADORA1** (`CHEMBL226`) | 1.0 nM (Ki) | Curated | **0.851** | Hepatorenal syndrome & loop-diuretic-resistant cardiorenal congestion (renal afferent vasodilation) |
| 10 | [RICOLINOSTAT](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL2364628/) (Ph2) | Celgene | [NCT01997840](https://clinicaltrials.gov/study/NCT01997840) (n=103) | Change in business priorities. | **HDAC6** (`CHEMBL1865`) | 1.0 nM (Ki) | Curated | 0.725 | Charcot-Marie-Tooth CMT2A axonal neuropathy, CIPN, & HFpEF myocardial stiffness |
| 11 | [RICOLINOSTAT](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL2364628/) (Ph2) | Celgene | [NCT01997840](https://clinicaltrials.gov/study/NCT01997840) (n=103) | Change in business priorities. | **HDAC3** (`CHEMBL1829`) | 1.43 nM (IC50) | **Omitted** | — | Friedreich ataxia FXN epigenetic reactivation & beta-cell autoimmune preservation |
| 12 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **INSR** (`CHEMBL1981`) | 1.7 nM (IC50) | Curated | **0.933** | IGF2-driven adrenocortical carcinoma & non-islet-cell tumor hypoglycemia |
| 13 | [ECOPIPAM](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL298406/) (Ph3) | Emalex Biosciences Inc. | [NCT01751802](https://clinicaltrials.gov/study/NCT01751802) (n=9) | Study terminated for commercial reasons | **DRD5** (`CHEMBL1850`) | 2.0 nM (Ki) | Curated | 0.732 | `[Control]` D1/D5-mediated neuropsychiatric movement & impulse disorders |
| 14 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **ABL1** (`CHEMBL1862`) | 2.1 nM (Kd) | **Omitted** | **0.863** | ABL1/PDGFR-driven systemic mastocytosis & chronic eosinophilic leukemia |
| 15 | [EPACADOSTAT](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL3545369/) (Ph3) | Incyte Corporation | [NCT03347123](https://clinicaltrials.gov/study/NCT03347123) (n=11) | A business decision made by Incyte after analysis of data from a sister study. | **IDO1** (`CHEMBL4685`) | 3.4 nM (IC50) | Curated | 0.401 | Acute pancreatitis multiorgan failure & neurotoxic quinolinic-acid kynurenine encephalopathy |
| 16 | [VACTOSERTIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL3260567/) (Ph2) | MedPacto, Inc. | [NCT04515979](https://clinicaltrials.gov/study/NCT04515979) (n=11) | This is because Medpacto decided to modify its development strategy as the business and development environment changed. | **TGFBR1** (`CHEMBL4439`) | 3.7 nM (IC50) | Curated | **0.944** | Osteogenesis imperfecta bone-remodeling defect, myelofibrosis, & systemic sclerosis |
| 17 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **NTRK2** (`CHEMBL4898`) | 4.0 nM (IC50) | **Omitted** | **0.827** | NTRK2 (TrkB) fusion pediatric gliomas & BDNF-TrkB chemotherapy resistance |
| 18 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **KIT** (`CHEMBL1936`) | 4.7 nM (Kd) | Curated | **0.916** | Severe indolent systemic mastocytosis & mast-cell-driven severe asthma |
| 19 | [TEMANOGREL](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1084617/) (Ph2) | Pfizer | [NCT04848220](https://clinicaltrials.gov/study/NCT04848220) (n=29) | Business decision | **HTR2A** (`CHEMBL224`) | 4.9 nM (Ki) | Curated | 0.547 | Peripherally restricted (non-CNS) 5-HT2A blockade for Raynaud digital ulcers & preeclampsia |
| 20 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **MET** (`CHEMBL3717`) | 5.6 nM (IC50) | **Omitted** | **0.920** | MET-amplified EGFR-TKI-resistant NSCLC (dual IGF1R + MET bypass blockade) |
| 21 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **SLC25A6** (`CHEMBL4105854`) | 6.0 nM (Kd) | **Omitted** | — | Mitochondrial permeability transition pore modulation via SLC25A6/ANT3 |
| 22 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **NTRK1** (`CHEMBL2815`) | 7.0 nM (IC50) | **Omitted** | **0.941** | NTRK1 (TrkA) fusion solid tumors & NGF-TrkA bone cancer pain |
| 23 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **CSF1R** (`CHEMBL1844`) | 7.6 nM (Kd) | **Omitted** | **0.931** | CSF1R-microglia-driven progressive multiple sclerosis & ALS neuroinflammation |
| 24 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **PDGFRB** (`CHEMBL1913`) | 8.4 nM (Kd) | Curated | **0.875** | PDGFRB-driven pulmonary arterial hypertension & myeloproliferative neoplasm |
| 25 | [CC-90001](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL4847106/) (Ph2) | Celgene | [NCT03142191](https://clinicaltrials.gov/study/NCT03142191) (n=138) | Business objectives have changed. | **MAPK8** (`CHEMBL2276`) | 8.4 nM (IC50) | **Omitted** | 0.443 | MASH F2-F3 liver fibrosis & progressive interstitial lung disease (oral JNK1-selective) |
| 26 | [MASITINIB](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL1908391/) (Ph3) | AB Science | [NCT02605044](https://clinicaltrials.gov/study/NCT02605044) (n=123) | Sponsor decision based on portfolio prioritization | **DDR1** (`CHEMBL5319`) | 8.7 nM (Kd) | **Omitted** | 0.263 | DDR1 collagen-receptor-driven Alport syndrome, lupus nephritis, & chronic kidney fibrosis |
| 27 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **AURKA** (`CHEMBL4722`) | 9.0 nM (IC50) | **Omitted** | 0.426 | RB1-null small-cell lung cancer & MYCN-amplified neuroblastoma (AURKA synthetic lethality) |
| 28 | [BMS-754807](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL575448/) (Ph2) | Bristol-Myers Squibb | [NCT01225172](https://clinicaltrials.gov/study/NCT01225172) (n=77) | Business objectives have changed. | **PLK4** (`CHEMBL3788`) | 10.0 nM (Kd) | **Omitted** | 0.775 | 17q23 TRIM37-amplified triple-negative breast cancer (PLK4 centriole synthetic lethality) |

---

## Repository Structure

```text
clinical-sub10nm-repurposing-28/
├── README.md
├── LICENSE                                                      # CC-BY-4.0 (data/prospectus) & MIT (code)
├── data/
│   ├── clinical_sub10nm_repurposing_28_partnering_dossier.tsv   # 28-row complete TSV with SMILES, Ensembl, Assay/Doc IDs
│   └── clinical_sub10nm_repurposing_28_partnering_dossier.json  # 28-record structured JSON dossier
├── prospectus/
│   ├── clinical_sub10nm_repurposing_prospectus.pdf              # Strict 2-page Partnering Prospectus PDF
│   └── clinical_sub10nm_repurposing_prospectus.tex              # LaTeX source (compiles via Tectonic)
└── scripts/
    ├── enrich_28_leads.py                                       # Live ClinicalTrials.gov v2 + Open Targets v4 + 24.5M unit check
    └── render_prospectus_pdf.py                                 # Reproducible 2-page PDF compiler
```

## Partnering & Citation

We welcome academic collaborations, nonprofit clinical-trial nominations (e.g., Every Cure / ARPA-H MATRIX, disease foundations), database integration (Broad Drug Repurposing Hub, ChEMBL, Open Targets), and biopharma out-licensing / NewCo inquiries at **[novoselov.artemii@gmail.com](mailto:novoselov.artemii@gmail.com)**.

```bibtex
@misc{novoselov2026repurposing28,
  author       = {Novoselov, Artemii},
  title        = {28 Unit-Verified Sub-10-nM Human Drug-Repurposing Leads Across Strategically Shelved Phase 2/3 Clinical Molecules},
  year         = {2026},
  howpublished = {\url{https://github.com/crimeacs/clinical-sub10nm-repurposing-28}},
  note         = {ORCID: 0000-0002-4079-0807}
}
```

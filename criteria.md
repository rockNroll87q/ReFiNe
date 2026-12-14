---
layout: page
title: ReFiNe
permalink: /criteria/
---

<link rel="stylesheet" href="{{ '/assets/css/replication-targets.css' | relative_url }}">


# Eligibility criteria
 
Original findings eligible for replication in ReFiNe are identified through a systematic literature search and screened against predefined eligibility criteria. Eligible findings are listed on the ReFiNe Hub together with the dataset characteristics needed to replicate them. Eligible findings that the search missed can be submitted on the Hub and are added after verification by the central team.
 
## Scientific scope
 
ReFiNe covers structural and functional MRI findings related to psychiatric and neurological conditions, in clinical and non-clinical populations.
 
ReFiNe replicates individual published findings, one key finding per paper. These can concern any aspect of a disorder, such as symptoms, illness course, treatment response or risk factors, and are not limited to differences between patients and controls (see "Phenotype" below). ReFiNe therefore differs from large-scale mega- and meta-analyses that estimate case-control differences across disorders: it asks whether specific findings reported in the literature hold up in independent data.
 
## Eligibility of original findings
 
An original finding is eligible if it meets all of the following criteria:
 
1. **Phenotype:** an association between a brain measure and a variable related to a psychiatric or neurological condition. This includes, but is not restricted to, diagnosis (case-control comparisons), comorbidity, symptoms, illness course, clinical subtypes, treatment, and genetic, biological or environmental risk and protective factors (e.g., polygenic risk, inflammatory markers, childhood maltreatment).
2. **Population:** human participants from clinical or non-clinical populations (or mixed), of any age from childhood to old age. Studies using neonatal- or infant-specific MRI methods are excluded.
3. **Image acquisition:** MRI acquired at a field strength of at least 3 T, with voxel dimensions of at most 1.5 mm for structural and at most 4 mm (including slice gap) for functional MRI.
4. **Imaging modality and type of finding:** a structural or functional MRI finding of one of two types:
    - *Map-based:* an effect within a voxel- or vertex-wise statistical map (e.g., voxel-based morphometry, cortical thickness or surface area, task-based or resting-state activation, seed-based connectivity), reported with peak coordinates in standard space and an anatomical label.
    - *Region-based:* an effect on a single aggregated brain measure (e.g., regional volume or thickness, mean activation in an atlas parcel or spherical region of interest, connectivity between two regions), with each region reported by atlas and label or by centre coordinates and radius.
5. **Excluded measures:** diffusion MRI and data-driven or multivariate measures (e.g., independent component analysis, network- or graph-level measures, machine learning).
6. **Statistics:** a univariate analysis within the general linear model framework (cross-sectional or longitudinal), reported as significant at the authors' own threshold. The replication tests the finding as one directed contrast with one degree of freedom (e.g., a one-sided t contrast) in a single model, applied directly to the imaging data. The original test does not need to be directed, as long as the paper shows the direction of the effect:
    - *Eligible:* main effects, interaction terms with one degree of freedom, post-hoc tests and simple effects.
    - *Eligible:* two-sided or omnibus tests (e.g., an F test across three groups), if the paper reports which direction the effect goes (e.g., patients &lt; controls). The replication then tests this directed contrast.
    - *Eligible:* tests in a region of interest, including follow-up tests in a region that the original study identified in its own data (e.g., correlating the mean volume of a significant cluster with symptom scores). In the replication, the region is fixed before the replication data are analysed, for example from an atlas, the original coordinates or the original cluster, so that the replication test is independent of its own results (to avoid circularity).
    - *Not eligible:* effects without a reported direction, mediation (indirect effects) and conjunction analyses (findings defined by the overlap of several contrasts, e.g., a region where an effect is significant both in patients and in their unaffected relatives). A single path of a mediation model is eligible if it was tested and reported as a separate effect.
7. **Publication:** primary research published in English in a peer-reviewed journal, with no restriction on publication year.
 
One key finding per paper is replicated. The replication team selects it, and its spatial target is defined by the rules of the ReFiNe replication protocol.
 
## Requirements for a replication
 
Before preregistration, the replication team checks that a direct replication is possible with its dataset:
 
- a comparable population and a predictor that measures the same construct;
- the key covariates of the original model, i.e., those essential to the original finding; covariates from the original study can be dropped if the preregistration of the replication explains why this does not compromise the validity of the replication test;
- the same imaging modality and type of brain measure;
- a comparable study design (e.g., cross-sectional or longitudinal);
- a replication sample at least as large as the original sample, overall and per group;
- no participants from the original study (samples from the same cohort are allowed if individuals do not overlap);
- the target association has not already been tested in the replication dataset with the same methods (similar earlier analyses are declared in the preregistration).
 
Eligibility and these requirements are verified during central quality control of the preregistration.

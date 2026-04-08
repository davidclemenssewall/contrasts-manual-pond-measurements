# CONTRASTS 2025 Unified Manual Pond Measurements Dataset

Welcome to the unified manual pond measurements dataset from the 2026 CONTRASTS expedition in the Arctic. This dataset contains (or, will contain) all targeted, in-situ baseline pond measurements that were made on CONTRASTS. It does not contain the long transects nor pond parameters derived from airborn retrievals. The purposes of this dataset are to simplify contextualizing our science, enable discovery of other relevant measurements (e.g., test data for aerial retrievals), and facilitate knowledge transfer---especially to future researchers who were not onboard. Accordingly, the goal is that a future researcher could use the dataset with confidence that all of the available manual pond measurements are included and not have to guess which ponds refered to in different publications are actually the same.

## Consistent pond names
All ponds are named "RX_[descriptiveName]Pond". Where descriptive name is a descriptive name of a pond in camel case. For example: "R1_eastDeformedPond". The pond_floe_maps directory contains maps in which the names that we agreed on for all ponds are in black text with yellow highlighting. If you made measurements in a pond that has not received a consistent name yet, please update the maps and/or open an issue so that we can get your pond named. We plan to archive maps with the consistent pond names with the unified datasets below. 

## Contents of this archive
- contrasts_unified_manual_meltpond_measurements.csv: A csv file containing in-situ baseline pond measurements. Baseline measurements include:
  - pond depth
  - pond lid (prescence and thickness if measured)
  - draft (depth of the lowermost ice beneath the sea level)
  - freeboard (height of the top of the pond, including lid, above the ocean surface)
  - ice thickness (including and excluding void spaces, see dataset)
  - pond salinity (bulk value, not profile)
  - pond temperature (bulk value, not profile)
- pond_floe_maps: A directory containing a powerpoint file from each visit to each ice floe on which each named pond is marked in black text with yellow highlighting.
- README.md: This readme file, containing instructions for contributing and details that will be included in the data archive.

## Guidelines
- More data is better. Even if you only have a single measurement from a pond it is worth adding since you never know who might need such a measurement.
- 'NA' means that the relevant quantity does not exist (e.g., pond lid thickness when there was no lid). 'NM' means that the quantity was not measured. Most missing data should be 'NM'.
- In the *_instrument columns, please list the instrument used for the measurement by using the 'Short name' from https://registry.o2a-data.de/items. Note that there are generic instruments there for rulers and ice thickness gauges.
- Please check if there is already a row for a given region,date,pond before adding a new one (e.g., say you are adding salinity data to a pond someone else measured ice thickness in). If you find that you have measured a different value of a parameter (e.g., depth) at the same location as someone else, please contact them and me to sort out a best estimate (I don't plan to have a say in how the best estimate is chosen, but I would like to get an idea of how often this overlap is happening in case we should reconsider how we handle this).

## To Do's
Feel free to use this section to document any outstanding items

David's:
- R1a transect ponds from YSI & ablation stakes (all transect items wait until transect names are settled)
- R1b transect/YSI ponds
- R1c transect/YSI ponds
- Add salinities from fishing pond (aka ocean city drain hole) to R3
- Add ponds at stakes

## Items for dataset archiving
This section contains items that need to be included when we archive the dataset.

### Author list
Anyone who contributed to collecting and/or processing these measurements:

| Name | Email | ORCiD | Institution |
| ----------- | ----------- | ----------- | ----------- |
| David Clemens-Sewall | David.Clemens-Sewall@colorado.edu | 0000-0003-2496-5256 | University of Colorado at Boulder & Woods Hole Oceanographic Institution |
| Enter | your | info | here |

### Usage notes
Any helpful notes for future users of these data:
- For R3_sslPond, the ‘B’ holes were made on the transect and the ‘A’ holes were ~1 m to the South on visit a (i.e., closer to the lead edge, the floe rotated on subsequent visits) and are where the ASD operator stood. The optics measurements were ~1 m South (on visit a) of the A holes and the hyperspectral images and ARIEL measurements were made ~1m North (on visit a) of the B holes.

### Acknowledgements
- These data were produced as part of the international Polarstern CONTRASTS expedition (also named PS149, ArcWatch-3). We thank all persons involved in the expedition of the research vessel Polarstern during CONTRASTS in 2026 (AWI_PS149_00).
- David Clemens-Sewall was supported by the National Science Foundation’s Arctic System Science program, award OPP-2138787.
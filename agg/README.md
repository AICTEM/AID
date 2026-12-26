# Africa Infrastructure Database: Aggregated Data

The aggregated data comprises analysis-ready datasets where all `raw` data was combined and aggregated over a hexagonal 96km2 (9.7km centroid spacing) ISEA3H discrete global grid - created using the [DGGRID C++ library](https://github.com/sahrk/DGGRID) accessed in R via the [dggridR package](https://github.com/r-barnes/dggridR) v3.1.0. These aggregated datasets only include the 160,499 cells with any Point of Interest (POI) feature. The entire grid comprising 315,565 cells is in the `grid` folder.     

The aggregation is described in Section 2.5 of the paper. In a nutshell, the length of lines is summed across cells, and POIs are counted in two ways, leading to two different versions of each dataset: 

* `COUNT`: Simple counts of POIs by harmonized category in each cell. 

* `QW`: Quartile-weighted counts consider the intensive margin of POIs by computing quartiles of the POI `value` (building area for POIs taken from OSM; this is done by `source` and `variable`). POIs are then counted with a weight according to their quartile (e.g., a large building or power plant can get a weight of up to 4 instead of 1 for a small version of the same feature). For further details, see the README for the `raw` data (under `ALL_points_harm_deduped.qs`). 

The folder includes four variants of the dataset, which each have these two versions. Each file is a list of two data tables, `DATA_COUNT` and `DATA_QW`, with the same rows (cells) and columns:

* `combined_harmonized_10km_hex.qs`: The baseline dataset contains a detailed disaggregation of infrastructure features.

* `combined_harmonized_10km_hex_spillovers.qs`: Has two variants of each variable: `*_self` is the same as before, but `*_neigh` is the inverse-distance weighted average of the values in first- and second-order neighboring cells (centroids up to 24.2km away) - as described in Section 2.5. See the README in the `grid` folder for a computational example. Thus, this dataset is suitable for analyses considering spatial dependence or spillovers. 

* `combined_harmonized_10km_hex_simplified.qs`: Simplified variant of the dataset with 26 instead of 47 POI categories - see Appendix Table A3 for a mapping to detailed categories - and also combining related POI and line features (e.g. in the power and communications categories, see Section 2.5). In total, there are 36 infrastructure categories in the simplified dataset. 

* `combined_harmonized_10km_hex_simplified_spillovers.qs`: The spillover variant of the simplified dataset - `*_neigh` variables are computed after aggregation to simplified categories, as described in Section 2.5.

The simplified dataset variants are used in the paper - the spillover variant is used for causal ML, and the standard variant for descriptive analysis in Section 3.

The columns of the datasets are, in order:

* Identifiers: `cell` (resolution 12 cell id, see `grid`), in the detailed variants also the ids of the cell at resolutions 11 to 8 (`cell_r11`-`cell_r8`), and `lon`, `lat`, `ISO3`.
* Outcomes: `IWI`, `RWI`, nightlights (`avg_rad`, `log_avg_rad`), `GDP_PPP`, `GDP_per_capita_PPP`, `HDI`, and logs of the GDP measures (see the README of the `raw` data). These are missing where a source has no data.
* POI counts by category (e.g. `education_essential` or, simplified, `education`).
* Line lengths in meters: in the detailed variants by road class and surface (e.g. `primary_paved_len`) and by line type (e.g. `river_len`, `railway_len`, `power_len`); in the simplified variants `roads_paved`, `roads_unpaved`, and `*_len` columns, with power and telecom lines merged into the `power` and `communications` categories.
* Internet speed indicators built from `internet_speed_2022_JRC_OOKLA.qs` (see the `raw` README): `gmean_kbps_fixed` and `gmean_kbps_mobile` (at the end of the detailed variants), and `internet_speed` (among the POI categories of the simplified variants).
* Population and travel time to cities and ports (see `population_and_accessibility_4km_hex.qs` in the `raw` README); the detailed variants have all of these, the simplified ones a subset.

In the spillover variants, all columns except the identifiers come with a `_self` and a `_neigh` version.

In addition to these datasets, `MissForest_imputed_wealth_GDP_10km_hex.qs` provides imputed versions of the outcome measures `IWI`, `RWI`, `GDP_PPP`, `GDP_per_capita_PPP`, `HDI` and the logs of the GDP measures, for all 160,499 cells. Nightlights (`avg_rad`) are not imputed: the source is complete, but only includes points with non-zero lights, so missing values mean zero lights. Values are imputed using the `combined_harmonized_10km_hex_spillovers.qs` QW dataset (for maximum predictive performance) and the [MissForest](https://doi.org/10.1093%2Fbioinformatics%2Fbtr597) algorithm implemented in the [missRanger](https://CRAN.R-project.org/package=missRanger) R package. The Out-of-Bag R-squared is above 0.95 for all outcomes and above 0.97 for the IWI. Imputed outcomes are not used in the paper but may be convenient - especially the imputed IWI - for other analyses. 



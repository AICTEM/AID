# Africa Infrastructure Database

The Africa Infrastructure Database (AID) is a rich geospatial database of identified infrastructure assets and Points of Interest (POIs)^[E.g. schools, hospitals, shops, businesses, factories, special economic zones, institutions, public services, etc.] in Africa, comprising in total 15.1 million POIs and 4.4 million km of network infrastructure, alongside high-resolution data on economic outcomes, population, and accessibility. POIs are classified into 47 detailed categories, whereas network infrastructure comes in 9 significant categories.^[Paved road, unpaved road, waterway, power, railway, aeroway, pipeline, telecom, ferry. Since power and telecom are also represented by POIs (e.g., generators, cell towers) this yields 54 unique categories.] The database does NOT include unidentified/untagged buildings or building geometries. Tagged buildings in Open Street Map (e.g., school building) are reduced to POIs by computing the building centroid and adding the building area as a variable. 

The database is provided in raw (geospatial point and vector data) and aggregated (96km2 hexagonal discrete global grid, along with wealth/activity, population, and accessibility indicators) form. Its construction and aggregation are described in the paper and appendix. 

Please cite the paper when using the database: 

Krantz, S. (2024).  *Mapping Africa’s Infrastructure Potential with Geospatial Big Data and Causal ML*. Kiel Working Paper 2276. Available at https://www.ifw-kiel.de/publications/mapping-africas-infrastructure-potential-with-geospatial-big-data-and-causal-ml-31834/

*Note* that the AID is compiled from multiple open sources. It would be appropriate to also cite original sources of key data utilized. 

## Folder Structure

* The `raw` folder provides disaggregated data with individual features (POIs and lines), which are harmonized, classified, and deduplicated, as well as high-resolution data on economic outcomes, population, and accessibility. See the corresponding README for further details. 

* The `agg` folder contains the database aggregated to a 96km2 (9.7km diameter) discrete global grid. This includes a version with detailed categories (54+) and a simplified version with categories (36+) used for the analysis reported in the paper. The files only include cells for which there is any POI. See the corresponding README for further details.

* The `grid` folder contains the full 96km2 (9.7km diameter) ISEA3H DGGRID for Africa and files which provide the neighbors of each cell up to the 4th order (44.5km away). See the corresponding README for further details.

## Download

This repository holds the documentation. The 29 data files (about 1.95 GB) are attached to the [v1.0 release](https://github.com/AICTEM/AID/releases/tag/v1.0) and can be downloaded one at a time from there. `manifest.csv` lists each file with its folder, size, and SHA-256 checksum. To download all files into the folder structure described above, run in R:

```r
options(timeout = 3600)
url <- "https://github.com/AICTEM/AID/releases/download/v1.0/"
man <- read.csv(paste0(url, "manifest.csv"))
for (i in seq_len(nrow(man))) {
  dir.create(man$folder[i], recursive = TRUE, showWarnings = FALSE)
  download.file(paste0(url, man$file[i]), file.path(man$folder[i], man$file[i]), mode = "wb")
}
```

With the [GitHub CLI](https://cli.github.com/), `gh release download v1.0 -R AICTEM/AID` downloads all files into one folder.

## File Format

The files are R objects (data tables, lists of data tables, and spatial data frames) saved in the format of the [qs2 package](https://CRAN.R-project.org/package=qs2), an [efficient binary format to save arbitrary R objects](https://github.com/qsbase/qs2) created by [Travers Ching](https://traversc.github.io/). The files keep the `.qs` extension, but they are qs2 files: the older [qs package](https://CRAN.R-project.org/package=qs) (`qs::qread()`) cannot read them. The format is highly compact (small files can contain a lot of data - your system should have 8+ GB of RAM) and fast to read. Install the package with `install.packages("qs2")` and read the files with `qs2::qs_read()`. Some files hold several objects (e.g. `grid/africa_10km_hexagonal_DGGRID.qs`): `qs2::qs_read()` returns these as a named list, and `qs2::qs_readm()` loads the objects into the workspace instead.

The files were originally created with version 0.25.5 of the qs package from R version 4.3.0 and later re-saved in the qs2 format.

Users unfamiliar with R must still [install R](https://cloud.r-project.org/) and the `qs2` package to read the database. It can then be exported to other formats, e.g., using `install.packages(c("data.table", "sf"))` and then `data.table::fwrite()` to export to CSV and `sf::st_write()` to export to ESRI shapefile or GPKG (use `?sf::st_write` to view relevant documentation). Note that these files may be substantially larger than the binary `.qs` files.^[The total download size in the `.qs` format is about 1.95 GB. Unpacked into other formats it might be up to 15Gb.] 



## Licence

The AID is released under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence](LICENSE) (CC BY-NC-SA 4.0), which matches the strictest terms among its sources. Data taken from each source also remain subject to that source's own terms, in particular:

* OpenStreetMap data: [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), © OpenStreetMap contributors.
* OpenCellID cell towers: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
* Ookla speed test data (`internet_speed_2022_JRC_OOKLA.qs`): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
* Meta Relative Wealth Index (`RWI.qs`): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

The other sources, described in the READMEs of each folder and in the paper, have their own (mostly more permissive) terms. Please cite the paper and the original sources of the data you use.

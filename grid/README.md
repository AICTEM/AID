# Africa Infrastructure Database: Spatial Grid

The `grid` folder provides a hexagonal 96km2 (9.7km centroid spacing) Icosahedral Snyder Equal Area Aperture 3 Hexagon (ISEA3H) discrete global grid - created using the [DGGRID C++ library](https://github.com/sahrk/DGGRID) accessed in R via the [dggridR package](https://github.com/r-barnes/dggridR) v3.1.0. See [Sahr et al. (2003)](https://doi.org/10.1559/152304003100011090) for details about the grid. It is used to produce the aggregated data provided in the `agg` folder.

## Files

* `africa_10km_hexagonal_DGGRID.qs`: The main grid file, including both a centroids spatial data frame and a frame with the full hexagon shapes as well as the DGGRID specification (`world_10km_hex`) used to create the grid. In both data frames, additional columns provide mappings to lower resolution versions of the grid (the 96km2 grid has resolution 12) and the country in which a cell is located according to the [GADM 4.1](https://gadm.org/data.html) level 0 boundaries. The grid has 315,565 cells in 55 countries; both data frames have the same cells in the same order. 

* Files giving neighboring cells of the 1st, 2nd, 3rd, and 4th order, including a file that includes the distance of all neighbors up to the 4th order. These files contain named lists whose names are the cell ids, and the contents are either the indices of neighbors (for fast iterations through the list) or, in the distance file, a data frame with the indices and the distance (in meters). The indices are row positions in the grid data frames (and in these lists, which have the same order). See also the Computational Notes below. 

## Computational Notes

* To aggregate geospatial point data into the grid, the fastest solution is to use the `dggridR` package to get the cell id. Example: 

```r
library(fastverse)
fastverse_extend(dggridR, qs2)

# Random POI Dataset
POI <- data.frame(lon = rnorm(10000, sd = 15), 
                  lat = rnorm(10000, sd = 10), 
                  value = abs(rnorm(10000, mean = 5)))
qsu(POI)

# Now loading grid
qs_readm("africa_10km_hexagonal_DGGRID.qs")

# Adding cell identifier [world_10km_hex = dgconstruct(res = 12)]
settfm(POI, cell = dgGEO_to_SEQNUM(world_10km_hex, lon, lat)$seqnum)

# Aggregate (mean) values across cells and join to grid
africa_10km_hex_sf %<>% join(collap(POI, value ~ cell), on = "cell")
head(africa_10km_hex_sf)
```

* The `africa_10km_hexagonal_neigh_*` files are created as follows (originally with qs v0.25.5, whose `qreadm()`/`qsave()` are replaced by their qs2 equivalents below): 

```r
# Find Nearest Cell Neighbours of the 1st, 2nd, 3rd and 4th Order
library(qs2)
library(sf)      # v1.0-16
library(geodist) # v0.0.8

# Load grid
qs_readm("africa_10km_hexagonal_DGGRID.qs")
spacing <- 9.67579208698331 * 1000
rm(africa_10km_hex_sf); gc()

# Results lists
neigh_dist <- sapply(as.character(africa_10km_hex_centroids$cell), function(x) NULL, simplify = FALSE)
neigh_1st <- neigh_2nd <- neigh_3rd <- neigh_4th <- neigh_dist

centers_mat <- st_coordinates(africa_10km_hex_centroids) 
thresh <- 1:4 * spacing + spacing * 0.6 # This works well

# This takes around 1 hour
for (i in seq_len(nrow(centers_mat))) {
  di = geodist(centers_mat, centers_mat[i, , drop = FALSE], measure = "haversine", quiet = TRUE)
  all_neigh = which(di < thresh[4])
  di_neigh = di[all_neigh]
  not_self = di_neigh > 1000
  neigh_dist[[i]] = data.frame(neighbor = all_neigh[not_self], distance = di_neigh[not_self])
  neigh_1st[[i]] = all_neigh[not_self & di_neigh < thresh[1]]
  neigh_2nd[[i]] = all_neigh[di_neigh > thresh[1] & di_neigh < thresh[2]]
  neigh_3rd[[i]] = all_neigh[di_neigh > thresh[2] & di_neigh < thresh[3]]
  neigh_4th[[i]] = all_neigh[di_neigh > thresh[3] & di_neigh < thresh[4]]
}

# Saving results
neigh_dist |> qs_save("africa_10km_hexagonal_neigh_dist.qs")
neigh_1st |> qs_save("africa_10km_hexagonal_neigh_1st.qs")
neigh_2nd |> qs_save("africa_10km_hexagonal_neigh_2nd.qs")
neigh_3rd |> qs_save("africa_10km_hexagonal_neigh_3rd.qs")
neigh_4th |> qs_save("africa_10km_hexagonal_neigh_4th.qs")
```

* To compute an inverse-distance weighted average across neighboring cells, the following strategy would be efficient: 

```r
library(collapse)
library(qs2)

# Loading data and nearest neighbors information
data <- qs_read("combined_harmonized_10km_hex.qs")
neigh <- qs_read("africa_10km_hexagonal_neigh_dist.qs")

# Reducing the indices to only the cells we observe
cells <- as.integer(data$DATA_COUNT$cell)
all_cells <- as.integer(names(neigh))
ind <- ckmatch(cells, all_cells)
all_cells[ind] <- seq_along(ind)
all_cells[-ind] <- NA_integer_ # To remove neighbors we don't have data for

# Now creating data frame: updating neighbor indices to only the rows we observe
neigh_df <- rowbind(neigh[ind], idcol = "cell") |> 
  fmutate(neighbor = all_cells[neighbor]) |> 
  fsubset(!is.na(neighbor) & distance < 24200) |> # Here only taking up to 2nd order neighbors
  fmutate(inv_dist = 1000 / distance)

# Checks
identical(as.integer(levels(neigh_df$cell)), cells) # Needs to be TRUE
descr(unattrib(qtab(neigh_df$cell))) # tabulate the number of neighbors

# Aggregation function
g <- GRP(neigh_df$cell, return.groups = FALSE) # collapse grouping object
agg_neigh <- function(x) fmean(x[neigh_df$neighbor], g, neigh_df$inv_dist)

# Spatial Aggregation 
data_neigh <- data |> lapply(tfmv, -(cell:ISO3), agg_neigh) 

# (Optional) replacing missing values with zeros (by reference for speed)
data_neigh |> lapply(replace_na, value = 0, cols = is.double, set = TRUE) 
```


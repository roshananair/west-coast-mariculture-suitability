# Assessing Suitability for Mariculture on the West (Pacific) Coast of the United States
**Author**: [Roshan Andres Nair](https://github.com/roshananair)

Global food supply and security remain persistent challenges prioritised by the United Nations Sustainable Development Goals (SDGs), particularly SDG 2 (Zero Hunger) and SDG 12 (Responsible Consumption and Production) (United Nations, 2015). Mariculture (marine aquaculture) has the potential to offer a more sustainable protein source than terrestrial livestock production to supply global demand (Hall et al., 2011), with projections suggesting it could satisfy global seafood demand using less than 0.015% of total ocean area (Gentry et al., 2017). At the same time, SDG 14 (Life Below Water) highlights the need for responsible stewardship of oceans and fisheries (United Nations, 2015). In the United States, realising the potential for sustainable expansion of Pacific Coast mariculture requires balancing species' physiological requirements with existing conservation areas. This analysis identifies thermally and bathymetrically suitable mariculture environments across five United States Exclusive Economic Zone (EEZ) regions for four commercially important West Coast species, while excluding Marine Protected Areas (MPAs) that do not permit mariculture. Using raster overlays and zonal statistics, this geospatial workflow quanitifies gross biophysically suitable habitat and net suitable mariculture area after accounting for strictly protected waters.

## Data Accessibility
1. [**Sea Surface Temperature (SST)**](https://coralreefwatch.noaa.gov/product/5km/index_5km_ssta.php): Mean annual sea surface temperatures from 2008-2012, sourced from NOAA Coral Reef Watch (CRW) Daily Global 5 km raster layers to establish a baseline for SST across the U.S. Pacific Coast. 
2. [**Bathymetry (Depth)**](https://www.gebco.net/data-products/gridded-bathymetry-data#area): Ocean depth across the U.S. Pacific Coast, sourced from the General Bathymetric Chart of the Oceans (GEBCO), which is global raster data for elevation/bathymetry of oceans.
3. [**Exclusive Economic Zones (EEZs)**](https://www.marineregions.org/eez.php): Maritime jurisdictional boundaries, sourced from the Marine Regions Maritime Boundaries Geodatabase. Shapefiles for the 5 U.S. Pacific Coast sub-regions, which extend up to 200 nautical miles offshore.
4. [**Marine Protected Areas (MPAs)**](https://marineprotectedareas.noaa.gov/dataanalysis/mpainventory/): Geospatial boundaries and legal protection levels for marine protected areas, sourced from the 2023 NOAA Marine Protecxted Areas Inventory. MPAs were filtered by legal protection level to exclude reserves where mariculture is prohibited.

## Repository Contents
 - west-coast-mariculture-suitability/
   - data/
      - NOAA_Marine_Protected_Areas_Inventory_2023/NOAA_MPAI_2023.gdb      | GeoDatabase for the 2023 NOAA MPA Inventory
      - average_annual_sst_2008.tif                                        | Sea Surface Temperature Raster for 2008
      - average_annual_sst_2009.tif                                        | Sea Surface Temperature Raster for 2009
      - average_annual_sst_2010.tif                                        | Sea Surface Temperature Raster for 2010
      - average_annual_sst_2011.tif                                        | Sea Surface Temperature Raster for 2011
      - average_annual_sst_2012.tif                                        | Sea Surface Temperature Raster for 2012
      - data/depth.tif                                                     | Ocean Bathymetric Raster
      - wc_regions_clean.shp                                               | Exclusive Economic Zone (EEZ) Shapefile
   - mariculture-suitability.qmd                                           | Quarto analysis & narrative document
   - README.md                                                             | Project information

## References
1. Aquarium of the Pacific. (2026). Yellowtail (Seriola dorsalis). Online Learning Center. https://www.aquariumofpacific.org/onlinelearningcenter/species/california_yellowtail
2. Flanders Marine Institute. (2023). Maritime Boundaries Geodatabase: Maritime Boundaries and Exclusive Economic Zones (200NM) (Version 12) [Data set]. Marine Regions. https://www.marineregions.org/
3. Fofonoff, P. W., Ruiz, G. M., Steves, B., Simkanin, C., & Carlton, J. T. (2018). Crassostrea gigas. National Exotic Marine and Estuarine Species Information System (NEMESIS). Smithsonian Environmental Research Center. https://invasions.si.edu/nemesis/jtmd/species_summary/crassostrea%20gigas
4. Food and Agriculture Organization of the United Nations (FAO). (2024). Cultured aquatic species information programme: Crassostrea gigas (Thunberg, 1793). Fisheries and Aquaculture Division. https://www.fao.org/fishery/culturedspecies/crassostrea_gigas/en
5. GEBCO Compilation Group. (2023). GEBCO gridded bathymetry data [Data set]. General Bathymetric Chart of the Oceans. https://www.gebco.net/
6. Gentry, R. R., Froehlich, H. E., Grimm, D., Kareiva, P., Parke, M., Rust, M., Gaines, S. D., & Halpern, B. S. (2017). Mapping the global potential for marine aquaculture. Nature Ecology & Evolution, 1(9), 1317–1324. https://doi.org/10.1038/s41559-017-0257-9
7. Goetz, F. W., Anulacion, B. F., Arkoosh, M. R., Cook, M. A., Dickhoff, W. W., Dietrich, J. P., Fairgrieve, W. T., Hayman, E. S., Hicks, M. B., Jensen, C., Lee, J. S. F., Luckenbach, J. A., Massee, K. C., Middleton, M. A., O’Neill, S. M., Rhodes, L. D., Rickard, J. P., Rust, M. B., & Ylitalo, G. M. (2021). Status of sablefish, Anoplopoma fimbria, aquaculture. Journal of the World Aquaculture Society, 52(3), 607–646. https://doi.org/10.1111/jwas.12769
8. Hall, S. J., Delaporte, A., Phillips, M. J., Beveridge, M., & O’Keefe, M. (2011). Blue frontiers: Managing the environmental costs of aquaculture. The WorldFish Center.
9. Lancaster, D. (2017). Developing scallop and geoduck aquaculture on British Columbia’s Central Coast: Recommendations from experts. University of Victoria & Central Coast Indigenous Resource Alliance.
10. Liu, G., Heron, S. F., Eakin, C. M., De La Cour, J. L., Geiger, E. F., Tirak, K. V., Skirving, W. J., & Strong, A. E. (2018). NOAA Coral Reef Watch (CRW) Daily Global 5-km (0.05 degree) Satellite Coral Bleaching Heat Stress Monitoring Product Suite (Version 3.1) [Data set]. NOAA National Centers for Environmental Information. https://doi.org/10.25921/6jgr-pt28
11. Morro, B., Davidson, K., Adams, T. P., Falconer, L., Holloway, M., Dale, A., Aleynik, D., Thies, P. R., Khalid, F., Hardwick, J., Smith, H., Gillibrand, P. A., & Rey‐Planellas, S. (2022). Offshore aquaculture of finfish: Big expectations at sea. Reviews in Aquaculture, 14(2), 791–815. https://doi.org/10.1111/raq.12625
12. NOAA Office of National Marine Sanctuaries. (2023). NOAA Marine Protected Areas Inventory [Data set]. National Oceanic and Atmospheric Administration. https://marineprotectedareas.noaa.gov/dataanalysis/mpainventory/
13. United Nations. (2015). Transforming our world: The 2030 agenda for sustainable development (Resolution No. A/RES/70/1).

# Introduction
The following list is a collection of indicators that could be potentially added to the package. The list is ordered according to their priority. Below you can 

# List

1. Agricultural Aptitutde
2. NDVI
3. Land Use in Forest Loss Areas see [here](https://www.science.org/doi/abs/10.1126/science.aau3445#supplementary-materials) for a possible data source, [here](https://www.wri.org/research/estimating-role-seven-commodities-agriculture-linked-deforestation-oil-palm-soy-cattle) for a commodity-driven analysis approach and the [Dynamic World Dataset](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1)
4. Inland Surface Water
5. Nightlights
6. Conflict Data
   The political science literature differentiates different types of conflict. For example, terrorism has a very different definition than civil war. In practice, one has to be careful to be aware of these conceptual differences to avaoid pitfalls in the analysis. Here are three classical conflict data sources:
   * [Conflict in terms of war and civil war](https://ucdp.uu.se/) 
   * [Terrorism](https://www.start.umd.edu/gtd/) 
   * [Violent Events and protests](https://acleddata.com/) 
7. Fire Burn Severity to assess vegetation damage from fire see [here](https://zenodo.org/record/4265209) 
8. Atmospheric Emissions
9. New Ecosystems Layer to complement or subsitute WWF (See Publication [here](https://www.sciencedirect.com/science/article/pii/S2351989419307231))
10. Nelson et al. Accessibility map from the year 2000 to avoid endogeneity in statistical estimations of land conversion between 2001 and 2020 (currently used is 2015)
11. Keeping an eye on the development of a new global 30m [DTM](https://opengeohub.medium.com/an-ensemble-digital-terrain-model-of-the-world-at-30-m-spatial-resolution-edtm30-b4fcff38164c) 
12. New Biomass and forest change estimations from ESA see [here](https://www.esa.int/Applications/Observing_the_Earth/FutureEO/Biomass)
13. Intersected Area with Indigenous territories
14. Anthromes: Anthromes are discusses as a superior classification system then biomes because most of the earth surface is altered by human beings see [this paper](https://www.pnas.org/doi/full/10.1073/pnas.2023483118). Data and R code for analysis is available [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/E3H3AK). There is also a paper [here](https://onlinelibrary.wiley.com/doi/full/10.1111/ddi.12220) which discusses why anthromes could be better for conservation prioritization because it puts people and their land-use into the focus which is also increasingly discussed in global conservation forums. 

# Criteria that have to be fullfilled before developing a new indicator. 
- [ ] Definition of reasearch question 
- [ ] Definition of the indicator
- [ ] Possible data-sources
- [ ] spatial and temporal resolutions available
- [ ] other available R packages or routines that could help for code development

# Comments for discussion:

- Deforestation and forest degradation 1990-now ([JRC-TMF](https://forobs.jrc.ec.europa.eu/TMF/data.php))
- Nelson data from 2000 (to avoid endogeneity: matching variables must not be post-treatment and should not be possibly influenced by treatment, which is the case for road construction/improvement/maintenance).

# Data inventories to review

-  Stephenson, P. J., & Stengel, C. (2020). An inventory of biodiversity data sources for conservation monitoring. PLoS One, 15(12), e0242923, [Available online](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0242923)
- [Products from Copernicus Global Land Service](https://land.copernicus.eu/global/products/)

Data source lists curated by Qiusheng Wu:
- A list of open geospatial datasets on AWS: [aws-open-data-geo](https://github.com/giswqs/aws-open-data-geo)
- A list of geospatial datasets on Microsoft Planetary Computer: [Planetary-Computer-Catalog](https://github.com/giswqs/Planetary-Computer-Catalog)
- A list of geospatial datasets on Google Earth Engine: [Earth-Engine-Catalog](https://github.com/giswqs/Earth-Engine-Catalog)
- A list of geospatial datasets on NASA's Common Metadata Repository (CMR): [NASA-CMR-STAC](https://github.com/giswqs/NASA-CMR-STAC)
- A list of geospatial data catalogs: [geospatial-data-catalogs](https://github.com/giswqs/geospatial-data-catalogs)
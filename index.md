## Claire Wadler - Water Quality Scientist
Portfolio showcasing my environmental data science projects.

<img 
  src="/img/Website_photo_water_quality.jpg"
  alt="Water Quality Measurements"
  width="75%"
  style="border: 1px solid #CCCCCC; padding: 15px; background-color: #12254D; box-shadow: 0px 4px 8px rgba(0,0,0,0.1);">

#### Contact Information
* clairewadler@gmail.com
* [View my GitHub Profile](https://github.com/clairewadler)
* [View my ORCID](https://orcid.org/0009-0006-9958-7316)

### About Me

I currently work for the Colorado Department of Public Health and Environment in the Water Quality Control Division as a PFAS Program Specialist. When I first moved to Colorado in 2023, I worked as a Research Assistant at the WE2ST Hub in Colorado School of Mines, where I did chemical characterization work on recycled water. Before moving to Colorado, I attended Georgia State University and researched transit time distributions in urban beaver ponds. I have also lived in Oklahoma, where I worked for the EPA's Groundwater Characterization and Remediation Division, and Austin, where I attended the University of Texas. My interest in studying water quality began as a child growing up in Houston, TX, where in the aftermath of floods and hurricanes, we would sometimes go weeks without clean tap water. I continue to seek opportunities that will help me grow as a water quality professional and contribute to creating sustainable outcomes within our watersheds.

#### Professional Background
* 05/2025 - Present &emsp;&nbsp; PFAS Program Specialist, CDPHE
* 06/2023 - 06/2025 &emsp; Research Assistant, Colorado School of Mines
* 12/2022 - 05/2023 &emsp; GIS Intern, City of Sandy Springs

#### Educational Background
* MS Geosciences, Georgia State University, Atlanta, GA, 2023
* BSA Chemistry, University of Texas, Austin, TX, 2017

### Projects
I will be posting my projects and assignments for the Earth Data Analytics Certificate program here. I am excited to learn how to apply programming languages to analyze environmental data, particularly hydrologic data, and explore how to automate my workflows.

*Comparing Black Bear Sightings in the US and Mexico in the Big Bend Area, created 12/2026*
<img 
  src="/img/bigbend_park.jpg"
  alt="Big Bend National Park, photo credit Barbara Callistien"
  width="50%">
  
<p>Black bears were an incredibly rare sight in Big Bend National Park between the 1940s and 1980s. But since then, black bears from northern Mexico have been recolonizing Big Bend National Park and other parts of west Texas. New border infrastructure being constructed in the park potentially threatens black bear population in Texas, as crossing the Rio Grande is what allows populations to disperse and reestablished themselves in area they were previously eliminated from. Using GBIF observation data and MOD13Q1 NDVI data from 2000 to 2025, I looked at black bear sightings in Big Bend National Park and two protected areas just south of Big Bend in Mexico. After normalizing the data, I observed that there were more black bear sightings in Big Bend than in the protected areas in Mexico.</p> 

An interactive map showing the normalized black bear observations by year can be found [here](/img/bear_sightings_plot.html).

<p>NDVI data showed that despite black bears being observed more often in Big Bend, average annual NDVI of the parks per year were higher in the two protected areas in Mexico (see graph below). Other factors that might be causing the difference in bear observations such as water availability or land management differences could be considered in future analyses. The study area is remote, and limitations included availability of bear observation data. Incorporating other data sources should also be considered in future analyses</p>

The full data analysis and visualizations can be explored [here](/portfolio_posts/07-fall-final-portfolio-post.html).

<embed type="text/html" src="img/NDVI_difference_BigBend.html" width="600" height="600">

Data Sources:

UNEP-WCMC and IUCN (2026), Protected Planet: The World Database on Protected and Conserved Areas (WDPCA) [Online], November 2026, Cambridge, UK: UNEP-WCMC and IUCN. Available at: [https://www.protectedplanet.net/en](https://www.protectedplanet.net/en)

GBIF.org (November 2026) GBIF Occurrence Download [https://doi.org/10.15468/dl.fp52e5](https://doi.org/10.15468/dl.fp52e5)

Didan,  Kamel. (2021). MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061 [Data set]. NASA Land Processes Distributed Active Archive Center. [https://doi.org/10.5067/MODIS/MOD13Q1.061](https://doi.org/10.5067/MODIS/MOD13Q1.061)

*Monarch Butterfly (Danaus plexippus) Annual Migration Pattern, created 10/2026*
<p>Click the photo to explore an interactive map displaying the monarch migration during 2020</p>
<a href = "img/monarch_migration_plot.html" target = "blank">
  <img src = "https://upload.wikimedia.org/wikipedia/commons/2/28/Monarch_butterfly_%28Danaus_plexippus%29_2005.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original"
  width = "600"
  alt = "Photo of a Monarch Butterfly. Source J. Corey Butler, 2005, Wikimedia Commons">
  <p> </p>
  <figcaption>Photo of a Monarch Butterfly. Source J. Corey Butler, 2005, Wikimedia Commons</figcaption>
</a>

<p>Monarchs are an iconic butterfly species known for their bright orange wings. Every year, the North American monarch makes it's multigenerational, round trip migration across the continent to their overwintering sites and back. And the monarch isn't just known in North America anymore, over the past 200 years they have also spread to other parts of the world, often forming non-migratory populations. Wherever there is milkweed, the monarch's host plant, a monarch can potentially be found. But land use change and other human practices are destroying milkweed plants, causing a decline in monarch populations. Studying migration patterns and monarch observations can help highlight how monarch populations are being effected and what can be done to help bring their populations back.</p>

<p>Occurrence data was downloaded from the Global Biodiversity Information Facility (GBIF) and spatially joined to the RESOLVE Ecoregions 2017 dataset using Python. Occurrence data was normalized by space (ecoregion) and time (month) to account for sampling bias. Instances where only one occurrence was documented in an ecoregion were not included in the interactive plot to help account for misidentified species.</p>

[The full data analysis can be found here.](portfolio_posts/Monarch_migration_portfolio_final)

Data Sources

Dinerstein, E., Olson, D. M., Joshi, A., Vynne, C., Burgess, N. D., Wikramanayake, E. D. 2017. "RESOLCE Ecoregions 2017". RESOLVE <https://ecoregions.world/>

GBIF.org (24 October 2026) GBIF Occurrence Download <https://doi.org/10.15468/dl.fp52e5>

*Temperature Data Show Temperatures have Increased Over a 30 Year Period in Brookhaven, NY, created 9/2026*
![Brookhaven Climate Plot](img/brookhaven_temp_trend.jpeg)

Long Island has been identified as a region particularly prone to climate change impacts. Brookhaven is a town located in central Long Island, and has warmed an average of 0.01&deg;C per year from 1996 to 2025. This is a slightly [slower rate][1] than has been predicted. To see more details on this project, [you can find the full analysis here.](portfolio_posts/portfolio_export_2)

[1]: https://nysclimateimpacts.org/explore-by-region/the-long-island-region/#section-8

*Interactive Map of Schlitterbahn Waterpark in New Braunfels, created 9/2026*

<embed type="text/html" src="img/Schlitterbahn.html" width="600" height="600">

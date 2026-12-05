# DataRefiners Bedrock Viewer

**Open the viewer:** https://arshahvaran.github.io/toronto_bedrock_viewer/

The viewer maps the predicted depth to bedrock in 12 of Toronto's 25 wards on a grid of 250 m squares. Each square shows the depth from the lidar ground to the top of the rock and the half-width of its 90% prediction interval. The map also shows the sites the model learned from and the test sites. A Use case tab turns the depth at any point into notes for planning a borehole, with the sources of each note. Further tabs give a 3D view of the ground and the rock, the model results and an About page.

The maps are for screening, not for design. They can help plan where and how deep to drill, but a site investigation is still needed at every site. On 74 test sites that were set aside before any model was fitted, the mean absolute error of the predicted rock elevation was 1.6 m, and 72 of the 74 true values lay inside the 90% interval. On the 16 test sites of one held-out block of the city, the error was 3.3 m, which suggests larger errors away from the sites the model learned from.

## Who made it

The viewer is part of the Big Project of CME538 (Introduction to Data Science for Civil and Mineral Engineers) at the University of Toronto, Fall 2026, by Team 04 (DataRefiners), namely Ali Reza Shahvaran, Abd El Rahman Ali, Shahpar Shoghi and Jerry Zhang. Jerry Zhang and Shahpar Shoghi led the viewer, and Jerry Zhang's first borehole viewer was its starting design. The page is one HTML file (`index.html`) built by step 11 of the team's data pipeline.

## Data and licences

| Data | Source | Licence |
|---|---|---|
| Rock elevations at the sites | Read by the team from the geotechnical reports filed with City of Toronto planning applications (Application Information Centre). The reports are not included here. | The reports remain the property of their authors. |
| City boundary, wards, Lake Ontario | City of Toronto Open Data | Open Government Licence - Toronto |
| Lidar ground | Ontario DTM (Lidar-Derived), GTA 2023 survey | Open Government Licence - Ontario |
| Federal bedrock map | Geological Survey of Canada, Open File 3699 (Russell and Stacey, 2001) | Open Government Licence - Canada |
| Ontario bedrock map | Ontario Geological Survey, MRD 207 (Gao et al., 2006) | Crown copyright, non-commercial use with credit |
| Boreholes of the outside check | Ontario Borehole Database, 2018 release | Open Government Licence - Ontario |
| Streams | Toronto and Region Conservation Authority, Water Resource System | TRCA Open Data Licence v1.0 |

Its base maps are by Esri (Powered by Esri). The page uses Leaflet, folium, plotly.js, Bootstrap, jQuery, Font Awesome, Leaflet.awesome-markers and Leaflet.pattern, loaded from public content delivery networks, and the fonts Fraunces, Hanken Grotesk and DM Mono from Google Fonts. The 20 sources of the Use case tab are listed inside the page.

The page needs an internet connection for its base maps and libraries.

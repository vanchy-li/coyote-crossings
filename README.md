# Coyote Valley Wildlife Crossings

A bilingual screening dashboard for roadside habitat and historical wildlife records along Monterey Road in Coyote Valley.

[English dashboard](https://vanchy-li.github.io/coyote-crossings/) · [中文版](https://vanchy-li.github.io/coyote-crossings/zh.html) · [Earth Engine imagery viewer](https://ee-wliccust.projects.earthengine.app/view/coyote-valley-habitat)

## Data and methods

- [Copernicus Sentinel-2 surface reflectance](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED), June–September 2019 and 2026. Seasonal median NDVI uses the same SCL cloud mask for both years.
- [ESA WorldCover v200](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v200) supplies tree, shrub and grass cover. [WDPA](https://www.protectedplanet.net/en/thematic-areas/wdpa) supplies protected-area distance, capped at 5 km. Both components are held fixed in the annual sensitivity comparison. [CPAD 2026a Holdings](https://www.calands.org/) is used in a separate 2026 protected-area data comparison with the same scoring weights and vegetation inputs.
- [TIGER/2016/Roads in Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/TIGER_2016_Roads) define the corridor. Each of the 64 polygons is the intersection of the road buffer (150 m on each side) and a 1/8-mile radial ring measured from Metcalf Road. The distances are straight-line distances from the origin.
- [The 2019 Santa Clara County Wildlife Corridor Technical Working Group report](https://www.openspaceauthority.org/sites/default/files/2024-11/MontereyRoadReport.April2019.FINAL_.pdf#page=21) supplies the historical observations and crossing descriptions. Report observations were aligned approximately using [TIGERweb](https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer) landmarks.

The baseline score is the mean of normalized NDVI, natural cover and protected-area proximity. The sensitivity table also shows a 50% natural-cover weighting and a geometric mean. NDVI is normalized within each year. The summary uses unweighted means across complete bins intersecting Metcalf–Bailey (1–15) and the rest of the corridor (16–64).

## Limitations

Radial bins differ from distances along the road. WDPA omits some local protected lands, and irrigated crops can have high NDVI. Historical plot-based locations have an approximate ±0.125-mile working tolerance. The five report-site markers are approximate. Fisher Creek and Tulare Hill positions are unverified. Scores and historical evidence support field screening.

## Preview and share image

Run `python3 -m http.server 8765 --bind 127.0.0.1` in the site folder, then open the local site on port 8765. For the mobile check, open Chrome DevTools, toggle the device toolbar, select Responsive, and set the viewport to 390 × 844 CSS pixels. Check the page width in Console with `document.documentElement.scrollWidth === document.documentElement.clientWidth`. Expand Scoring sensitivity, scroll each table within its own container, and click a strip cell to check that the selected map bin updates.

The current Open Graph image in `assets/og-map.png` was rendered from the published corridor polygons. To replace it with a screenshot, set the Chrome DevTools Responsive dimensions to 1200 × 630, use DPR 1, position the map and use Capture screenshot. Save or crop the resulting image to exactly 1200 × 630 and replace that file.

Author: Vanchy (Weizhi) Li, Clark University. Last updated: December 2026.

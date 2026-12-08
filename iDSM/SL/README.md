This folder contains a tileindex for iDSM tiles (in this case iDSM20 with size of 500 x 500 m) of Saarland. It was created by using a python script.

Tile index:
- `SL_iDSM_tindex_proj.gpkg.gz`
- contains one polygon for every tile
- download links of the GeoTIFFs are stored as attribute "location"

Download script:
- `SL_iDSM_tindex.py`
- extracts UTM coordinates out of filenames
- based on the southwest corner it calculates the tile extents

Metadata:
- data can be used by citing "© GeoBasis DE/LVGL-SL", [Datenlizenz Deutschland Namensnennung 2.0](https://www.govdata.de/dl-de/by-2-0), [GeoPortal Saarland](https://geoportal.saarland.de/)"

Links:
- [metadata, license, ...](https://metaver.de/trefferanzeige?docuuid=4f9157eb-050e-4376-bd4f-375b6bb7cfd8&q=saarland%20bdom&plugid=%2Fingrid-group%3Aiplug-csw-dsc-gdi-sl&docid=0M9bG30B-Xhv7YYsyVGu)
- [LVGL Cloud](https://www.shop.lvgl.saarland.de/cloud/index.php/s/NK8ndP55qAqGEZD?dir=/OD_BDOM20_2025_tif_LK&editing=false&openfile=true)

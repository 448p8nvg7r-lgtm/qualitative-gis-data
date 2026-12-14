# qualgis data

One zip per municipio for the qualgis map window, in `municipios/`, with
`municipios/index.json` listing each zip's size and SHA-256. The app
downloads a municipio from here the first time it is picked.

Built by `scripts/build_municipio.py` in qualitative-gis from public
sources: Census TIGER, OpenStreetMap through Overture Maps, FEMA ABFE,
USGS 3DEP and the USGS landslide susceptibility map, CDC/ATSDR SVI 2022,
the Puerto Rico Planning Board, the Department of Education, and the FHWA
National Bridge Inventory.

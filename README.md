# Kaoping aquifer, mountain block and rock–sediment contact — 3-D viewer

Live page: https://1ru-tsai.github.io/kaoping-aquifer-boundary/

An interactive 3-D view of the 13-cluster lithology model of the Kaoping River (高屏溪) watershed, Taiwan
(250 m grid, 56 layers to 400 m below the land surface). It shows the aquifer body, the mountain block and the
rock–sediment contact (clusters 3, 8, 11 between the two), the contact surfaces used to count mountain-block
recharge, the river grids, and the boundary lines in use.

- drag = rotate · right-drag = pan · wheel = zoom · click = inspect a column
- view states can be bookmarked in the URL hash, e.g. `#sec=B&rivers=t30&pick=128,120&depth=60`
- basemaps: built-in maps, two free satellite maps fetched live (Esri World Imagery; Sentinel-2 cloudless 2016 by EOX,
  CC BY 4.0), or *Load image…* with a north-up EPSG:3826 raster covering
  x 183537.61–256037.61, y 2478302.73–2599052.73

`index.html` is self-contained (three.js r170, MIT, inlined). Static figures are in `figures/`.

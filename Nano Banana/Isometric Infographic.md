# Isometric Infographic Prompt Template

Use this JSON structure to create isometric infographic prompts with layered scenes and flowing path.

```json
{
  "subject": "Isometric infographic of [topik]",
  "style": "isometric 3D illustration, clean vector look, soft soft shadows, smooth gradients, crisp tech typography, white or light background, high resolution",
  "layout": "vertical or horizontal flowing path connecting sequential scenes, each on small isometric platforms with clear labels",
  "scenes": [
    "[Scene 1 name]: [objek/aktivitas utama]",
    "[Scene 2 name]: [objek/aktivitas utama]",
    "[Scene 3 name]: [objek/aktivitas utama]",
    "[Scene 4 name]: [objek/aktivitas utama]"
  ],
  "path_and_icons": "[warna jalur] winding path with dashed center line, dotted callout lines to circular icons (tema: connectivity/analytics/settings/etc)",
  "color_palette": "utama [warna dominan], aksen 1 [warna], aksen 2 [warna], netral abu-abu untuk platform, hijau untuk vegetasi jika perlu",
  "elements": [
    "[objek kunci 1]",
    "[objek kunci 2]",
    "[objek kunci 3]",
    "callout labels aligned near each scene"
  ],
  "text": {
    "title": "[judul]",
    "subtitle": "[paragraf pendek menjelaskan alur/visi]"
  },
  "quality": "sharp lines, balanced contrast, no blur",
  "aspect_ratio": "9:21",
  "negative": [
    "no cluttered background",
    "no heavy outlines",
    "no photographic texture",
    "no people in focus",
    "no noisy render",
    "no distortion"
  ]
}
```

## Example (Logistics & Supply Chain Flow)

```json
{
  "subject": "Tall isometric infographic showing a connected logistics and supply chain from farm to consumer",
  "style": "isometric 3D illustration, clean vector look, soft shadows, smooth gradients, crisp tech typography, white background with teal header, high resolution",
  "layout": "vertical flowing path shaped like a winding road connecting scenes from bottom (farm) to top (consumer delivery)",
  "scenes": [
    "Farm: fields, barn, tractors, produce crates",
    "Factory: processing plant, conveyors, quality control",
    "Distribution Hub: warehouse racks, forklifts, loading docks",
    "City Delivery: vans, drones, storefronts, consumers receiving packages"
  ],
  "path_and_icons": "teal winding road with white dashed line, dotted callouts to circular icons for tracking, IoT sensors, analytics, delivery",
  "color_palette": "teal primary, orange accent for highlights, light grays for platforms/buildings, green for vegetation",
  "elements": [
    "delivery vans and drones",
    "warehouse with pallets and forklifts",
    "factory machinery and conveyors",
    "fields with crops and tractors",
    "callout labels on the left for each scene"
  ],
  "text": {
    "title": "Connected Supply Chain of the Future",
    "subtitle": "Real-time visibility from farm to consumer using IoT, analytics, and autonomous delivery"
  },
  "quality": "sharp lines, balanced contrast, no blur",
  "aspect_ratio": "9:21",
  "negative": [
    "no cluttered background",
    "no heavy outlines",
    "no photographic texture",
    "no people in focus",
    "no noisy render",
    "no distortion"
  ]
}
```

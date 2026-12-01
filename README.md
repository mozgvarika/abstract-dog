# Abstract Dog

An animated robot dog shown with [three.js](https://threejs.org): drag to orbit, scroll or pinch to zoom, right-drag to pan.

Live page: https://mozgvarika.github.io/abstract-dog/

Modeled and animated in Cinema 4D by Seva Kanishchev ([sevakanis.com](https://sevakanis.com)). The walk with loosely attached parts is baked into the glTF file.

## Files
- `index.html` - the viewer (three.js 0.170 from jsDelivr, no build step)
- `abstract-dog-v066-light.glb` - the model with its walk cycle, about 217,000 triangles

## Embedding in Webflow
Add an Embed element with:

```html
<iframe src="https://mozgvarika.github.io/abstract-dog/" style="width:100%;height:80vh;border:0" loading="lazy" title="Abstract dog"></iframe>
```

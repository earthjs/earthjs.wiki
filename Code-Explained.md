## Start earthjs with all options:
```html
<svg id="earthjs"/>

<script>
    const g = earthjs({
        height: 900, // 500
        width: 1200, // 700
        rotate: 0,   // 130
        select: '#earthjs' // #earth
    });
</script>
```
Four Available option can be define, options to define SVG size use **width** & **height**, option to display the globe to specific degree use **rotate**, and to get the SVG element from DOM use **select**. Those options can be omitted and default value will be used, values commented on right are default value.
## Start earthjs w/o (use default) options:

```html
<svg id="earth"/>

<script>
    const g = earthjs();
</script>
```
at this point, code is preparing svg to be use and internal state is initialized.  

### add *graticulePlugin*
```html
<svg id="earth"/>

<script>
    const g = earthjs();
    g.register(earthjs.plugins.graticulePlugin());
    g.svgDraw();
</script>
```
Graticule data is predefined in D3js, no external data needed, but it [need some code](https://bl.ocks.org/mbostock/5731578) to show it. The  [graticulePlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/graticulePlugin.js) is defined for it, and in there we can examine the code to understanding some of scenario the can be happend when user do the basic interaction to the globe.
To paint the graticule it need to call **svgDraw()**.

### Some scenarios that can be happend to the globe
Whether it use SVG, Canvas or Threejs, the (plugin) developer who use earthjs library should be able to understand in which part of earthjs code and which part of the plugins do the trick.

use cases | earthjs code
----------|--------------
Paint     | g.svgDraw()  
Drag      | g._.rotate()
Rotate    | g._.rotate()
Resize    | g._.resize()

**g.** represent the instance of earthjs._

Correspinging plugin function is getting called:

earthjs code       | plugins code
-------------------|------------------------
g.svgDraw()        | g.$.[func. name]
g.register(...)    | g.[pluginName].onInit()
{urls:} is defined | g.[pluginName].onReady()**
g._.resize()       | g.[pluginName].onResize()
g._.refresh()      | g.[pluginName].onRefresh()

If plugin functionality is to paint/draw, it need to register function to **$** namespace.

\*\* when plugin return value contain {urls:...}, it will **register promeses ajax call** and will execute onReady function.

### add *worldPlugin*
to draw the world, it need to use [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js), one of the options need to be pass is url topojson world.

```javascript
const g = earthjs();
g.register(earthjs.plugins.worldPlugin('./d/world-110m.json'));
g.ready(function(){
    g.svgDraw();
})
```
to start triggering ajax, use function **ready()** and pass in parameter code to be executed after successfully ajax call.

![worldPlugin](https://earthjs.github.io/images/worldPlugin.png)

#### how svgDraw works
you need to digging into  [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js) or check below snippet code. basically exposing **svgAddWorldOrCountries()** to the **$** namespace
```javascript
export default function(urlWorld, urlCountryNames) {
    function svgAddWorldOrCountries() {...}
    ...
    return {
        name: 'worldPlugin',
        onInit() {
            this.$.svgAddWorldOrCountries = svgAddWorldOrCountries;
            ...
        }
    }
}
```
**svgDraw()** will try to find matches function in **$** namespace with **renderOrder** array in [earthjs](https://github.com/earthjs/earthjs/blob/master/src/earthjs.js) and execute it.

### using canvas to draw the world
Canvas is much faster to draw compared with SVG, to begin with we need use [*canvasPlugin*](https://github.com/earthjs/earthjs/blob/master/src/plugins/canvasPlugin.js) and [*worldCanvas*](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldCanvas.js)
```javascript
const g = earthjs();
g.register(earthjs.plugins.canvasPlugin());
g.register(earthjs.plugins.worldCanvas('./d/world-110m.json'));
g.ready(function(){
    g.svgDraw();
})

```
snippet code of [*canvasPlugin*](https://github.com/earthjs/earthjs/blob/master/src/plugins/canvasPlugin.js)
```javascript
export default () => {
    function svgAddCanvas() {...}

    return {
        name: 'canvasPlugin',
        onInit() {
            this.$.svgAddCanvas = svgAddCanvas;
            ...
        }
    }
}
```
snippet code of [*worldCanvas*](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldCanvas.js)

```javascript
export default function(urlWorld, urlCountryNames) {
    function canvasAddWorldOrCountries() {...}
    ...
    return {
        name: 'worldCanvas',
        onInit() {
            this.$.canvasAddWorldOrCountries = canvasAddWorldOrCountries;
            ...
        }
    }
}
```
Complete **renderOrder** array in [earthjs](https://github.com/earthjs/earthjs/blob/master/src/earthjs.js)
```javascript
renderOrder: [
    'renderThree',
    'svgAddDropShadow',
    'svgAddCanvas', // <=
    'canvasAddGraticule',
    'canvasAddWorldOrCountries', // <=
    'canvasAddDots',
    'svgAddOcean',
    'svgAddGlobeShading',
    'svgAddGraticule',
    'svgAddWorldOrCountries',
    'svgAddGlobeHilight',
    'svgAddPlaces',
    'svgAddPings',
    'svgAddDots',
    'svgAddBar',
],
```
#### Why do we need renderOrder to render SVG or Canvas ?
for Canvas rendering multiple times will result of overwrite the previous rendered, for SVG the next paint that have the same location will paint on top of it.  [SVGv2.0](https://www.w3.org/TR/SVG2/render.html#ZIndexProperty) can use z-index to change the order of paint, but need to understand the spec.

![layers](https://raw.githubusercontent.com/earthjs/earthjs.github.io/master/images/layers2.png)
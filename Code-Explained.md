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
## Start earthjs with default options:

```html
<svg id="earth"/>

<script>
    const g = earthjs();
</script>
```
at this point, code is preparing svg to be use and internal state is initialized.  

### Add *graticulePlugin*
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
g._.intervalRun()  | g.[pluginName].onInterval()

If plugin functionality is to paint/draw, it need to register function to **$** namespace.

\*\* when plugin return value contain {urls:...}, it will **register promeses ajax call** and will execute onReady function.

### Add *worldPlugin*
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

#### How svgDraw works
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

### Using canvas to draw the world
Canvas is much faster to draw compared with SVG, to begin with we need to use [*canvasPlugin*](https://github.com/earthjs/earthjs/blob/master/src/plugins/canvasPlugin.js) and [*worldCanvas*](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldCanvas.js)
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

#### Layers
earthjs can use multiple layers and from the perspective of developer who use it can be transparent, by mixing use of svg plugins and canvas. Or manipulate/control in which layer plugin should be drawing to.

![layers](https://raw.githubusercontent.com/earthjs/earthjs.github.io/master/images/layers.png)

##### Internal Canvas.
Example SVG & Canvas plugins used to generate **ocean**, **graticule** and **land** of the world. Canvas  automatically generated inside SVG element as **foreignObject**.
```html
<svg id="earth"></svg>
<script>
    const g = earthjs();
    g.register(earthjs.plugins.oceanPlugin());
    g.register(earthjs.plugins.graticulePlugin());
    g.register(earthjs.plugins.canvasPlugin());
    g.register(earthjs.plugins.worldCanvas('./d/world-110m.json'));
    g.ready(function(){
        g.svgDraw();
    })
</script>
```
When resizing the browser using [cmd] + [+], canvas inside SVG will not honor the command, as a result canvas will not change the size but the SVG will resize.

##### External Canvas.
To overcome canvas drawing need to move to standalone canvas container, outside of SVG.
```html
<svg id="earth"></svg>
<canvas></canvas>
<script>
    // code same as above
    g.canvasPlugin.selectAll('canvas');
    g.ready(function(){
        g.svgDraw();
    })
</script>
```

##### Control which layer Canvas plugins should draw to.
in here, **graticuleCanvas** draw to the first canvas and **worldCanvas** draw to the second. as both canvas are using same z-index, **worldCanvas** will cover **graticule**
```html
<svg id="earth"></svg>
<canvas></canvas>
<canvas></canvas>
<script>
    const g = earthjs();
    g.register(earthjs.plugins.versorDragPlugin());
    g.register(earthjs.plugins.oceanPlugin());
    g.register(earthjs.plugins.canvasPlugin());
    g.register(earthjs.plugins.graticuleCanvas());
    g.register(earthjs.plugins.worldCanvas('./d/world-110m.json'));

    g.graticuleCanvas.style({line: 'rgba(119,119,119, 1)'});
    g.worldCanvas.style({land: 'rgba(117, 87, 57, 1)'});

    g.canvasPlugin.selectAll('canvas');
    g.graticuleCanvas.drawTo([0]);
    g.worldCanvas.drawTo([1]);

    g.ready(function(){
        g.svgDraw();
    })
</script>
```
but when **graticuleCanvas** z-index is higher than **worldCanvas**, the opposite happend, **graticule** will cover the **world**.

Here is the illustration layers get drawn with different position, just to get the feeling of the layers.

![layers](https://raw.githubusercontent.com/earthjs/earthjs.github.io/master/images/layers2.png)
![layers](https://raw.githubusercontent.com/earthjs/earthjs.github.io/master/images/layers3.png)

#### Mixed Two Earth
by mixing two earth with different degree of 180, it can show and know that the other side of earth one with day time and the other with night time, example below show mixed between asia and america continent. 

![layers](https://raw.githubusercontent.com/earthjs/earthjs.github.io/master/images/layers4.png)
* non interactive SVG should be change to use canvas.


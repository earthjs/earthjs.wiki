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
## Start earthjs w/o (using default) options:

```html
<svg id="earth"/>

<script>
    const g = earthjs();
</script>
```
at this point, code is preparing svg to be use and internal state is intialized.  

```html
<svg id="earth" width="700" height="500">
    <defs></defs>
</svg>
```
### add *worldPlugin*
to draw the world, it need to use [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js), one of the options need to be pass is url topojson world.

```html
<svg id="earth"/>

<script>
    const g = earthjs();
    g.register(earthjs.plugins.worldPlugin('./d/world-110m.json'));
    g.ready(function(){
        g.svgDraw();
    })
</script>
```
to start triggering ajax, use function **ready()** and pass in parameter code to be executed after successfully ajax call, use g.**svgDraw()** to draw the world.

![worldPlugin](https://earthjs.github.io/images/worldPlugin.png)

#### how svgDraw works
you need to digging into  [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js) code or check below snippet code. 
```javascript

export default function(urlWorld, urlCountryNames) {
    function svgAddWorldOrCountries() {...}
    function svgAddWorld() {...}
    function svgAddLakes() {...}
    function svgAddCountries() {...}
    return {
        name: 'worldPlugin',
        onInit() {
            ...
            this.$.svgAddWorldOrCountries = svgAddWorldOrCountries;
            this.$.svgAddCountries = svgAddCountries;
            this.$.svgAddLakes = svgAddLakes;
            this.$.svgAddWorld = svgAddWorld;
        }
    }
}
```
**svgDraw()** will try to find matches function listed on the earthjs renderOrder array and execute it:
```javascript
renderOrder: [
    'renderThree',
    'svgAddDropShadow',
    'svgAddCanvas',
    'canvasAddGraticule',
    'canvasAddWorldOrCountries',
    'canvasAddDots',
    'svgAddOcean',
    'svgAddGlobeShading',
    'svgAddGraticule',
    'svgAddWorldOrCountries', //<=
    'svgAddGlobeHilight',
    'svgAddPlaces',
    'svgAddPings',
    'svgAddDots',
    'svgAddBar',
],
```

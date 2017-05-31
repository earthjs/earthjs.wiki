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
to draw the world, it need to use <a href="https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js" target="_blank">worldPlugin</a>, one of the options need to be pass is url topojson world.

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
to start triggering ajax call function **ready()** need to be called with parameter of code that will be executed after successfully ajax called, g.**svgDraw()** will be drawing the world.

A pluggable module (plugin) has a well designed life-cycle, governing state of earthjs, like hooking-up to the instance of earthjs, resize, refresh, and onInterval basis need to run specific code.

EarthJS support svg, canvas, and Threejs WEBGL as a layer to generate globe, common pattern using this layering should follow:
- svg - for easy attaching event
- canvas - lightweight plotting large data set
- Threejs - targeted to desktop and reduce CPU usage

A bare-bones plugin implementation may look like this:
```javascript
export default function(url='/some/path.json') {
    // internal scope
    return {
        name: 'samplePlugin',
        urls: [url],
        onReady(err, data) {},
        onInit() {},
        onResize() {},
        onRefresh() {},
        onInterval() {}
    }
}
```
### onInit()
immediately called after register the plugin to earthjs. 
All plugins should implement this event.

### onRefresh()
plugins that paint/draw to SVG or canvas should implement this event.

Plugins:
* [barPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/barPlugin.js)
* [canvaPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/canvasPlugin.js)
* [debugThreejs](https://github.com/earthjs/earthjs/blob/master/src/plugins/debugThreejs.js)
* [dotsCanvas](https://github.com/earthjs/earthjs/blob/master/src/plugins/dotsCanvas.js)
* [dotsPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/dotsPlugin.js)
* [graticuleCanvas](https://github.com/earthjs/earthjs/blob/master/src/plugins/graticuleCanvas.js)
* [graticulePlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/graticulePlugin.js)
* [pingsPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/pingsPlugin.js)
* [placesPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/placesPlugin.js)
* [threejsPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/threejsPlugin.js)
* [worldCanvas](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldCanvas.js)
* [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js)
* [worldThreejs](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldThreejs.js)

### onReady()
will be called after ajax call and to make ajax call it need to have the **urls** property assigned.

Plugins:
* [placesPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/placesPlugin.js)
* [worldCanvas](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldCanvas.js)
* [worldPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldPlugin.js)
* [worldThreejs](https://github.com/earthjs/earthjs/blob/master/src/plugins/worldThreejs.js)

### onResize()
plugins that paint/draw to SVG or canvas should implement this event.

Plugins:
* [barPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/barPlugin.js)
* [fauxGlobePlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/fauxGlobePlugin.js)
* [oceanPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/oceanPlugin.js)

### onInterval() 
plugins that require to be executed on interval basis should implement this event.

Plugins:
* [autorotatePlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/autorotatePlugin.js)
* [pingsPlugin](https://github.com/earthjs/earthjs/blob/master/src/plugins/pingsPlugin.js)
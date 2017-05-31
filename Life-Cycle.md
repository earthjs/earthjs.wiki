4 optional options to start earthjs:
```js
const p = earthjs({
    height: 900, // 500
    width: 1200, // 700
    rotate: 0,   // 130
    select: '#earthjs' // #earth
});
```

A pluggable module (plugin) has a well designed life-cycle, governing state of earthjs, like hooking-up to the instance of earthjs, resize, refresh, and onInterval basis need to run specific code.

EarthJS support svg, canvas, and Threejs WEBGL as a layering for generating globe, common pattern using this layering should follow:
- svg - needed to have mouse event attached
- canvas - lightweight plotting large data set
- Threejs - targeted to desktop and more smooth UX

##### onReady

* urls: [urls, ...]
* onReady(err, <data, ...>)
* onInit()
* onResize()
* onRefresh()
* onInterval()

## earthjs()

### _State_

#### Needed during **earthjs** initial-phase
    - obj._.options.select* // #earth 
    - obj._.options.rotate* // 130

#### Need during **earthjs** & **plugins** lifecycle
    - obj._.options.width* // 700
    - obj._.options.height* // 500
    - obj._.svg  - SVG
    - obj._.defs - SVG defs
    - obj._.proj - D3 projection
    - obj._.path - D3 path used for canvas
    - obj._.drag - (true/false) - state of dragging
    - obj._.versor - name space for versor functions
    - obj._.center - [obj._.options.width/2, obj._.options.height/2]
    - obj.$ - namespace for svg/canvas plugins function

\* this field may be pass in to earthjs(**_{select, width, height, rotate}_**) 

### _Function_

#### use in application
    - obj.register()
    - obj.svgDraw()
    - obj.ready()

#### use in plugins

    - obj._.scale(y);
    - obj._.rotate(r);
    - obj._.refresh(x); // optional regex, ex: /anvas/ 

### _Plugins_

##### configPlugin
```javascript
// use:
obj.svgDraw()
```

##### wheelZoomPlugin
```javascript
// use:
obj._.proj.scale()
obj._.scale() // obj._.resize(), obj._.refresh()
             // => ..onResize(), ..onRefresh()
// implement:
onInit()
```

##### versorDragPlugin
```javascript
// use:
obj._.drag // true / false
obj._.versor
obj._.proj.rotate()
obj._.rotate() // obj._.refresh() => ..onRefresh()
obj._.refresh() // ..onRefresh()

// implement:
onInit()
```

##### autorotatePlugin
```javascript
// use:
obj._.drag // true / false
obj._.proj.rotate()
obj._.rotate() // obj._.refresh() => ..onRefresh()

// implement:
onInit()
onInterval()
```
##### barPlugin
```javascript
// use:
obj._.svg
obj._.defs
obj._.proj.scale()
obj._.proj.center()

// Expose:
obj.$.svgAddBar()
obj.$.svgClipPath()

//implement:
onInit()
onReady()
onInit()
onResize()
onRefresh()
```

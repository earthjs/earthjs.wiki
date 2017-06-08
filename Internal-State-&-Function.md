### earthjs()

#### _State_

##### Needed during the initial-phase
    - obj._.options.select* // #earth 
    - obj._.options.rotate* // 130

##### Need during the lifecycle
    - obj._.options.width* // 700
    - obj._.options.height* // 500
    - obj._.svg  - SVG
    - obj._.defs - SVG defs
    - obj._.proj - D3 projection
    - obj._.path - D3 path used for canvas
    - obj._.drag - (true/false) - state of dragging
    - obj._.versor - name space for versor functions
    - obj._.center - [width/2, height/2]**
    - obj.$ - namespace for svg/canvas plugins function

\* this field may be pass in to earthjs(**_{select, width, height, rotate}_**) 

\*\* depend on `width & height`, and `width & height` should not be updated during lifecycle 

#### _Function_
##### use in plugins

    - obj._.scale(y);
    - obj._.rotate(r);
    - obj._.refresh(x); // optional regex, ex: /anvas/ 

##### use in application
    - obj.register()
    - obj.svgDraw()
    - obj.ready()



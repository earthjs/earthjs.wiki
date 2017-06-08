### earthjs()
#### _State_
##### Need during the lifecycle
    - obj._.options.width* // 700
    - obj._.options.height* // 500
    - obj._.defs - SVG defs
    - obj._.proj - D3 projection
    - obj._.path - D3 path used for canvas

##### Needed during the initial-phase
    - obj._.options.select* // #earth 
    - obj._.options.rotate* // 130

\* this field may be pass in to earthjs(**_{select, width, height, rotate}_**) 
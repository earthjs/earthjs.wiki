Start earthjs with all options:
```html
<svg id="earthjs"/>

<script>
    const p = earthjs({
        height: 900, // 500
        width: 1200, // 700
        rotate: 0,   // 130
        select: '#earthjs' // #earth
    });
</script>
```
OR start earthjs w/o (using default) options:

```html
<svg id="earth"/>

<script>
    const p = earthjs();
</script>
```
### constructor
```js
let canvas = new Canvas(w,h,id);
```
(w : width, h : height, id : string id of canvas)<br>
add canvas in html page.

### methods
* canvas.csetSize(w,h)
* canvas.cgetSize() -> {w:width, h:height}
* canvas.csetColor(r,g,b,a)
* canvas.cgetColor() -> string hex color
* canvas.cdraw() same at [love.graphics_draw()](love.graphics_draw) on this canvas
* canvas.cprint() same at [love.graphics_print()](love.graphics_print) 
* canvas.crectangle() same at [love.graphics_rectangle()](love.graphics_rectangle)
* canvas.ccircle() same at [love.graphics_circle()](love.graphics_circle)
* canvas.cscale() same at [love.graphics_scale()](love.graphics_scale) 
* canvas.cclear() clear all drawing 
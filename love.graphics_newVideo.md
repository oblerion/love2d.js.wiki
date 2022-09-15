## call
```js
let vid = love.graphics_newVideo(filename);
```
## parameter
- filename : string path of file. be aware it can't verify path's file, use webm file
.
## return 
return video object. can draw with [love.graphics_draw()](love.graphics_draw).
<br>object.play() -> play video.
<br>object.pause() -> stop video.
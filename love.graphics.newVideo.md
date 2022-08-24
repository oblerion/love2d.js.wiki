## call
```js
let vid = love.graphics.newVideo(filename);
```
## parameter
- filename : string path of file. be aware it can't verify path's file.
<br> for web , use webm file

## return 
return video object. can draw with [love.graphics.draw()](love.graphics.draw).
<br>object.play() -> play video.
<br>object.pause() -> stop video.
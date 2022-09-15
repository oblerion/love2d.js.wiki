## call
```js
let song = love.audio_newSource(filename,type);
```
## parameter
- filename : string file path. be aware it can't verify path of file. file is (mp3 ogg wav)
- type : "static" or "streaming" , once play or loop play

## return
return at Song object,<br>
play with [love.audio_play(object)](love.audio_play)<br>
pause with [love.audio_pause(object)](love.audio_pause)<br>
stop with [love.audio_stop(object)](love.audio_stop)<br>
set volume with [love.audio_setVolume(object)](love.audio_setVolume)<br>
get volume with [love.audio_getVolume(object)](love.audio_getVolume)
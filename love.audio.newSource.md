## call
love.audio.newSource(filename,type)

## parameter
- filename : string file path. be aware it can't verify path of file. file is (mp3 ogg wav)
- type : "static" or "streaming" , once play or loop play

## return
return at Song object,<br>
play with [love.audio.play(object)](love.audio.play)<br>
pause with [love.audio.pause(object)](love.audio.pause)<br>
stop with [love.audio.stop(object)](love.audio.stop)
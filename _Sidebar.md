[Home](Home)<br>
## API >= b0.5

### [class Love](https://github.com/oblerion/love2d.js/wiki/class_love)
* [love.load()](love.load)
* [love.update()](love.update)
* [love.draw()](love.draw)
* [love.keypressed(key,code,repeat)](love.keypressed)
* [love.keyreleased(key,code,repeat)](love.keyreleased)
* [love.mousepressed(x,y,button,istouch)](love.mousepressed)
* [love.mousereleased(x,y,button,istouch)](love.mousereleased)
#### graphics
* [love.graphics_setColor(r,g,b,a)](love.graphics_setcolor)
* [love.graphics_setAlpha(a)](love.graphics_setAlpha)
* [love.graphics_getColor()](love.graphics_getcolor)
* [love.graphics_setFont(font)](love.graphics_setfont)
* [love.graphics_print(text,x,y,r,sx)](love.graphics_print)
* [love.graphics_rectangle(mode,x,y,w,h)](love.graphics_rectangle)
* [love.graphics_circle(mode,x,y,radius)](love.graphics_circle)
* [love.graphics_line(x,y,x2,y2)](love.graphics_line)
* [love.graphics_newImage(filename)](love.graphics_newImage)
* [love.graphics_newVideo(filename)](love.graphics_newVideo)
* [love.graphics_newQuad(x,y,w,h)](love.graphics_newQuad)
* [love.graphics_draw(object,[quad,]x,y,r,sx,sy)](love.graphics_draw)
* [love.graphics_scale(w,h)](love.graphics_scale)
#### audio
* [love.audio_newSource(filename,type)](love.audio_newSource)
* [love.audio_play(object)](love.audio_play)
* [love.audio_pause(object)](love.audio_pause)
* [love.audio_stop(object)](love.audio_stop)
* [love.audio_setVolume(volume)](love.audio_setVolume)
* [love.audio_getVolume()](love.audio_getVolume)
#### keyboard
* [love.keyboard_isDown(key)](love.keyboard_isdown)
#### mouse
* [love.mouse_getX()](love.mouse_getX)
* [love.mouse_getY()](love.mouse_getY)
* [love.mouse_isDown(btn,btn2,btn3)](love.mouse_isDown)
#### touch
* [love.touch_getPosition(id)](love.touch_getPosition)
* [love.touch_getTouches()](love.touch_getTouches)
#### window
* [love.window_setMode(width,height)](love.window.setMode)
* [love.window_getWidth(void)](love.window_getWidth)
* [love.window_getHeight(void)](love.window_getHeight)
* [love.window_setIcon(object)](love.window_setIcon)
#### event
* [love.event_quit(void)](love.event_quit)
#### timer
* [love.timer_getDelta(void)](love.timer_getDelta)
### [class Canvas](class_canvas)
### [class Color](class_color)
### math
* [math_random(min,max)](math_random)
### [function disableRightClickMenu()](function_disableRightClickMenu)
### [function disableConsole()](function_disableRightClickMenu)

------------------------------------------------------
## API < b0.5
#### math.
* [random(min,max)](math.random)
* [rad(x)](math.rad)

#### love.
* [load()](love.load)
* [update()](love.update)
* [draw()](love.draw)
* [keypressed(key,code,repeat)](love.keypressed)
* [keyreleased(key,code,repeat)](love.keyreleased)
* [mousepressed(x,y,button,istouch)](love.mousepressed)
* [mousereleased(x,y,button,istouch)](love.mousereleased)

#### love.graphics.
* [setColor(r,g,b,a)](love.graphics.setcolor)
* [getColor()](love.graphics.getcolor)
* [setFont(font)](love.graphics.setfont)
* [print(text,x,y,r,sx)](love.graphics.print)
* [rectangle(mode,x,y,w,h)](love.graphics.rectangle)
* [circle(mode,x,y,radius)](love.graphics.circle)
* [line(x,y,x2,y2)](love.graphics.line)
* [newImage(filename)](love.graphics.newImage)
* [newVideo(filename)](love.graphics.newVideo)
* [newQuad(x,y,w,h)](love.graphics.newQuad)
* [draw(object,[quad,]x,y,r,sx,sy)](love.graphics.draw)
* [scale(w,h)](love.graphics.scale)

#### love.audio.
* [newSource(filename,type)](love.audio.newSource)
* [play(object)](love.audio.play)
* [pause(object)](love.audio.pause)
* [stop(object)](love.audio.stop)
* [setVolume(volume)](love.audio.setVolume)
* [getVolume()](love.audio.getVolume)

#### love.keyboard.
* [isDown(key)](love.keyboard.isdown)

#### love.mouse.
* [getX()](love.mouse.getX)
* [getY()](love.mouse.getY)
* [isDown(btn,btn2,btn3)](love.mouse.isDown)
#### love.touch.
* [getPosition(id)](love.touch.getPosition) (>= b0.4)
* [getTouches()](love.touch.getTouches) (>= b0.4)
#### love.window.
* [setMode(width,height)](love.window.setMode)
* [getMode(void)](love.window.getMode)
* [setIcon(object)](love.window.setIcon)

#### love.event
* [quit(void)](love.event.quit)

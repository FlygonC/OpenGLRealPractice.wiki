Has many methods for creating animated sprites from a sprite sheet. Can have up to 16(0-15) different animations among 256(0-255) frames.  

Methods:  
**initializeSprite(char* texturepath, float x, float y, float width, float height)** -Initializes important variables of the object including the texture/sprite sheet.  
**Draw()** -Draws the sprite to the screen.  
**makeBasicStructure(int numOfColums, int numOfRows)** -Sets Frame data from 0 up assuming that the sprite sheet is built in a uniform fasion taking the number of frames per column and per row.  
**setFrame(int targetFrame, float x0, x1, y0, y1)** -Manually sets the data for targetFrame.  
**playFrame(targetFrame)** -Sets the targetframe to be the frame displayed when Draw() is called.  
**setAnimation(targetAnim, startFrame, endFrame, playType)** -Sets the data for target animation.  
**playAnimation(targetAnim)** -Sets the targetAnim to be handled by the Update() function.  
**Update()** -Updates the animation attributes.

Public Variables:  
vec2 Position  
float width, height, fps  
PlayState
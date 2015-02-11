FrameWork Class:  

Must create a FrameWork variable. The variable only needs to be constructed for other classes to work properly. The FrameWork variable holds a pointer to the GLFWwindow.

Methods:  
bool getKeyPressed(key): returns true or false based on if the GLFW key is pressed.

Other Methods:  
float getDeltaTime(): Returns the change in time in seconds since FrameWork was constructed.  
void resetTime(): Resets GLFW time to 0;
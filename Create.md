# How to Create a project using the Apex Engine

1. Clone the repository
2. Create a new class that will be your main game class. I will call mine `Game.h/Game.cpp`
3. Create a new cpp file, this is where the entry point of the application will be. I call this file `main.cpp`
  Your file must contain at least the following function:
```C++
#include <APEX\ApexMain.h>

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) 
{
    Game* game = new Game();

    APEX->Run(game);
    delete APEX;

    return 0;
}
```
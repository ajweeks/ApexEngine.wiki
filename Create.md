# How to Create a project using the Apex Engine

1. Clone the repository 
2. Create a new cpp file titled main, this is where the entry point of the application will be.
  Your file must contain at least the following function:
```C++
#include <APEX\ApexMain.h>

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) 
{
    Game* game = new Game(); 
    ApexMain::SetGame(game);

    APEX->Run();
    delete APEX;

    return 0;
}
```
# How to Create a project using the Apex Engine

1. Clone the repository
2. Rename the `EmptyGame.cpp/EmptyGame.h` files to whatever you wish. Make sure that the `arc\APEX\main.cpp` file has been updated to reflect this change as well. (The `#include` on line 2 and object construction on line 25 should both have been changed.)
3. Link with [SFML](https://github.com/SFML/SFML), [Box2D](https://github.com/erincatto/Box2D), and [nholman json](https://github.com/nlohmann/json).
4. That's it! I realize that this process is not the best. It will definitely change in the near future, this is just a first pass attempt.
First thing you have to do is to clone our repository and download our source codes and header files. You can add them in your editor   
(e.g. visual studio). Then, create a source file, and name it "Main". 

In Main.cpp, create a main function. In here we will create Game object and start the game. But first, we have to make Game class.   
Make class and name it Game. In Game.cpp, copy the following code.   

```c++
#pragma once

#include "game_loop.h"

class Game : public GameLoop
{
private:
	Object* player;
	Object* boundary;

public:
	Game();

	void initialize() override;
	void updateLoop() override;
};
```

```
#include "Game.h"

Game::Game()
{

}

void Game::initialize()
{
    Matrix mat_box = makeBox(getConsole().getScreenWidth(), getConsole().getScreenHeight(), 2);

    boundary = new Object(0, 0);
    boundary->makeImage(mat_box);
    boundary->makeRigidbody();
    boundary->rigidbody.makeMatrixCollider(mat_box);
    boundary->setName("boundary");

    player = new Object(30, 60);
    Matrix plane1 = makeFile2Matrix("./usrlib/plane");
    player->makeRigidbody();
    player->makeImage(plane1);
    player->rigidbody.makeMatrixCollider(plane1);
    player->setName("player");
}

void Game::updateLoop()
{
    getConsole().drawTmpObject(*player);
    getConsole().drawTmpObject(*boundary);
}
```
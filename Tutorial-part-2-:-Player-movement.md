Now we are going to implement player movement. Add checkKey() and checkMove() functions to Game.

```c++
// in Game.h
    void checkKey() override;
    void checkMove(Object& obj);
```

```c++
// in Game.cpp

void Game::checkKey()
{
    checkMove(*player);
}

// Implementation of KeyListener
void Game::checkMove(Object& obj)
{
    if (getKeyListener().keycheck(EAG_VKEY_UP)) {
        obj.rigidbody.setVelocity(0, -2);
        if (getKeyListener().keycheck(EAG_VKEY_LEFT))
            obj.rigidbody.setVelocity(-2, -2);
        else if (getKeyListener().keycheck(EAG_VKEY_RIGHT))
            obj.rigidbody.setVelocity(2, -2);
    }
    else if (getKeyListener().keycheck(EAG_VKEY_DOWN)) {
        obj.rigidbody.setVelocity(0, 2);
        if (getKeyListener().keycheck(EAG_VKEY_LEFT))
            obj.rigidbody.setVelocity(-2, 2);
        else if (getKeyListener().keycheck(EAG_VKEY_RIGHT))
            obj.rigidbody.setVelocity(2, 2);
    }
    else if (getKeyListener().keycheck(EAG_VKEY_LEFT)) {
        obj.rigidbody.setVelocity(-2, 0);
    }
    else if (getKeyListener().keycheck(EAG_VKEY_RIGHT)) {
        obj.rigidbody.setVelocity(2, 0);
    }
    else {
        obj.rigidbody.setVelocity(0, 0);
    }
}
```

If you set velocity for object, the object will move by its velocity. But, Object.move needs paramater of other objects to detect collision before moving. 

Object.move(vector<Object*> objects)

Hence, we will make vector of objects that participate in a game. 
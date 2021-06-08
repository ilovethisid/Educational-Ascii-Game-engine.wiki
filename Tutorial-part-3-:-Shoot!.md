We are making a Spaceship shooting game, so we need to shoot! We are going to implement shooting for our spaceship.   
First, we are going to save bullet images. Images are stored as matrices. Add member bullet_images in Game.h.   
```c++
class Game : public GameLoop
{
private:
	Object* player;
	Object* boundary;
	vector<Matrix> bullet_images;
...
```
Then, add bullet images in Game::initialize().   
```c++
void Game::initialize()
{
    Matrix mat_box = makeBox(getConsole().getScreenWidth(), getConsole().getScreenHeight(), 2);

    boundary = new Object(0, 0);
    boundary->makeImage(mat_box);
    boundary->makeRigidbody();
    boundary->rigidbody.makeMatrixCollider(mat_box);
    boundary->setName("boundary");
    objects.push_back(boundary);

    player = new Object(30, 60);
    Matrix plane1 = makeFile2Matrix("./usrlib/plane");
    player->makeRigidbody();
    player->makeImage(plane1);
    player->rigidbody.makeMatrixCollider(plane1);
    player->setName("player");
    objects.push_back(player);

    //bullet_images matrix
    bullet_images.push_back(Matrix(1, 1, (short*)L"|", FG_YELLOW));
    bullet_images.push_back(Matrix(2, 1, (short*)L"◈ ", FG_RED));
    bullet_images.push_back(Matrix(1, 1, (short*)L"● ", FG_RED));
}
```

<br>Second, we are going to make bullets come out from spaceship. We are going to set Space key to firing bullets.   
Add two functions to class Game.
```c++
// Game.cpp
void Game::checkShoot(vector<Object*>& bullets, Object& player)
{
    if (getKeyListener().keycheck(EAG_VKEY_SPACE)) {
        makeBullet(player.getX() + player.getImage().width / 2, player.getY() - 2, 0, -3, bullet_images[0], bullets);
    }
}

void Game::makeBullet(int x, int y, int v_x, int v_y, Matrix& image, vector<Object*>& bullets) {
    Object* bullet;
    bullet = new Object(x, y);
    bullet->makeImage(image);
    bullet->makeRigidbody();
    bullet->rigidbody.makeMatrixCollider(image);
    bullet->rigidbody.setVelocity(v_x, v_y);
    bullets.push_back(bullet);
}

// also to Game.h
// (makeBullet is static function)
```

<br>In checkShoot(), we get Space input from KeyListener, and call makeBullet().   
In makeBullet(), we create Object bullet and make rigidbody, and set Velocity to move bullet forward. 

checkShoot needs two paramaters, vector of bullets and player. So, we need to create vector of bullets. In Game.h, create vector of bullets.   
```c++
class Game : public GameLoop
{
private:
	Object* player;
	Object* boundary;
	vector<Matrix> bullet_images;
	vector<Object*> bullets;
...
```

Now add checkShoot() to checkKey().
```c++
void Game::checkKey()
{
    checkMove(*player);
    checkShoot(bullets, *player);
}
```

<br>We implemented to this so far, but if you run, bullet won't come out. Why? Because we didn't draw bullets(we didn't render the bullets).   
So in updateLoop(), add drawing bullets. 
```c++
void Game::updateLoop()
{
    player->move(objects);
    

    getConsole().drawTmpObject(*player);
    getConsole().drawTmpObject(*boundary);
    getConsole().drawTmpObjects(bullets);
}
```

<br>If you run, bullet will come out. But it doesn't move!!! That's because we didn't make bullet to move in updateLoop() function.   
But, as we talked about it last time, Object::move() needs vector of objects to detect collision. What's the object that bullet collides into?   
Right. Enemys. Next time, we will make enemys.


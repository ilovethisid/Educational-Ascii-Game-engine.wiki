This time, we'll create life for our player. For now, our player is invincible, and can destroy enemies with crashing into them.  
This does sound good, it's not fun. We'll create a life system and display the remaining health of player.  
First, add variable player_life to Game.  
```c++
int player_life;
```
And initialize to 5 in Game::Game(). Since we initialized, we are going to draw.  
Make function drawLife() in Game.  
```c++
void Game::drawLife()
{
    for (int i = 0; i < player_life; i++) {
        getConsole().drawTmp(2 * i + 3, 3, L'♥', FG_RED);
        getConsole().drawTmp(2 * i + 4, 3, L' ', FG_RED);
    }
}
```
Write drawLife() in updateLoop function. We have to constantly update life to apply changes.  
If you run, you will see five hearts aligned neatly to represent life.  
Now we are going to make it diminish.  

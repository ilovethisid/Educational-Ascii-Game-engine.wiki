Last time, we implemented creating bullets, but it didn't go out. To solve that problem, we will create enemies.   
First, create vector to store enemies and enemy bullets.   
```c++
class Game : public GameLoop
{
private:
	Object* player;
	Object* boundary;
	vector<Matrix> bullet_images;
	vector<Object*> bullets;
	vector<Object*> enemys;
	vector<Object*> enemy_bullets;
...
```

<br>
Second, we will create Enemy class, using the class Object.   
```c++
// Game.h

class Game : public GameLoop
{
private:
	Object* player;
	Object* boundary;
	vector<Matrix> bullet_images;
	vector<Object*> bullets;
	vector<Object*> enemys;
	vector<Object*> enemy_bullets;
	vector<Matrix> enemy_images;

	class Enemy :public Object {
	public:
		char life = 1;
		int fire_interval;

		Enemy(int x, int y, int v_x, int v_y, int type, Matrix& image, Matrix& collider);
		virtual ~Enemy() {};

		void virtual shoot(Matrix& image, vector<Object*>& enemy_bullets);
		void virtual event(Console& console) {};
	};
...
```






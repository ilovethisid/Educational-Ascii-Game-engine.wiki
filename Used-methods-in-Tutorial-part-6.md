**Tutorial part 6 : Life!에서 사용된 EAG engine component들을 소개합니다.**  

# Object
Object class에서는 console에서 움직이면서 간단한 물리법칙을 적용할 수 있는 object들을 생성할 수 있습니다.

## Used methods
### getCollidingObjects
```cpp
vector<Object*>& Object::getCollidingObjects(vector<Object*>& objects)
```
Object vector인 objects 중 해당 Object instance와 collision이 발생한 collider Object vector를 반환합니다.
#### Arguments
| Name    | Value           | Description                              |
|---------|-----------------|------------------------------------------|
| objects | vector<Object*> | collision 발생 여부를 확인할 Object vector |
#### Returns
| Value           | Description                              |
|-----------------|------------------------------------------|
| vector<Object*> | collision이 발생한 collider Object vector |


# Console
console 창 제어를 위한 method가 들어있습니다.

## Used methods
### drawTmp
```cpp
void Console::drawTmp(int x, int y, short c, short col)
```
This method allows you to push ASCII character `c` with color `col` in position (`x`, `y`) into `tmp_screen_buffer`.
#### Arguments
| Name | Value | Description                               |
|------|-------|-------------------------------------------|
| x    | int   | x-coordinate of position at which to draw |
| y    | int   | y-coordinate of position at which to draw |
| c    | short | ASCII character to draw                   |
| col  | short | character color                           |
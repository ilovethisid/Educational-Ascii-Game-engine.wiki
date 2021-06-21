**Tutorial part 3 : Shoot!에서 사용된 EAG engine component들을 소개합니다.**  

# Object
Object class에서는 console에서 움직이면서 간단한 물리법칙을 적용할 수 있는 object들을 생성할 수 있습니다.

## Used methods
### getX
```cpp
int Object::getX()
```
Object의 x좌표를 반환합니다.
#### Returns
| Value | Description                 |
|-------|-----------------------------|
| int   | 해당 Object instance의 x좌표 |

### getY
```cpp
int Object::getY()
```
Object의 y좌표를 반환합니다.
#### Returns
| Value | Description                 |
|-------|-----------------------------|
| int   | 해당 Object instance의 y좌표 |


# KeyListener
Key Listener는 키 입력을 검사하며 독립된 스레드로 동작합니다.

## Used methods
### getKeyListener
```cpp
KeyListener& GameLoop::getKeyListener()
```
KeyListener thread를 반환합니다.
#### Returns
| Value       | Description                      |
|-------------|----------------------------------|
| KeyListener | GameLoop 내의 KeyListener thread |
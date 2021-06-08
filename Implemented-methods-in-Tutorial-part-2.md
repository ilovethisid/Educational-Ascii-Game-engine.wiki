**Tutorial part 2 : Player movement에서 사용된 EAG engine component들을 소개합니다.**  

#### Table Of Contents

* [checkKey](#checkkey)
* [checkMove](#checkmove)
  * [KeyListener](#keylistener)
  * [Rigidbody](#rigidbody)
  * [Object](#object)

# checkKey
`updateLoop()`가 호출되기 직전에 실행되며, KeyListener를 구현하는 부분입니다.

# checkMove
Rigidbody의 이동에 관련된 기능들을 구현했습니다.
## KeyListener
### Used methods
#### keycheck
```cpp
bool keycheck(int key)
```
key code를 넘겨주면 현재 해당 key가 눌려있는지 여부를 반환합니다.
##### Arguments
| Name | Value | Description       |
|------|-------|-------------------|
| key  | int   | 확인할 키의 코드값 |

## Rigidbody
### Used methods
#### setVelocity
```cpp
void Rigidbody::setVelocity(int x, int y)
```
Rigidbody의 속도를 설정합니다. `move()`를 통해 설정된 속도로 Rigidbody를 움직일 수 있습니다.
##### Arguments
| Name | Value | Description         |
|------|-------|---------------------|
| x    | int   | 설정할 x축 방향 속도 |
| y    | int   | 설정할 y축 방향 속도 |


## Object
### Used methods
#### move
```cpp
void Object::move(vector<Object*>& objects)
```
Rigidbody의 속도를 설정합니다. `move()`를 통해 설정된 속도로 Rigidbody를 움직일 수 있습니다.
##### Arguments
| Name    | Value           | Description                |
|---------|-----------------|----------------------------|
| objects | vector<Object*> | 처리할 Object가 담긴 vector |
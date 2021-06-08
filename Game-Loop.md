**Game Loop는 매 Frame별로 실행할 명령을 결정하고 EAG engine의 모든 component들을 연결시켜 주는 역할을 합니다**  

#### Table Of Contents

* [Console builder functions](#console-builder-functions)
  * [buildScreen](#buildscreen)
  * [setFPS](#setfps)
  * [setPauseKey](#setpausekey)
  * [setResumeKey](#setresumekey)
  * [start](#start)
  * [exit](#exit)

* [Inner loop functions](#inner-loop-functions)
  * [initialize](#initialize)
  * [updateLoop](#updateloop)
  * [checkKey](#checkkey)

* [Extras](#extras)
  * [getKeyListener](#getkeylistener)
  * [getEnginePath](#getenginepath)


# Console builder functions
최초 1회만 실행되며, 게임을 실행하는 console창을 만들기 위해서 여러가지 옵션을 설정하는 단계입니다.

## buildScreen
생성할 console창의 크기와 출력되는 문자 한 칸의 크기를 지정합니다.

### Usage
```c
buildScreen ( width, height, fontw, fonth )
```

### Arguments
| Name   | Value | Description                                          |
|--------|-------|------------------------------------------------------|
| width  | int   | 생성할 console창의 가로길이를 지정합니다.               |
| height | int   | 생성할 console창의 세로길이를 지정합니다.               |
| fontw  | int   | Console창에 출력되는 문자 한 칸의 가로길이를 지정합니다. |
| fonth  | int   | Console창에 출력되는 문자 한 칸의 세로길이를 지정합니다. |

## setFPS
**(Optional)** Console의 초당 frame update 횟수를 지정합니다. 설정하지 않을 경우의 기본값은 30 FPS 입니다.

### Usage
```c
setFPS ( frames )
```

### Arguments
| Name   | Value  | Description                                                  |
|--------|--------|--------------------------------------------------------------|
| frames | double | 설정할 Frame update per second 횟수를 소수점 단위로 입력합니다. |

## setPauseKey
**(Optional)** 화면 update loop 중간에 일시정지 기능을 호출할 입력키를 설정합니다.

### Usage
```c
setPauseKey ( key )
```

### Arguments
| Name | Value | Description                                                   |
|------|-------|---------------------------------------------------------------|
| key  | int   | 입력키를 지정합니다. 가능한 입력키의 목록은 KeyMacro를 참고하세요. |

## setResumeKey
**(Optional)**  일시정지 된 update loop의 재개 기능을 호출할 입력키를 설정합니다.

### Usage
```c
setResumeKey ( key )
```

### Arguments
| Name | Value | Description                                                   |
|------|-------|---------------------------------------------------------------|
| key  | int   | 입력키를 지정합니다. 가능한 입력키의 목록은 KeyMacro를 참고하세요. |

## start
앞서 설정한 옵션값들을 기준으로 Game loop를 시작하여 생성한 console창에 update를 시작합니다.

### Usage
```c
start ( )
```

## exit
Game loop를 종료합니다.

### Usage
```c
exit ( )
```

## Example
```cpp
TestGame* test_game = new TestGame();
test_game->setFPS(12);
test_game->buildScreen(120, 70, 11, 11);
// set pause and resume key to RETURN key
test_game->setPauseKey(EAG_VKEY_RETURN);
test_game->setResumeKey(EAG_VKEY_RETURN);
test_game->start();
test_game->exit();
```


# Inner loop functions
Game Loop가 실행되고 나서 호출되는 method들 입니다.

## initialize
`start()`가 호출되면 최초로 1회 실행되는 method입니다.

### Usage
```cpp
void initialize() override { ... }
```
## updateLoop
Game Loop 내에서 반복적으로 호출되며, 이 method 내부에 구현함으로써 게임의 흐름을 진행시킬 수 있습니다.

### Usage
```cpp
void updateLoop() override { ... }
```

## checkKey
`updateLoop()`가 호출되기 직전에 실행되며, KeyListener를 구현하는 부분입니다.

### Usage
```cpp
void checkKey() override { ... }
```

## Example
```cpp
class TestGame : public GameLoop {

private:
    void initialize() override;
    void updateLoop() override;
    void checkKey() override;
}

void TestGame::initialize() { ... }
void TestGame::updateLoop() { ... }
void TestGame::checkKey() { ... }
```


# Extras
기타 유용한 기능들입니다.

## getKeyListener
`KeyListener` class에서 지원하는 모든 기능을 사용하기 위해 호출합니다.

### Usage
```cpp
getKeyListener ( )
```

### Returns
| Value       | Description                                            |
|-------------|--------------------------------------------------------|
| KeyListener | 반환 받은 KeyListener 내부의 method에 접근할 수 있습니다. |

## getEnginePath
EAG engine이 포함된 경로명을 반환합니다. 

### Usage
```cpp
getEnginePath ( )
```

### Returns
| Value | Description                  |
|-------|------------------------------|
| char* | 경로명 문자열의 시작주소입니다. |

## Example
```cpp
void TestGame::checkKey()
{
    if (getKeyListener().keycheck(EAG_VKEY_UP))
        obj.rigidbody.setVelocity(0, -2);
}
std::cout << test_game->getEnginePath() << std::endl;

```
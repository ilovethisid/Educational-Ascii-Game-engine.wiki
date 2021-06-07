**Game Loop는 매 Frame별로 실행할 명령을 결정하고 EAG engine의 모든 component들을 연결시켜 주는 역할을 합니다**

# Console Builder functions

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

**(Optional)** Console의 초당 Frame update 횟수를 지정합니다. 설정하지 않을 경우의 기본값은 30 FPS 입니다.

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

## Example

```cpp
    TestGame* test_game = new TestGame();
    test_game->setFPS(12);
    test_game->buildScreen(SCREEN_WIDTH, SCREEN_HEIGHT, 11, 11);
    // set pause and resume key to RETURN key
    test_game->setPauseKey(EAG_VKEY_RETURN);
    test_game->setResumeKey(EAG_VKEY_RETURN);
    test_game->start();
```

    KeyListener& getKeyListener();
    char* getEnginePath();

    void virtual updateLoop();
    void virtual checkKey();
    void exit();`
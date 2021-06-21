**Tutorial part 1 : Getting started에서 사용된 EAG engine component들을 소개합니다.**  

#### Table Of Contents

* [initialize](#initialize)
  * [Object](#object)
  * [Matrix](#matrix)
  * [Rigidbody](#rigidbody)
* [updateLoop](#updateloop)
  * [Console](#console)

# initialize
`start()`가 호출되면 최초로 1회 실행되는 method입니다.
## Object
Object class에서는 console에서 움직이면서 간단한 물리법칙을 적용할 수 있는 object들을 생성할 수 있습니다.

### Used methods
#### makeImage
```cpp
void Object::makeImage(Matrix& _image)
```
그림이 그려진 Matrix를 넘겨주면 object 객체에 저장합니다.
##### Arguments
| Name   | Value  | Description                  |
|--------|--------|------------------------------|
| _image | Matrix | object에게 부여할 그림 Matrix |

#### makeRigidbody
```cpp
void Object::makeRigidbody()
```
해당 object 객체를 충돌이 적용되는 rigidbody로 만듭니다.

#### setName
```cpp
void Object::setName(const char* name)
```
해당 object 객체의 추후 호출을 위해 이름을 지정합니다.
##### Arguments
| Name | Value       | Description       |
|------|-------------|-------------------|
| name | const char* | object 객체의 이름 |

## Matrix
Matrix class에는 도형의 모양을 저장해놓고 계속해서 사용할 수 있습니다. 하지만, 아직 Object가 아니므로 물리법칙을 적용할 수는 없습니다.

### Used methods
#### makeFile2Matrix
```cpp
Matrix makeFile2Matrix(const char* filename)
```
##### Arguments
| Name     | Value       | Description                  |
|----------|-------------|------------------------------|
| filename | const char* | 외부에 저장된 Matrix 파일 경로 |

##### Returns
| Value  | Description                             |
|--------|-----------------------------------------|
| Matrix | Matrix 파일을 변환한 Matrix를 반환합니다. |

#### makeBox
```cpp
Matrix makeBox(int width, int height, short thickness, short c, short col)
```
직사각형 모양의 Matrix를 생성하여 반환합니다. 
##### Arguments
| Name      | Value | Description                       |
|-----------|-------|-----------------------------------|
| width     | int   | 직사각형의 가로 길이                |
| height    | int   | 직사각형의 세로 길이                |
| thickness | short | 직사각형 둘레의 두께                |
| c         | short | 도형을 구성하는 문자 (기본값 : 픽셀) |
| col       | short | 도형의 색깔 (기본값 : 하얀색)        |

##### Returns
| Value  | Description               |
|--------|---------------------------|
| Matrix | 생성된 Matrix를 반환합니다. |

## Rigidbody
간단한 물리법칙 적용이 가능한 Object

### Used methods
#### makeMatrixCollider
```cpp
void Rigidbody::makeMatrixCollider(Matrix& matrix)
```
Matrix를 넘겨주면 모양을 따라 rigid body를 생성합니다. 
##### Arguments
| Name   | Value  | Description                   |
|--------|--------|-------------------------------|
| matrix | Matrix | rigidbody를 생성할 재료 Matrix |

# updateLoop
Game Loop 내에서 반복적으로 호출되며, 이 method 내부에 구현함으로써 게임의 흐름을 진행시킬 수 있습니다.

## Console
console 창 제어를 위한 method가 들어있습니다.

### Used methods
#### drawTmpObject
```cpp
void Console::drawTmpObjects(vector<Object*> objects)
```
objects에 담긴 Object들을 각각 tmp_screen_buffer에 넣습니다.
##### Arguments
| Name    | Value           | Description                |
|---------|-----------------|----------------------------|
| objects | vector<Object*> | 처리할 Object가 담긴 vector |

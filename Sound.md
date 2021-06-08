**Sound component는 특정 이벤트 발생할 때 등 사용자가 원하는 시점에 소리를 재생하게끔 도와주는 역할을 합니다.** 

## playSound
음원 파일의 위치를 입력하여 소리를 재생합니다. 단, 재생 가능한 음원 파일의 포맷은 WAVE(.wav)에만 한정합니다.

### Usage
```cpp
playSound ( file )
``` 
### Arguments
| Name | Value       | Description                                                 |
|------|-------------|-------------------------------------------------------------|
| file | std::string | 재생할 음원 파일 위치의 상대경로명 또는 절대경로명을 입력합니다. |


## Example
```cpp
Sound my_sound = Sound();
my_sound.playSound("file_path");
```
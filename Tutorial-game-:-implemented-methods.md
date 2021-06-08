**Tutorial game에서 사용된 EAG engine component들을 소개합니다.**  

#### Table Of Contents

* [Private methods](#private-methods)
  * [buildScreen](#buildscreen)
  * [setFPS](#setfps)
  * [setPauseKey](#setpausekey)
  * [setResumeKey](#setresumekey)
  * [start](#start)
  * [exit](#exit)

# Private methods

## initialize
생성할 console창의 크기와 출력되는 문자 한 칸의 크기를 지정합니다.

### Used components
```c
makeFile2Matrix ( filename )
```
#### Arguments
| Name     | Value       | Description                  |
|----------|-------------|------------------------------|
| filename | const char* | 외부에 저장된 Matrix 파일 경로 |

#### Returns
| Value  | Description                             |
|--------|-----------------------------------------|
| Matrix | Matrix 파일을 변환한 Matrix를 반환합니다. |


```cpp
void TestGame::initialize()
{

    //bullet_images matrix
    bullet_images.push_back(Matrix(1, 1, (short*)L"|", FG_YELLOW));
    bullet_images.push_back(Matrix(2, 1, (short*)L"◈ ", FG_RED));
    bullet_images.push_back(Matrix(1, 1, (short*)L"● ", FG_RED));

    // 그릴 도형의 행렬 초기화
    Matrix mat_box = makeBox(getConsole().getScreenWidth(),getConsole().getScreenHeight(),2);
    Matrix mat_rect = makeRect(10, 4);

    //도형 초기화

    boundary0 = new Object(0, 0);
    boundary0->makeImage(mat_box);
    boundary0->makeRigidbody();
    boundary0->rigidbody.makeMatrixCollider(mat_box);
    boundary0->setName("boundary");
    objects.push_back(boundary0);

    //배경 그리기
    Matrix background = makeFile2Matrix("./usrlib/background6");
    getConsole().drawMatrix(0, 0, background);

    // show score
    showscore(score_);

    //player object
    player0 = new Object(30, 60);
    Matrix plane1 =makeFile2Matrix("./usrlib/plane");
    player0->makeRigidbody();
    player0->makeImage(plane1);
    player0->rigidbody.makeMatrixCollider(plane1);
    player0->setName("player");
    //bullets.push_back(player0);
    objects.push_back(player0);
    last_time_ = clock();//last_time_ 시간체크용

}
```
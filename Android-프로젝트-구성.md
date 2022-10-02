# 최초 프로젝트 구성
## package
### `manifast`
`AndroidManifest.xml` 에 안드로이드 내 기본 component 들을 등록한다.
``` xml
...
 // app 에 대한 기본 설정값들이 들어간다.
 <application 
    android 앱 이름, 아이콘 이미지 등 기본설정이 들어간다.
  ...>

  // activity 를 등록한다.
  <activity
      android:name=".액티비티이름"
      android:exported="true"
   />
  ...
 
 </application>
```


res/values/strings.xml 에서 전역에서 활용할 문자열을 선언한다.  
![스크린샷 2022-10-02 오후 3 26 47](https://user-images.githubusercontent.com/26921986/193441039-7f1fcd7a-4b85-4ec7-a7f1-cf939c79568b.png)


### `src`
이벤트처리 관련 class 를 배치한다.

### `res`
안드로이드 프로젝트에 필요한 resource files 를 배치한다.


# View
## view in XML
모든 view 의 배치는 XML 상에서 배치되어야 하는 것이 default 이다.

### XML 상세서 View 의 필수 properties
- `layout_width`
View 의 너비
- `layout_height`
View 의 높이

#### values
- `match_parent`  
View 의 크기를 자신을 포함하는 상위 layout 에 맞게 구성한다. 
- `wrap_content`  
View 의 크기를 자신 내부의 Content 에 맞게 구성한다.
- static value


## Layout
### ViewGroups
View 의 container 역할을 수행한다.
#### FrameLayout
#### LinearLayout
- 
#### ConstraintLayout
- https://developer.android.com/training/constraint-layout?hl=ko  

View 의 배치 depth 를 깊게 두지 않고 동일 depth 내에서도 복잡하지 않게 view 들을 펼쳐 구성하기 위해 사용한다.
##### 제약 조건
> 제약 조건이란 다른 view component, 부모 layout 혹은 보이지 않은 guide line 에 대한 정렬 또는 연결을 나타낸다.

`ConstraintLayout` 은 위치를 정의하기 위해 `horizontal` 및 `vertical` 의 제약 조건을 각각 최소 하나 이상 추가해야한다.  
![스크린샷 2022-10-02 오후 3 55 23](https://user-images.githubusercontent.com/26921986/193441996-b2e12a11-bb72-4ac5-8e26-c7a5f1229e27.png)

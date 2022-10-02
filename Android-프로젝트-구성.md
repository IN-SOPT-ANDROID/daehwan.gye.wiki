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


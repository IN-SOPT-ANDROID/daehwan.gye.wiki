> https://developer.android.com/guide/components/fragments?hl=ko

사용자의 UI 를 구성하는 Component 로, 여러 특징을 가지고있다.
- UI 재사용성
  - 여러 `Activity` 에서 공유해 사용
- 여러 display 에 맞춘 UI 구성

`Fragment` 는 자체적인 생명주기를 갖는다. 항상 `Activity` 내에서 호스팅되어야하며, `Activity` 의 생명주기에 직접적인 영향을 받는다.
- `Activity` 가 일시정지가 된다면, 그 안의 모든 `Fragment` 역시 일시정지됨 (소멸도 마찬가지)
- 한 `Activity` 가 실행 중인 동안, 각 `Fragment`들을 개별적으로 조작이 가능하다. (각자 독립적인 생명주기를 갖기 때문) 

## Fragment Manager
`Fragment` 의 생명주기를 관리한다.
- `Fragment` back stack 을 관리한다.

### back stack
유저와의 상호작용에 의해 발생되는 `FragmentTransaction` 을 적재한다.


## Fragment Transaction
`Fragment` 의 추가, 변경, 삭제하는 작업으로, 다수의 작업을 하나로 묶어 처리할 수 있다.


### `addToBackStack()`


## Activity vs Fragment

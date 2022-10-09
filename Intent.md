> ref  
> - https://developer.android.com/guide/components/intents-filters?hl=en
> - https://developer.android.com/reference/android/content/Intent

Intent 는 다른 app component 로 부터의 요청에 대한 messaging object 이다.

> messaging object는 여러 component 간의 소통을 가능하게 하는 매질의 역할이라 이해하면 쉽다.

## Starting an activity
- 한 Activity 에서 Intent 의 `startActivity()` 를 통해 다른 Activity instance 를 생성할 수 있다.
  - 이때,다른 Activity 로 필요한 정보들을 전달해준다.
- 동기적인 처리를 수행하여 결과를 기다려야하는 경우 `startActivityForResult()` 를 활용한다.

## Starting a service
`WIP`

# Intent Build

### Component
- `setComponent()`, `setClass()`, `setClassName()` 혹은 Intent 생성자를 통해서 명시적으로 대상 component 를 선언한다.
- Service 를 시작할때는 반드시 Explicit Intent 를 활용해야한다. (component name 을 명시해야한다.)

### Action
Intent 를 가지고 하는 행위에 대한 정의이다.
Intent 하위에 상수 String 으로써 static 하게 여럿 정의가 되어있다. ex. `ACTION_VIEW`


## Types
### Explicit
어떤 application 이 Intent 를 만족하는지 package name, component class name 등을 명시적으로 표현한다.

### Implicit
별도의 명시를 하지 않는다.

- 명시를 하지 않으므로, 암시적 인텐트를 활용할 경우 반드시 IntentFilter 를 거쳐야만 한다.

# Questions
- [ ] Intent instance 에 대한 GC 처리는 어떻게 되는지?
  - 많이 쌓이게 되면 메모리에 대한 정리가 필요하지 않을까? DVM 이 알아서 해주나?
  - 해준다면, 어떤 기준으로 처리가 되는지? (JVM 과 같이 세대를 나눠서 처리하는가?)


# methods
## 데이터를 전달하는 경우
### `putExtra()`
여러 타입들을 담을 수 있다. (String, Long, Boolean, ... , Parcelable )

- (Parcelable)[]

## `hasExtra()`

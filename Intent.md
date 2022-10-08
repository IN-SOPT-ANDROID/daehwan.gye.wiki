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

# Questions
- [ ] Intent instance 에 대한 GC 처리는 어떻게 되는지?
  - 많이 쌓이게 되면 메모리에 대한 정리가 필요하지 않을까? DVM 이 알아서 해주나?
  - 해준다면, 어떤 기준으로 처리가 되는지? (JVM 과 같이 세대를 나눠서 처리하는가?)


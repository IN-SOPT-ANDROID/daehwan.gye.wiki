# Exception
- kotlin 은 `checkedException` 에 대한 처리를 강제하지 않는다.
- kotlin 의 try 는 표현식 형태로 표현이 가능하다.
``` kotlin
val e = try {
 "123".toInt()
}  catch (e:Exception) {
 println("예외발생")
}
```


## throw

## RunCatching
- https://medium.com/harrythegreat/kotlin-runcatching%EA%B3%BC-result-%ED%83%80%EC%9E%85-ab261f47efa8
<img width="739" alt="스크린샷 2022-10-09 오후 4 52 41" src="https://user-images.githubusercontent.com/26921986/194744702-1f1f748a-7415-400b-be5c-28967d758cdb.png">

# Generic
> 기존의 Java 에서 `a extends T` 혹은 `a super T` 와 같은 형태를 kotlin 에서는 `out`과 `in` 으로 활용한다.

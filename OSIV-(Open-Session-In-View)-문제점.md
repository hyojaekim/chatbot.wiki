### [OSIV 정리](https://github.com/hyojaekim/TIL/blob/master/ETC/OSIV.md#osivopen-session-in-view)

[이동욱님의 1인 개발 시작시 알았으면 좋았을 것들](https://jojoldu.tistory.com/272?category=635883)에 대해 글을 읽다가 

`JPA 사용시 OSIV 옵션은 끌것`이라는 문구가 있었다. 왜 꺼야하는지 OSIV가 뭔지 궁금해서 찾아보고 [이곳에](https://github.com/hyojaekim/TIL/blob/master/ETC/OSIV.md#osivopen-session-in-view) 정리했다.

나는 해당 설정을 하지 않았는데 Spring Boot는 기본값으로 true 되어있다고 한다. OSIV 패턴의 문제점은 DB 커넥션을 UI 레이어까지 붙잡고 있어 성능 이슈의 원인이 된다.

현재 UI 레이어까지 객체를 끌고가지 않고, Service 레이어를 두 개의 레이어로 나누어서 Service 레이어에서 DTO로 변환하여 주고 있어 `LazyInitializationException`이 발생하지는 않을 것 같은데 혹시 모르니 꺼두도록 하자.
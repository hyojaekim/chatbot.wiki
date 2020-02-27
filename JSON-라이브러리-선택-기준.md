# JSON 라이브러리는 어떤걸 선택할까?

- JSON.simple ( Yidong Fang )
- GSON ( Google )
- Jackson ( FasterXML )
- JSONP ( Oracle )

---

### 큰 파일 파싱하는 경우

Jackson과 Json.simple 이 빠르고 Jsonp와 gson이 상대적으로 느리다.

그렇다면 Jsonp와 Gson은 제외해야 할까? 조금만 더 지켜보자.

---

### 작은 파일 파싱하는 경우

차이는 있지만 모든 라이브러리들이 측정 때마다 들쑥날쑥한 결과를 나타낸다.

GSON이 1순위를 가장 많이 나타내고 있고, Json.simple은 1순위가 한번도 없다.

---

### 결론

    // 남은 후보군
    JSON.simple ( Yidong Fang )
    GSON ( Google )
    Jackson ( FasterXML )
    JSONP  ( Oracle )

Jackson과 Json.simple은 큰 파일을 파싱하는 경우 좋은 결과가 나왔다. 하지만, Json.simple의 경우 작은 파일을 파싱하는 경우에는 1순위가 한번도 없어서 제외한다.

    // 남은 후보군
    GSON ( Google )
    Jackson ( FasterXML )
    JSONP  ( Oracle )

GSON과 JSONP는 큰 파일을 파싱하는 경우 상대적으로 낮은 결과를 나타낸다. 그럼 두 개를 비교해보면 GSON은 작은 파일을 파싱하는 경우 좋은 결과를 나타내므로, JSONP를 사용해야 할 이유는 없을 것 같다.

    // 남은 후보군
    GSON ( Google )
    Jackson ( FasterXML )

남은건 GSON과 JackSON이다. 고민해보자.

큰 사이즈의 JSON을 파싱하는 경우 JackSON
작은 사이즈의 JSON을 파싱하는 경우 GSON
큰 사이즈와 작은 사이즈를 같이 파싱하는 경우에는 2순위를 기록한 JSON.simple이 좋을것 같다.

큰 사이즈의 JSON이 들어오는 경우가 있지는 않을 것 같다. 그렇다면 JackSON과 JSON.simple은 제외한다.

결론은 Goolge.. GSON으로 선택한다.
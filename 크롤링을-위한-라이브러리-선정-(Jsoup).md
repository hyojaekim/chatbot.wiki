# 크롤링
크롤링이란 사전적으로 기어다니는 것을 뜻하며, 웹(Web) 상을 돌아다니면서 정보를 수집하는 행위를 뜻한다.

크롤링의 대상은 웹 상의 자원들이며, 이것들은 정적인 문서가 될 수 있고, API와 같은 서비스가 될 수가 있다.

`학교 홈페이지에 있는 정보를 수집하기 위해서는 크롤링이 필요하다.`

### 어떻게 크롤링을 할까?

크롤링을 하기 위해서는 아래의 단계를 거친다고 한다.

`1) 대상 선정 -> 2) 데이터 로드 -> 3) 데이터 분석 -> 4) 데이터 수집`

### 그렇다면 어떤 도구를 사용해서 크롤링을 할까?

대표적으로 데이터를 수집할 수 있는 라이브러리에는 Beautiful Soup, 자바 버전인 Jsoup가 있고, 브라우저를 이용한 Selenium 등이 있다.
`자바 or 코틀린` + `크롤링`이라는 키워드로 검색했더니 `가장 많이 나왔던 라이브러리는 Jsoup`가 나왔다. 많이 사용한다는 것은 분명 이유가 있겠지?

### [Jsoup 공식문서](https://jsoup.org/cookbook/)를 활용하자.

### Example
[Jsoup 공식문서](https://jsoup.org/cookbook/)를 원하는 부분을 가져와보자.

[해당 URL](https://jsoup.org/cookbook/input/load-document-from-url)에서 해결책인 아래의 코드를 가져와보자.

```
Document doc = Jsoup.connect("http://example.com/").get();
String title = doc.title();
```

---

1. gradle dependency 추가

```
implementation("org.jsoup:jsoup:1.13.1")
```

2. url로 대상 선정 및 로드

```
val document: Document = Jsoup.connect("https://jsoup.org/cookbook/input/load-document-from-url").get()
```

3. class로 데이터 분석 및 수집

```
val code = document.getElementsByClass("prettyprint")
println(code[0].html())
```

4. 결과물

```
Document doc = Jsoup.connect("http://example.com/").get();
String title = doc.title();
```

---
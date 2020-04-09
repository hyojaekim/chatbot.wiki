```
{
  "count": 111,
  "stores": [{
    "addr": "경기도 의정부시 호동로 52 101호 (호원동, 가든아파트상가)",
    "code": "31854095",
    "created_at": "2020/04/09 13:00:01",
    "lat": 37.7289866,
    "lng": 127.0420658,
    "name": "건우약국",
    "remain_stat": "plenty",
    "stock_at": "2020/04/09 09:02:00",
    "type": "01"
  },
  ...
```

* count: 전체 가게 개수
* stores[]: 가게 정보

* addr: 주소
* created_at: 데이터 생성 일자
* name: 가게 이름
* remain_stat: 재고 상태 (plenty:100개  이상 / some: 30개 이상 / few: 2개 이상 30개 미만 / empty: 1개 이하 / break: 판매 중지)
* stock_at: 입고 시간
* type: 판매처 유형(01: 약국, 02: 우체국, 03: 농협)
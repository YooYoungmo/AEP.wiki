@유영모 의견 : 위에 의견을 반영하여 1/13 **짝 프로그래밍이 가능할 정도로 구체적인 샘플 JSON 파일을 만들어서 커밋해 주세요**. 예를 들면 아래와 같이 제가 만든 것 처럼요.
```json
  {
    "profile": {
      "dev": {
        "paymentGateway": {
          "domain": "http://dev-pg.com",
          "propertyPath": "classpath:conf/dev-pg.properties"
        }
      },
      "prod": {
        "paymentGateway": {
          "domain": "http://pg.com",
          "propertyPath": "classpath:conf/dev-pg.properties"
        }
      }
    },
    "googleMaps" : {
      "url" : "http://google.com/maps"
    }
  }
```
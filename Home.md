# Refactoring TO-DO
- [X] app-config.json 파일 로드시 InputStream -> String 으로 변환
- [X] JSONObject 객체를 직접 참조하지 말고 Native Java Collection 형태로 사용
```java
String jsonString = "{"+
                "  \"profile\": {"+
                "    \"dev\": {"+
                "      \"paymentGateway\": {"+
                "        \"domain\": \"http://dev-pg.com\","+
                "        \"propertyPath\": \"classpath:conf/dev-pg.properties\""+
                "      }"+
                "    },"+
                "    \"prod\": {"+
                "      \"paymentGateway\": {"+
                "        \"domain\": \"http://pg.com\","+
                "        \"propertyPath\": \"classpath:conf/dev-pg.properties\""+
                "      }"+
                "    }"+
                "  },"+
                "  \"googleMaps\" : {"+
                "    \"url\" : \"http://google.com/maps\""+
                "  }"+
                "}";

Map<String, Map<String, Map<String, Map<String, Map>>>> map = JSONObject.fromObject(jsonString);
System.out.println(map.get("profile").get("dev").get("paymentGateway").get("domain"));
System.out.println(map.get("googleMaps").get("url"));
```
- [ ] app.env.profile.active 설정하지 않았을 경우 예외 처리

# 구현 제약사항
* JSON-lib 2.3 사용(http://json-lib.sourceforge.net/usage.html)

# 참고 자료
## Resource Loading
```java
InputStream in = this.getClass().getClassLoader().getResourceAsStream("conf/app-config.json");
```
## JSONObject from InputStream
```java
BufferedReader bR = new BufferedReader(  new InputStreamReader(in));
String line = "";

StringBuilder responseStrBuilder = new StringBuilder();
while((line =  bR.readLine()) != null){

    responseStrBuilder.append(line);
}
in.close();
JSONObject jsonObject = JSONObject.fromObject(responseStrBuilder.toString());
```
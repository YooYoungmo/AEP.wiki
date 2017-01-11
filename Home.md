# Refactoring TO-DO
- [ ] JsonParser parse 메소드를 하나로 통일하기
- [ ] [CleanCode](http://www.yes24.com/24/goods/11681152?scode=032&OzSrank=1)의 '_함수는 한 가지만 해야 한다_' '_코드로 의도를 표현하라!_' 지키기 
```java
public class AppConfig {
	...
	...
    public static Map<String, String> get(String id) throws IOException {
    	...
    	...
        String appEnvProfileActive = System.getProperty(SYSTEM_PROPERTY_APP_ENV_PROFILE_ACTIVE);
        Map<String, String> targetMap = configMap.get(CONFIG_PROFILE_ELEMENT).get(appEnvProfileActive).get(id);
        Map<String, String> resultMap = new HashMap<String, String>();
        Set<Map.Entry<String, String>> set = targetMap.entrySet();
        for(Map.Entry<String, String> o : set) {
            resultMap.put(o.getKey(), o.getValue());
        }
        return resultMap;
    }
}
```
- [ ] Disk IO 를 줄이기 위해 Config 파일 로드 시 [Singleton Pattern](https://en.wikipedia.org/wiki/Singleton_pattern) 적용 하기
- [ ] 정적 분석 도구(FindBugs, PMD, Checkstyle) 적용 하기
- [X] app.env.profile.active 설정하지 않았을 경우 예외 처리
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
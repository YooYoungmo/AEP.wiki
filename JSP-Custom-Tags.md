# 참고 자료
- http://www.journaldev.com/2099/jsp-custom-tags-example-tutorial
- https://examples.javacodegeeks.com/enterprise-java/jsp/jsp-custom-tags-example/

# [JSP Custom Tag Spike](https://github.com/YooYoungmo/AEP/issues/26) 과정 요약

ㄱ. java-appliction project를 web-project로 변경.  
  * Project Structure -> Facets : web 추가  

ㄴ. maven을 통한 javax 라이브러리 추가.  

```xml  
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>javax.servlet.jsp-api</artifactId>
            <version>2.3.1</version>
            <scope>provided</scope>
        </dependency>
```

ㄷ. 커스텀 태그 정의.  
  1. .tld 파일 정의.  
  2. SimpleTagSupport 상속 Class 정의.  
  3. web.xml에 등록.  
```xml
    <jsp-config>
        <taglib>
            <taglib-uri>http://journaldev.com/jsp/tlds/mytags</taglib-uri>
            <taglib-location>/WEB-INF/custom.tld</taglib-location>
        </taglib>
    </jsp-config>
```

ㄹ. jsp 페이지 생성.  
  * 태그 라이브러리 사용 선언 및 태그 사용.  
```jsp
<%@ taglib uri="http://journaldev.com/jsp/tlds/mytags" prefix="mytags"%>
<html>
<head></head>
<body>
    <mytags:HelloWorld />
</body>
</html>
```


ㅁ. custom tag 동작 확인.
  1. maven을 통한 tomcat 라이브러리 추가.  
  2. maven 명령어를 통한 tomcat 서버 기동.  
  3. 페이지 접속 하여 결과 확인. 
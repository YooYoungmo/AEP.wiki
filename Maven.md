## 개요

https://en.wikipedia.org/wiki/Apache_Maven  
주로 자바에서 사용되는 빌드 자동화 툴이다.

## 세팅
https프로토콜 이용에 제약이 있는 경우 기본 레파지토리의 프로토콜을 http로 수정하여 사용 할수 있다.  
pom.xml 파일 보조 클릭 후-> maven -> show Effective POM 로 확인 가능


```xml
<!-- pom.xml -->
<repositories>
    <repository>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
        <id>central</id>
        <name>Central Repository</name>
        <url>http://repo.maven.apache.org/maven2</url>
    </repository>
</repositories>

```

## 의존성 충돌 관리
참조된 라이브러리의 내부 라이브러리의 버전 출동시 두가지 방식으로 관리 가능
- 특정 라이브러리의 의존성 제거
- lib의 버전을 fix 하는 방식

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <dependencies>
        <dependency>
            <groupId>net.sourceforge.htmlunit</groupId>
            <artifactId>htmlunit</artifactId>
            <version>2.24</version>
            <exclusions>
                <exclusion>
                    <groupId>commons-logging</groupId>
                    <artifactId>commons-logging</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>commons-lang</groupId>
                    <artifactId>commons-lang</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
    </dependencies>
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>commons-codec</groupId>
                <artifactId>commons-codec</artifactId>
                <version>1.10</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

https프로토콜 이용에 제약이 있는 경우 기본 레파지토리의 프로토콜을 http로 수정하여 사용 할수 있다.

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
## 개요

https://en.wikipedia.org/wiki/Apache_Maven  
주로 자바에서 사용되는 빌드 자동화 툴이다.

## 세팅
https프로토콜 이용에 제약이 있는 경우 기본 레파지토리의 프로토콜을 http로 수정하여 사용 할수 있다.  
pom.xml 파일 보조 클릭 후-> maven -> show Effective POM 로 확인 가능


```xml
<!-- pom.xml -->
<project>
<?xml version="1.0" encoding="UTF-8"?>
    ...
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

    <pluginRepositories>
        <pluginRepository>
            <releases>
                <updatePolicy>never</updatePolicy>
            </releases>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
            <id>central</id>
            <name>Central Repository</name>
            <url>http://repo.maven.apache.org/maven2</url>
        </pluginRepository>
    </pluginRepositories>
</project>
```

## 의존성 충돌 관리
참조된 library의 내부 library의 버전 출동시 두가지 방식으로 관리 가능
- 특정 library의 의존성 제거
- library의 버전을 fix 하는 방식

```xml
<!-- pom.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <dependencies>
        <dependency>
            <groupId>net.sourceforge.htmlunit</groupId>
            <artifactId>htmlunit</artifactId>
            <version>2.24</version>
            <!-- 특정 library의 의존성 제거 -->
            <exclusions>
                <exclusion>
                    <groupId>commons-logging</groupId>
                    <artifactId>commons-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
    </dependencies>
    <!-- library의 버전을 fix 하는 방식 -->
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

## 플러그인
###[Maven Surefire Plugin](http://maven.apache.org/components/surefire/maven-surefire-plugin/)  
build lifeCycle의 test단계에 사용되며 - unit test 수행 
configuration에 IntegrationTest의 패턴을 excludes 지정하여 테스트 수행시 제외하고 있다.

```xml
<!-- pom.xml -->
<project>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.19.1</version>
                <configuration>
                    <excludes>
                        <exclude>**/*IntegrationTest*</exclude>
                    </excludes>
                </configuration>
            </plugin>
     ...
```

### [Maven Failsafe Plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/)
integration test를 수행합니다. integration test를 위한 4단계의 Maven lifecycle로 이루어져 있습니다.

* pre-integration-test
* integration-test
* post-integration-test
* verify

```xml
<project>
     <build>
         <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-failsafe-plugin</artifactId>
                <version>2.19.1</version>
                <configuration>
                    <includes>
                        <include>**/*IntegrationTest*</include>
                    </includes>
                </configuration>
                <executions>
                    <execution>
                        <goals>
                            <goal>integration-test</goal>
                            <goal>verify</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            ...
```

### [Maven Compiler Plugin](https://maven.apache.org/plugins/maven-compiler-plugin/)
소스 컴파일을 하는데 사용됩니다. (본 프로젝트에서 maven으로 실행시 jdk와 독립적으로 컴파일러의 버전을 지정해주는데 사용.)

```xml
<project>
     <build>
         <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
            ...
```
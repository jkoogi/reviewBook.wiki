# 1장 개발 환경 구축

- [1.1 스프링 부트의 특징](#11-스프링-부트의-특징)
  * [톰캣, 제티, 언더토우와 같은 웹 애플리케이션서버(WAS) 자체 내장](#톰캣-제티-언더토우와-같은-웹-애플리케이션서버was-자체-내장)
  * [빌드 구성을 단순화하기 위한 ‘스프링 부트 스타터’ 의존성 제공](#빌드-구성을-단순화하기-위한-스프링-부트-스타터-의존성-제공)
  * [XML 설정 없이 단순 자바 수준의 설정 방식 제공](#xml-설정-없이-단순-자바-수준의-설정-방식-제공)
  * [애플리케이션의 모니터링과 관리를 위한 스프링 액추에이터 제공](#애플리케이션의-모니터링과-관리를-위한-스프링-액추에이터-제공)

---

## 1.1 스프링 부트의 특징

1. 내장 서버를 이용해 별도의 설정 없이 독립 실행이 가능한 스프링 애플리케이션
2. 톰캣, 제티 또는 언더토우와 같은 웹 애플리케이션서버(WAS) 자체 내장
3. 빌드 구성을 단순화하기 위한 ‘Spring Boot Starter' 의존성 제공
4. XML 설정 없이 단순 자바 수준의 설정 방식 제공
5. JAR를 이용해 자바 옵션만으로 배포 가능
6. 애플리케이션의 모니터링과 관리를 위한 스프링 액추에이터 제공

### 톰캣, 제티, 언더토우와 같은 웹 애플리케이션서버(WAS) 자체 내장

- 내장 서버로 톰캣Tomcat
- 내장 웹 서버에 대한 설정을 자동으로 처리 : 관련된 설정을 하지 않아도 프로젝트에 포함
- 제티Jetty나 언더토우Undertow와 같은 내장 웹 서버 - pom.xml에 설정 값을 작성

### 빌드 구성을 단순화하기 위한 ‘스프링 부트 스타터’ 의존성 제공

- 설정 자동화
- 다양한 의존성을 사전에 미리 정의
- 의존성만 추가하면 프로젝트를 쉽게 진행

### XML 설정 없이 단순 자바 수준의 설정 방식 제공

- 클래스 단위로 설정하기 때문에 쉽게 관리

### 애플리케이션의 모니터링과 관리를 위한 스프링 액추에이터 제공

- 서비스가 정상적으로 동작하고 있는지 상태를 모니터링
- 스프링 액추에이터Spring Actuator - 스프링 부트 애플리케이션에서 제공하는 
여러 가지 정보를 손쉽게 모니터링

---

## 1.2 JDK 설치

### 쇼핑몰 프로젝트의 개발 환경
 - 빌드 툴 : 메이븐Maven
 - JDK : 1.8 이상
   > IDE : 인텔리제이
   > 자바의 환경 변수 : JAVA_HOME, path
   > 프로젝트의 SDK 버젼 변경

### 구성환경

1. 운영체제: Window 10
2. 통합개발환경(IDE): 인텔리제이(IntelliJ)
3. JDK 버전: [oracleJDK](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html), [[at Cloud]](https://drive.google.com/file/d/1tjSXdOMzF4HSCCMJDcKZIwFklvceN3iB/view?usp=sharing)
4. 스프링 부트 버전 : 2.5.2
5. 데이터베이스 : MySQL
6. 빌드 툴 : 메이븐

---

## 1.3 인텔리제이 설치

* [인텔리제이 download](https://www.jetbrains.com/ko-kr/idea/download/#section=windows)
 - portable 다운로드 후 개발환경 경로에 압축 풀기
 > 실행 : idea64.exe

---

## 1.4 애플리케이션 실행하기

### 1.4.1 Spring Boot Project 생성하기

* Spring Initializr 사이트에서 템플릿을 다운로드 : [Spring Initializr](https://start.spring.io/)
![image](https://user-images.githubusercontent.com/11194310/200188391-a5c3a81e-c5eb-42f1-897e-1fe1ea19a43c.png)
 - 옵션들을 선택
 - 프로젝트 조건에 맞게 내려 받아서 사용
   - (메이븐Maven에서 의존성을 추가한다는 것은 다른 라이브러리를 사용하기 위해서 추가)
   - 의존성 추가를 위해서 오른쪽 상단에〈ADD DEPENDENCIES) 버튼을 눌러 ‘Spring Web’을 선택

* 속성
  - 아티팩트 artifact : 소프트웨어 분야에서 개발 프로세스에 의해 생산되는 산출물
  - 아티팩트의 id : spring-demo 입력
  - 패키지의 이름 : com.example
  - (아티팩트의 이름을 뒤에 spring-demo가 자동으로 입력되는데 삭제)

* 프로젝트 설정
  - 빌드툴- 메이븐
  - 언어-Java 11 (기존에 사용하던 Java 1.8 이상의 버전이 있을 경우 해당 버전 선택 가능)
  - 스프링 부트 버전 : ~~2.5.2~~ > 2.6.13 (표시된 최종 old 버전)
  - 패키징: Jar
  - 의존성: Spring Web
  ( 책버전 : spring-demo > demo 변경)

* Spring Initializr 사이트에서 다운로드 한 템플릿 파일을 압축 해제 
   [demo.zip](https://github.com/jkoogi/reviewBook/files/9946554/demo.zip)

* 인텔리제이 프로젝트 오픈
 ![image](https://user-images.githubusercontent.com/11194310/200188453-8e7256b7-038b-43be-a746-bf325aa7f8ad.png)
  - 오픈 후 빌드과정에서 메이븐 빌드 오류 메시지 확인
 ![빌드 오류 메시지](https://user-images.githubusercontent.com/11194310/200188630-08b214de-c44f-40a9-bcd7-bec6227aef9f.png)
  - 기존 설정한 maven repository로 설정변경
 ![image](https://user-images.githubusercontent.com/11194310/200188596-c6666024-0e5a-46cf-9a1a-e4f14f0273b4.png)


* 생성된 프로젝트의 기본 패키지 구조
1. src/main/java패키지 아래에 자바 소스코드 작성
2. src/main/resources 디렉토리 아래에 HTML, CSS. JS. 이미지 파일 등의 정적 리소스 저장
3. 템플릿 엔진 thymeleaf 기본적 뷰 src/main/resources/templates 해당 디렉토리 아래 HTML 파일들을 작성.
Controller Class에서 반환한 뷰와 동일한 이름의 html 파일을 찾아 웹 브라우저에 표시
4. src/test/java 패키지 아래에 테스트 코드 작성

![image](https://user-images.githubusercontent.com/11194310/200188216-a1601aa5-b27d-42b0-afa6-28fc2ec035dc.png)

### 1.4.2 빌드 도구

* 메이븐 : pom.xml 파일에 필요한 라이브러리 정의
 - <parent> : 스프링부트 최상위 모듈로서 스프링부트에 필요한 의존성(dependency)를 자동으로 추가
 - <dependency> : 웹 애플리케이션에 필요한 라이브러리
 > spring-boot-starter-tes : Spring Test Framework 라이브러리

<details>
<summary>pom.xml</summary>
<div markdown="1">

<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.6.13</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.example</groupId>
	<artifactId>demo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>demo</name>
	<description>Demo project for Spring Boot</description>
	<properties>
		<java.version>11</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

</project>

</div>
</details>

* 인텔리제이 오른쪽에 [Maven] 항목에서 dependency로 추가된 라이브러리 항목 확인 가능
  - spring-boot-starter-web
  - spring-boot-starter-test
![image](https://user-images.githubusercontent.com/11194310/200224182-cdaa1314-4ede-4a2b-b25c-d793c013601f.png)
* 로컬 저장소 확인
  - Build Tools Settings > Maven Settings
![image](https://user-images.githubusercontent.com/11194310/200313041-ce3b2e68-ed22-4b3a-b243-f91862fb26e7.png)
  - 별도 경로로 설정함 : D:\dev\lib\maven\settings.xml
![image](https://user-images.githubusercontent.com/11194310/200313288-efd29e28-e75e-422f-9adf-ff4226e69d4c.png)
![image](https://user-images.githubusercontent.com/11194310/200314120-e7710fe7-f806-4ab8-8323-04a62b522368.png)
  *  여러 프로젝트 운영시 의존성 꼬임을 대비해 브로젝트별  repository를 따로 관리하라고? ㅎ

### 1.4.3 설정 파일(application.properties)

* 위치 : ‘src/main/resources’ 자동생성
  - 시스템 구분(개발, 테스트, 운영) 운영시 명명규칙에 맞게 구성
  > 개발 : application—dev.properties
  > 운영 : application-prod.properties
```
application-{profile}. properties
```
* 설정 파일을 사용할지 : jar 파일 실행 시 VM 옵션 등을 통해 지정
  - java 코드 사용 방법 : ©Value 어노테이션

--- 

* Demo Application 실행
  * Demo Application > run
![image](https://user-images.githubusercontent.com/11194310/200318068-932d0531-7261-47ff-88fa-48f7e142411c.png)
  * SDK 미설정 안내메시지
![image](https://user-images.githubusercontent.com/11194310/200318138-8015c300-6010-4f76-b061-b9b6aeacc770.png)
  * SDK 설정화면
![image](https://user-images.githubusercontent.com/11194310/200318239-37793e13-70ae-43ab-ad9b-b942e2e78f73.png)
  * JDK 선택화면
![image](https://user-images.githubusercontent.com/11194310/200318344-6f28410a-cd51-464d-83cc-347814936c31.png)
  * SDK 설정
![image](https://user-images.githubusercontent.com/11194310/200318478-71fb7bd1-2311-4016-8c09-330e21a9d0a7.png)
  * SDK 설정 후처리
![image](https://user-images.githubusercontent.com/11194310/200319954-848f22f7-7ac2-4d02-b70a-caa114c79b56.png)
  * Demo Application > run 재시도 : 권한체크
![image](https://user-images.githubusercontent.com/11194310/200320171-3e2a4c75-c17c-4106-a52f-bb9b02632db3.png)

* 기본 실행로그

<details>
<summary>로그</summary>
<div markdown="1">
D:\dev\bin\java\jdk-11.0.5\bin\java.exe -ea -Didea.test.cyclic.buffer.size=1048576 -javaagent:D:\dev\bin\ide\ideaIC-2022.2.3.win\lib\idea_rt.jar=50032:D:\dev\bin\ide\ideaIC-2022.2.3.win\bin -Dfile.encoding=UTF-8 -classpath C:\Users\jkoog\.m2\repository\org\junit\platform\junit-platform-launcher\1.8.2\junit-platform-launcher-1.8.2.jar;C:\Users\jkoog\.m2\repository\org\junit\platform\junit-platform-engine\1.8.2\junit-platform-engine-1.8.2.jar;C:\Users\jkoog\.m2\repository\org\opentest4j\opentest4j\1.2.0\opentest4j-1.2.0.jar;C:\Users\jkoog\.m2\repository\org\junit\platform\junit-platform-commons\1.8.2\junit-platform-commons-1.8.2.jar;C:\Users\jkoog\.m2\repository\org\apiguardian\apiguardian-api\1.1.2\apiguardian-api-1.1.2.jar;D:\dev\bin\ide\ideaIC-2022.2.3.win\lib\idea_rt.jar;D:\dev\bin\ide\ideaIC-2022.2.3.win\plugins\junit\lib\junit5-rt.jar;D:\dev\bin\ide\ideaIC-2022.2.3.win\plugins\junit\lib\junit-rt.jar;D:\dev\workspace\IdeaProjects\demo\target\test-classes;D:\dev\workspace\IdeaProjects\demo\target\classes;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter-web\2.6.13\spring-boot-starter-web-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter\2.6.13\spring-boot-starter-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot\2.6.13\spring-boot-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-autoconfigure\2.6.13\spring-boot-autoconfigure-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter-logging\2.6.13\spring-boot-starter-logging-2.6.13.jar;D:\dev\lib\maven\repository\ch\qos\logback\logback-classic\1.2.11\logback-classic-1.2.11.jar;D:\dev\lib\maven\repository\ch\qos\logback\logback-core\1.2.11\logback-core-1.2.11.jar;D:\dev\lib\maven\repository\org\apache\logging\log4j\log4j-to-slf4j\2.17.2\log4j-to-slf4j-2.17.2.jar;D:\dev\lib\maven\repository\org\apache\logging\log4j\log4j-api\2.17.2\log4j-api-2.17.2.jar;D:\dev\lib\maven\repository\org\slf4j\jul-to-slf4j\1.7.36\jul-to-slf4j-1.7.36.jar;D:\dev\lib\maven\repository\jakarta\annotation\jakarta.annotation-api\1.3.5\jakarta.annotation-api-1.3.5.jar;D:\dev\lib\maven\repository\org\yaml\snakeyaml\1.29\snakeyaml-1.29.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter-json\2.6.13\spring-boot-starter-json-2.6.13.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\core\jackson-databind\2.13.4.2\jackson-databind-2.13.4.2.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\core\jackson-annotations\2.13.4\jackson-annotations-2.13.4.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\core\jackson-core\2.13.4\jackson-core-2.13.4.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\datatype\jackson-datatype-jdk8\2.13.4\jackson-datatype-jdk8-2.13.4.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\datatype\jackson-datatype-jsr310\2.13.4\jackson-datatype-jsr310-2.13.4.jar;D:\dev\lib\maven\repository\com\fasterxml\jackson\module\jackson-module-parameter-names\2.13.4\jackson-module-parameter-names-2.13.4.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter-tomcat\2.6.13\spring-boot-starter-tomcat-2.6.13.jar;D:\dev\lib\maven\repository\org\apache\tomcat\embed\tomcat-embed-core\9.0.68\tomcat-embed-core-9.0.68.jar;D:\dev\lib\maven\repository\org\apache\tomcat\embed\tomcat-embed-el\9.0.68\tomcat-embed-el-9.0.68.jar;D:\dev\lib\maven\repository\org\apache\tomcat\embed\tomcat-embed-websocket\9.0.68\tomcat-embed-websocket-9.0.68.jar;D:\dev\lib\maven\repository\org\springframework\spring-web\5.3.23\spring-web-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-beans\5.3.23\spring-beans-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-webmvc\5.3.23\spring-webmvc-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-aop\5.3.23\spring-aop-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-context\5.3.23\spring-context-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-expression\5.3.23\spring-expression-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-starter-test\2.6.13\spring-boot-starter-test-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-test\2.6.13\spring-boot-test-2.6.13.jar;D:\dev\lib\maven\repository\org\springframework\boot\spring-boot-test-autoconfigure\2.6.13\spring-boot-test-autoconfigure-2.6.13.jar;D:\dev\lib\maven\repository\com\jayway\jsonpath\json-path\2.6.0\json-path-2.6.0.jar;D:\dev\lib\maven\repository\net\minidev\json-smart\2.4.8\json-smart-2.4.8.jar;D:\dev\lib\maven\repository\net\minidev\accessors-smart\2.4.8\accessors-smart-2.4.8.jar;D:\dev\lib\maven\repository\org\ow2\asm\asm\9.1\asm-9.1.jar;D:\dev\lib\maven\repository\org\slf4j\slf4j-api\1.7.36\slf4j-api-1.7.36.jar;D:\dev\lib\maven\repository\jakarta\xml\bind\jakarta.xml.bind-api\2.3.3\jakarta.xml.bind-api-2.3.3.jar;D:\dev\lib\maven\repository\jakarta\activation\jakarta.activation-api\1.2.2\jakarta.activation-api-1.2.2.jar;D:\dev\lib\maven\repository\org\assertj\assertj-core\3.21.0\assertj-core-3.21.0.jar;D:\dev\lib\maven\repository\org\hamcrest\hamcrest\2.2\hamcrest-2.2.jar;D:\dev\lib\maven\repository\org\junit\jupiter\junit-jupiter\5.8.2\junit-jupiter-5.8.2.jar;D:\dev\lib\maven\repository\org\junit\jupiter\junit-jupiter-api\5.8.2\junit-jupiter-api-5.8.2.jar;D:\dev\lib\maven\repository\org\opentest4j\opentest4j\1.2.0\opentest4j-1.2.0.jar;D:\dev\lib\maven\repository\org\junit\platform\junit-platform-commons\1.8.2\junit-platform-commons-1.8.2.jar;D:\dev\lib\maven\repository\org\apiguardian\apiguardian-api\1.1.2\apiguardian-api-1.1.2.jar;D:\dev\lib\maven\repository\org\junit\jupiter\junit-jupiter-params\5.8.2\junit-jupiter-params-5.8.2.jar;D:\dev\lib\maven\repository\org\junit\jupiter\junit-jupiter-engine\5.8.2\junit-jupiter-engine-5.8.2.jar;D:\dev\lib\maven\repository\org\junit\platform\junit-platform-engine\1.8.2\junit-platform-engine-1.8.2.jar;D:\dev\lib\maven\repository\org\mockito\mockito-core\4.0.0\mockito-core-4.0.0.jar;D:\dev\lib\maven\repository\net\bytebuddy\byte-buddy\1.11.22\byte-buddy-1.11.22.jar;D:\dev\lib\maven\repository\net\bytebuddy\byte-buddy-agent\1.11.22\byte-buddy-agent-1.11.22.jar;D:\dev\lib\maven\repository\org\objenesis\objenesis\3.2\objenesis-3.2.jar;D:\dev\lib\maven\repository\org\mockito\mockito-junit-jupiter\4.0.0\mockito-junit-jupiter-4.0.0.jar;D:\dev\lib\maven\repository\org\skyscreamer\jsonassert\1.5.1\jsonassert-1.5.1.jar;D:\dev\lib\maven\repository\com\vaadin\external\google\android-json\0.0.20131108.vaadin1\android-json-0.0.20131108.vaadin1.jar;D:\dev\lib\maven\repository\org\springframework\spring-core\5.3.23\spring-core-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-jcl\5.3.23\spring-jcl-5.3.23.jar;D:\dev\lib\maven\repository\org\springframework\spring-test\5.3.23\spring-test-5.3.23.jar;D:\dev\lib\maven\repository\org\xmlunit\xmlunit-core\2.8.4\xmlunit-core-2.8.4.jar com.intellij.rt.junit.JUnitStarter -ideVersion5 -junit5 @w@C:\Users\jkoog\AppData\Local\Temp\idea_working_dirs_junit.tmp @C:\Users\jkoog\AppData\Local\Temp\idea_junit.tmp -socket50031
22:18:00.335 [main] DEBUG org.springframework.test.context.BootstrapUtils - Instantiating CacheAwareContextLoaderDelegate from class [org.springframework.test.context.cache.DefaultCacheAwareContextLoaderDelegate]
22:18:00.342 [main] DEBUG org.springframework.test.context.BootstrapUtils - Instantiating BootstrapContext using constructor [public org.springframework.test.context.support.DefaultBootstrapContext(java.lang.Class,org.springframework.test.context.CacheAwareContextLoaderDelegate)]
22:18:00.366 [main] DEBUG org.springframework.test.context.BootstrapUtils - Instantiating TestContextBootstrapper for test class [com.example.demo.DemoApplicationTests] from class [org.springframework.boot.test.context.SpringBootTestContextBootstrapper]
22:18:00.373 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Neither @ContextConfiguration nor @ContextHierarchy found for test class [com.example.demo.DemoApplicationTests], using SpringBootContextLoader
22:18:00.376 [main] DEBUG org.springframework.test.context.support.AbstractContextLoader - Did not detect default resource location for test class [com.example.demo.DemoApplicationTests]: class path resource [com/example/demo/DemoApplicationTests-context.xml] does not exist
22:18:00.376 [main] DEBUG org.springframework.test.context.support.AbstractContextLoader - Did not detect default resource location for test class [com.example.demo.DemoApplicationTests]: class path resource [com/example/demo/DemoApplicationTestsContext.groovy] does not exist
22:18:00.376 [main] INFO org.springframework.test.context.support.AbstractContextLoader - Could not detect default resource locations for test class [com.example.demo.DemoApplicationTests]: no resource found for suffixes {-context.xml, Context.groovy}.
22:18:00.376 [main] INFO org.springframework.test.context.support.AnnotationConfigContextLoaderUtils - Could not detect default configuration classes for test class [com.example.demo.DemoApplicationTests]: DemoApplicationTests does not declare any static, non-private, non-final, nested classes annotated with @Configuration.
22:18:00.406 [main] DEBUG org.springframework.test.context.support.ActiveProfilesUtils - Could not find an 'annotation declaring class' for annotation type [org.springframework.test.context.ActiveProfiles] and class [com.example.demo.DemoApplicationTests]
22:18:00.446 [main] DEBUG org.springframework.context.annotation.ClassPathScanningCandidateComponentProvider - Identified candidate component class: file [D:\dev\workspace\IdeaProjects\demo\target\classes\com\example\demo\DemoApplication.class]
22:18:00.446 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Found @SpringBootConfiguration com.example.demo.DemoApplication for test class com.example.demo.DemoApplicationTests
22:18:00.513 [main] DEBUG org.springframework.boot.test.context.SpringBootTestContextBootstrapper - @TestExecutionListeners is not present for class [com.example.demo.DemoApplicationTests]: using defaults.
22:18:00.513 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Loaded default TestExecutionListener class names from location [META-INF/spring.factories]: [org.springframework.boot.test.mock.mockito.MockitoTestExecutionListener, org.springframework.boot.test.mock.mockito.ResetMocksTestExecutionListener, org.springframework.boot.test.autoconfigure.restdocs.RestDocsTestExecutionListener, org.springframework.boot.test.autoconfigure.web.client.MockRestServiceServerResetTestExecutionListener, org.springframework.boot.test.autoconfigure.web.servlet.MockMvcPrintOnlyOnFailureTestExecutionListener, org.springframework.boot.test.autoconfigure.web.servlet.WebDriverTestExecutionListener, org.springframework.boot.test.autoconfigure.webservices.client.MockWebServiceServerTestExecutionListener, org.springframework.test.context.web.ServletTestExecutionListener, org.springframework.test.context.support.DirtiesContextBeforeModesTestExecutionListener, org.springframework.test.context.event.ApplicationEventsTestExecutionListener, org.springframework.test.context.support.DependencyInjectionTestExecutionListener, org.springframework.test.context.support.DirtiesContextTestExecutionListener, org.springframework.test.context.transaction.TransactionalTestExecutionListener, org.springframework.test.context.jdbc.SqlScriptsTestExecutionListener, org.springframework.test.context.event.EventPublishingTestExecutionListener]
22:18:00.521 [main] DEBUG org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Skipping candidate TestExecutionListener [org.springframework.test.context.transaction.TransactionalTestExecutionListener] due to a missing dependency. Specify custom listener classes or make the default listener classes and their required dependencies available. Offending class: [org/springframework/transaction/interceptor/TransactionAttributeSource]
22:18:00.522 [main] DEBUG org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Skipping candidate TestExecutionListener [org.springframework.test.context.jdbc.SqlScriptsTestExecutionListener] due to a missing dependency. Specify custom listener classes or make the default listener classes and their required dependencies available. Offending class: [org/springframework/transaction/interceptor/TransactionAttribute]
22:18:00.522 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper - Using TestExecutionListeners: [org.springframework.test.context.web.ServletTestExecutionListener@72c28d64, org.springframework.test.context.support.DirtiesContextBeforeModesTestExecutionListener@6492fab5, org.springframework.test.context.event.ApplicationEventsTestExecutionListener@2c5529ab, org.springframework.boot.test.mock.mockito.MockitoTestExecutionListener@39a8312f, org.springframework.boot.test.autoconfigure.SpringBootDependencyInjectionTestExecutionListener@5f6722d3, org.springframework.test.context.support.DirtiesContextTestExecutionListener@2c532cd8, org.springframework.test.context.event.EventPublishingTestExecutionListener@294e5088, org.springframework.boot.test.mock.mockito.ResetMocksTestExecutionListener@51972dc7, org.springframework.boot.test.autoconfigure.restdocs.RestDocsTestExecutionListener@3700ec9c, org.springframework.boot.test.autoconfigure.web.client.MockRestServiceServerResetTestExecutionListener@2002348, org.springframework.boot.test.autoconfigure.web.servlet.MockMvcPrintOnlyOnFailureTestExecutionListener@5911e990, org.springframework.boot.test.autoconfigure.web.servlet.WebDriverTestExecutionListener@31000e60, org.springframework.boot.test.autoconfigure.webservices.client.MockWebServiceServerTestExecutionListener@1d470d0]
22:18:00.525 [main] DEBUG org.springframework.test.context.support.AbstractDirtiesContextTestExecutionListener - Before test class: context [DefaultTestContext@299321e2 testClass = DemoApplicationTests, testInstance = [null], testMethod = [null], testException = [null], mergedContextConfiguration = [WebMergedContextConfiguration@23fb172e testClass = DemoApplicationTests, locations = '{}', classes = '{class com.example.demo.DemoApplication}', contextInitializerClasses = '[]', activeProfiles = '{}', propertySourceLocations = '{}', propertySourceProperties = '{org.springframework.boot.test.context.SpringBootTestContextBootstrapper=true}', contextCustomizers = set[org.springframework.boot.test.context.filter.ExcludeFilterContextCustomizer@1b66c0fb, org.springframework.boot.test.json.DuplicateJsonObjectContextCustomizerFactory$DuplicateJsonObjectContextCustomizer@7dc19a70, org.springframework.boot.test.mock.mockito.MockitoContextCustomizer@0, org.springframework.boot.test.web.client.TestRestTemplateContextCustomizer@7dc3712, org.springframework.boot.test.autoconfigure.actuate.metrics.MetricsExportContextCustomizerFactory$DisableMetricExportContextCustomizer@21be3395, org.springframework.boot.test.autoconfigure.properties.PropertyMappingContextCustomizer@0, org.springframework.boot.test.autoconfigure.web.servlet.WebDriverContextCustomizerFactory$Customizer@50f6ac94, org.springframework.boot.test.context.SpringBootTestArgs@1, org.springframework.boot.test.context.SpringBootTestWebEnvironment@12d4bf7e], resourceBasePath = 'src/main/webapp', contextLoader = 'org.springframework.boot.test.context.SpringBootContextLoader', parent = [null]], attributes = map['org.springframework.test.context.web.ServletTestExecutionListener.activateListener' -> true]], class annotated with @DirtiesContext [false] with mode [null].

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::               (v2.6.13)

2022-11-07 22:18:00.778  INFO 15804 --- [           main] com.example.demo.DemoApplicationTests    : Starting DemoApplicationTests using Java 11.0.5 on jkoogi-HP with PID 15804 (started by jkoog in D:\dev\workspace\IdeaProjects\demo)
2022-11-07 22:18:00.779  INFO 15804 --- [           main] com.example.demo.DemoApplicationTests    : No active profile set, falling back to 1 default profile: "default"
2022-11-07 22:18:01.890  INFO 15804 --- [           main] com.example.demo.DemoApplicationTests    : Started DemoApplicationTests in 1.33 seconds (JVM running for 2.15)

Process finished with exit code 0
</div>
</details>


--- 

[함께 해봐요 1-1] application.properties 설정하기

* 애플리케이션의 실행할 포트를 설정 (기본 포트는 8080)
  - 80포트는 url 뒤에 포트 번호를 생략
  - 애플리케이션의 이름설정
  - @Value 어노테이션을 통해 참조가

* 어노테이션 - 주석이라는 사전적 의미
  - JDK5부터 등장
  - 메타데이터(데이터를 위한 데이터)
  - 다양한 용도(컴파일러에게 정보제공, 실행시 별도처리 등)
* 애플리케이션 설정 파일을 만드는 다른 방법
  - application.yml 파일을 사용
  - 들여쓰기를 통해 설정 값들을 계층 구조로 관리(가독성을 향상)
  - 문법이 좀 더 엄격.
  > 콜론 다음에 값을 쓸 때 공백이 한 칸 필수

--- 

### 1.4.4 Hello World 출력하기
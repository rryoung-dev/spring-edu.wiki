Welcome to the spring-edu wiki!


2019년 6월 25일~28일 
spring 교육 

***

교육자료 다운로드 
https://github.com/soongon/spring-201906

pom.xml에 소스코드가 변경되면 자동으로 반영되도록 devtool 옵션을 설정해놓으면 좋음 

***
6월 26일(수)
Layered Architecture 
기능설계 requirement
화면설계 GUI 
Data설계

Controller - Service - Dao(repository) 
data는 데이터의 무결성이 보장됨 - 관계형 DB 
 
Controller 는 Service 만 호출하는 정도의 복잡도를 가짐 
DAO - Data Access Object : DB접근 method만 다룸/ Spring에서는 repository라고 함 

StackOverflow 사이트 참조 

REST API 테스트 
CURL, POSTMAN 

@RestController

응답 JSP -> Client에서는 html로 받음 
서버에서 JSP  
JSP는 서버 템플릿 기술 - 결과를 html로 

Spring MVC 
dispatcher servlet - 요청 분석 → url과 관련된 controller를 실행해줌 

토비의 스프링 

전자정부프레임워크는 
service는 interface와 impl 분리
dao는 분리 X 권장 



REST architecture 
Server에서 jsp를 던지면 안됨(종속됨). 서버는 restful하게 만들어야 함 

SOAP 방식은 요청할때 http body에다가 xml 형식으로 보냄 
REST 방식은 

대량의 데이터를 전송하는 방식에서는 xml이 부적합함 
http는 text base로 
data가 바이너리 이면 text로 인코딩해서 보냄 

xml보다는 json 데이터 포맷을 쓰자 라는 움직임이 나타남 
javascript의 object를 만드는 문법이 JSON임 

2009년 웹표준
http 1.1 
Roy Fielding 이라는 사람이 만듦 


MyBatis 
database 연동 framework


MariaDB 설치
db client tool - toad, orange 
***
6월 27일 

* mariadb 설치
* db client 설치 - toad, datagrip(30일 freeware)

* https://mvnrepository.com/
* mariadb jdbc 설치
* MyBatis 
* application.properties 설정 
* infrastructure as code



resource -> mapper folder 생성 
xml 에 mapper 설정 
www.mybatis.org

테스트 할때 MockMVC 사용 

Logging
log4j 2
logback 사용 추세 .. 성능때문에 
spring에는 log4j가 default
slf4j - logging 표준 인터페이스 
spring boot는 logback 사용 


***
6월28일 금요일
에러처리 Exception Handling
layered Architecture 
* 요청순서 
Request -> Controller -> Service -> Dao -> MyBatis(sqlSession) -> DB
* 에러가 발생되면 에러객체가 생성되어 Client까지 전달됨 
* 에러 처리 방법
1. 에러 발생시 즉시 처리
2. 한 군데 모아서 처리 
* Spring에서는 Global Exception 처리 : Controller 앞부분에서 예외 처리 
@ControllerAdvice
@ExceptionHandling


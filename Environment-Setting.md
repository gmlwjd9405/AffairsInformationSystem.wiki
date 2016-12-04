db연동을 위한 라이브러리 3개
mysql-connector-java -> driver 이용
commons-dbcp -> basic data source 이용,  pool 자동 다운됨
spring-jdbc -> jdbc template 이용
+
context설정이 안된 경우 ~

beans.xml에 datasource를 bean(basicdatasource클래스)으로 등록

connection 설정을 위한 파라미터 값 정의

파라미터 값을 placeholder에서 얻어오기 위해 beans.xml의 context에서 설정(props의 위치지정) 후 jdbc.properties에 값 저장


<dao> coursedao 일반적으로 틀에 박힌 코드!
dao의 db접근을 위한 interface제공하는 역할(내가 작성. 원하는 작업에 대한 sql문) 
외부에서 dao메서드 호출함

jdbc template(적절한 data source(interface)를 setter를 통해 di)를 활용하여 결과를 리턴해줌

메서드를 통해 sql문으로 실제 db접근
String sqlStatement = sql
jdbcTemplate.queryForObject( sqlStatement, TYPE) : 하나의 객체로 리턴받음

beans.xml에 coursedao를 bean으로 등록
=> coursedao 클래스 앞에 @component로 제거 가능 
어떤 패키지를 스캔할지 설정이 필요
beans.xml의 comtext에서 context:component-scan추가 후 해당 패키지 위치 지정
+
coursedao에 datasource를 di하기 위해 beans.xml에서 courcedao에 property element추가
name=dataSource -> setDatasource를 호출하여 di해준다.
ref=dataSource -> di할 data source의 bean id
=> @Autowired로 제거 가능 dataSource타입에 맞는 bean을 찾아서 자동으로 di해줌 
autowired사용을 위한 annotation활성화 설정이 필요
beans.xml의 comtext에서 context:annotation-config추가

<model> course
하나의 record를 읽어서 하나의 객체로 가져와야 함

<main> 
spring container 만들기
courcedao를 getbean(타입 캐스팅 필요)으로 얻어온 후 dao의 메서드 호출




OfferMapper implements RowMapper

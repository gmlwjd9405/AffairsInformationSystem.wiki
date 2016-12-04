# C(controller)
## * CourseController.java
* login에 대한 server의 처리
- 이용자가 입력한 id, password값을 request로 넘겨받음
- CustomerService에 login이 가능한 이용자인지 확인
- 해당 정보가 일치하면 로그인 가능 --id넘겨줌--> loginSuccess page
- 해당 정보가 없으면 로그인 불가능 --customer넘겨줌--> loginFail page

## * HomeController.java
* register에 대한 server의 처리
- 이용자가 입력한 id, password, name, gender, email로 넘겨받음
- 해당 정보로 회원가입 
 1. CustomerService의 Map에 이용자 추가
 2. --customer넘겨줌--> registerSuccess page
- 해당 정보 중 하나라도 입력되지 않거나 로그인 아이디가 중복인 경우 회원가입 불가능 --> reagisterFail page



# Service
## * CourseService.java
* login에 대한 server의 처리



## DAO
### * CourseDAO.java
* login에 대한 server의 처리

### * CourseMapper.java
* login에 대한 server의 처리


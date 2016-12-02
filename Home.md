# Welcome to the AffairsInformationSystem wiki!
: This is the home page for affairs information system
## M(model)
### * Course.java
* 학사 정보
- id, password, name, gender, email에 대한 정보를 가짐



## V(view)
### * course.jsp
* main 화면
- 이용자가 login과 register를 선택하여 해당 page로 이동

### * coursePerSemester.jsp
* login 화면
- id, password를 입력
- login(submit)누르면 -> doLogin(controller)호출

### * creditDetails.jsp
* login Fail 화면
- Login Failed: ${넘겨받은 id} is not present.
- *Enter all required information! OR *The details you entered were not found in our system! 출력
- 이용자가 go to home page 클릭 시 --> index page

### * home.jsp
* login Success 화면
- ${넘겨받은 customer.name} logged in successfully.
- 이용자가 go to home page 클릭 시 --> index page

### * registerFail.jsp
* register 화면
- id, password, name, gender, email를 입력
- register(submit)누르면 -> doRegister(controller)호출

### * registerForCourse.jsp
* register Fail 화면
- Register Failed
- *Enter all required information! OR *Username already taken! 출력
- 이용자가 go to home page 클릭 시 --> index page

### * registerSuccess.jsp
* register Success 화면
- Your registered successfully.
- ${넘겨받은 customer} 정보들을 출력
- 이용자가 go to home page 클릭 시 --> index page

### * registrationDetails.jsp
* error 화면
- 이용자가 go to home page 클릭 시 --> index page

### * subjectListPerSemester.jsp
* error 화면
- 이용자가 go to home page 클릭 시 --> index page



## C(controller)
### * CourseController.java
* login에 대한 server의 처리
- 이용자가 입력한 id, password값을 request로 넘겨받음
- CustomerService에 login이 가능한 이용자인지 확인
- 해당 정보가 일치하면 로그인 가능 --id넘겨줌--> loginSuccess page
- 해당 정보가 없으면 로그인 불가능 --customer넘겨줌--> loginFail page

### * HomeController.java
* register에 대한 server의 처리
- 이용자가 입력한 id, password, name, gender, email로 넘겨받음
- 해당 정보로 회원가입 
 1. CustomerService의 Map에 이용자 추가
 2. --customer넘겨줌--> registerSuccess page
- 해당 정보 중 하나라도 입력되지 않거나 로그인 아이디가 중복인 경우 회원가입 불가능 --> reagisterFail page



## Service
### * CourseService.java
* login에 대한 server의 처리



## DAO
### * CourseDAO.java
* login에 대한 server의 처리

### * CourseMapper.java
* login에 대한 server의 처리


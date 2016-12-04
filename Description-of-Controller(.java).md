# Welcome to the AffairsInformationSystem wiki!
: This is the home page for affairs information system
## M(model)
### * Course.java
* 학사 정보
- year, semester, code, division, credit에 대한 정보를 가짐
- 새로운 과목을 수강신청할 때 code를 입력하는 데 필요한 제약조건 존재
  1. `@Size(min=7, max=7, message="The Code Number must be 7 chars")`
  2. `@NotEmpty(message="The Code Number Cannot Be Empty")`

## V(view)
### * home.jsp
* main 화면
- 이용자가 원하는 목록 선택하여 해당 page로 이동 
- =>`<a href="${pageContext.request.contextPath}/course"> 1) Show all Courses </a>`
- ***목록 정보***
  1. 1) Show all Courses
  2. 2) Inquiry course credits per semester - 2') Credit details
  3. 3) Credit details 
  4. 4) Register for a course 
  5. 5) Registration details </a>

### * course.jsp
* 수강했던 모든 과목 출력 화면
- ***목록 정보: *** 
  1) Show all Courses
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${course}**로 넘겨받은 내용을 forEach로 반복하며 수강했던 모든 과목에 대한 정보를 출력한다.
- go home 누르면 -> home.jsp 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

### * coursePerSemester.jsp
* 학기별 수강했던 과목과 수강 학점 출력 화면
- ***목록 정보: ***  2) Inquiry course credits per semester
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${coursePerSemester}"**로 넘겨받은 내용을 출력한다.
- 학기별 수강했던 과목의 상세 정보를 보기 위해 details 누르면 
- => 선택한 학기의 정보로 year과 semester를 /subjectListPerSemester 로 보낸다.
- =>`<a href="${pageContext.request.contextPath}/subjectListPerSemester?year=${coursePerSemester.year}&semester=${coursePerSemester.semester}"> details </a>`
- go home 누르면 -> home.jsp 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

### * creditDetails.jsp
* 학기별 수강했던 과목에 대한 상세한 정보 출력 화면
- ***목록 정보: ***  2') Credit details
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${creditDetails}", ${totalCredits}**로 넘겨받은 내용을 출력한다.
- => ${creditDetails.division} 👍 :
${creditDetails.division}- =>`<a href="${pageContext.request.contextPath}/subjectListPerSemester?year=${coursePerSemester.year}&semester=${coursePerSemester.semester}"> details </a>`
- go home 누르면 -> home.jsp 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`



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


***
# V(view)
## home.jsp
* main 화면
- 이용자가 원하는 목록 선택하여 해당 page로 이동 
- => ex. `<a href="${pageContext.request.contextPath}/course"> 1) Show all Courses </a>`
- ***목록 정보***
  1. 1) Show all Courses
  2. 2) Inquiry course credits per semester - 2') Subject Details Per Semester
  3. 3) Credit details 
  4. 4) Register for a course  - 4') Success,  4") Fail
  5. 5) Registration details

## course.jsp
* 수강했던 모든 과목 출력 화면
- ***목록 정보*** : 1) Show all Courses
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${course}**로 넘겨받은 내용을 forEach로 반복하며 수강했던 모든 과목에 대한 정보를 출력한다.
- go home 누르면 -> /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

## coursePerSemester.jsp
* 학기별 이수 학점 출력 화면
- ***목록 정보*** : 2) Inquiry course credits per semester
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${coursePerSemester}"**로 넘겨받은 내용을 출력한다.
- 학기별 수강했던 과목리스트를 보기 위해 details 누르면 
- => 선택한 학기의 정보로 year과 semester를 /subjectListPerSemester 로 보낸다. 
- =>`<a href="${pageContext.request.contextPath}/subjectListPerSemester?year=${coursePerSemester.year}&semester=${coursePerSemester.semester}"> details </a>`
- go home 누르면 /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

## subjectListPerSemester.jsp
* 학기별 수강했던 교과목 리스트에 대한 상세한 정보 출력 화면
- ***목록 정보*** : 2') Subject Details Per Semester
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${subjectListPerSemester}"**로 넘겨받은 내용을 출력한다.
- back 누르면 -> /coursePerSemester 호출
- =>`<a href="${pageContext.request.contextPath}/coursePerSemester"> back </a>`
- go home 누르면 /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

## creditDetails.jsp
* 이수 구분별 학점 내역과 총 이수 학점 출력 화면
- ***목록 정보*** : 3) Credit details
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${creditDetails}", ${totalCredits}**로 넘겨받은 내용을 출력한다.
- => ${creditDetails.division} : 해당 학기의 이수 구분
- => ${creditDetails.credit} : 이수 구분별 학점 내역
- => ${totalCredits} : 총 이수 학점
- =>`<a href="${pageContext.request.contextPath}/subjectListPerSemester?year=${coursePerSemester.year}&semester=${coursePerSemester.semester}"> details </a>`
- go home 누르면 /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`


## registerForCourse.jsp
*  2017년 1학기 수강 신청하기 화면
- ***목록 정보*** : 4) Register for a course 
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${courseInfoList}"**로 넘겨받은 내용을 forEach로 반복하며 출력한다.
- => 2017년 1학기에 개설된 모든 과목 출력
- code 입력 시 제약사항 체크
- =>`<sf:form method="get" action="${pageContext.request.contextPath}/doRegister" modelAttribute="course">`
- =>`<td Class="errorMsg"><sf:errors path="code"></sf:errors></td>`
- Register(submit)누르면 -> /doRegister 호출
- =>`<sf:form method="get" action="${pageContext.request.contextPath}/doRegister" modelAttribute="course">`
- go home 누르면 -> /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

## registerSuccess.jsp
* 수강 신청에 대한 성공 처리 화면
- ***목록 정보*** : 4') Success
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${message}"**로 넘겨받은 내용을 출력한다.
- register again누르면 -> /registerForCourse호출
- =>`<a href="${pageContext.request.contextPath}/registerForCourse"> register again </a>`
- show my registration누르면 -> /registrationDetails호출
- =>`<a href="${pageContext.request.contextPath}/registerForCourse"> show my registration </a>`
- go home 누르면 -> /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`

## registerFail.jsp
* 수강 신청에 대한 실패 처리 화면
- ***목록 정보*** : 4') Fail
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${message}"**로 넘겨받은 내용을 출력한다.
- .. registerSuccess.jsp와 동일하게 처리


## registrationDetails.jsp
* 나의 2017년 1학기 수강 신청 내역 출력 화면
- ***목록 정보*** : 5) Registration details
- Controller...에서 이 jsp로 내용을 넘겨준다.
- **items="${registrationDetails}"**로 넘겨받은 내용을 forEach로 반복하며 출력한다.
- => 내가 수강신청한 과목의 정보들을 출력
- code 입력 시 제약사항 체크
- register again누르면 -> /registerForCourse호출
- =>`<a href="${pageContext.request.contextPath}/registerForCourse"> register again </a>`
- go home 누르면 -> /home 호출
- =>`<a href="${pageContext.request.contextPath}"> go home </a>`







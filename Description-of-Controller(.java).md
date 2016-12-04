# C(controller)

##  HomeController.java
* home에 대한 server의 처리
- @RequestMapping(value = "/", method = RequestMethod.GET)
- => .jsp에서 ${pageContext.request.contextPath}로 요청이 들어오면 **home.jsp**를 호출한다.

##  CourseController.java
* home에서의 사용자 요청에 대한 server의 처리
- CourseService를 통해 business logic을 처리한다.

### 1. @RequestMapping("/course")
- 수강했던 모든 과목인 List<Course> course를 courseService.getCurrent();로 얻어낸다.
- 이것을 "course"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- course.jsp를 호출한다.

### 2. @RequestMapping("/coursePerSemester")
- 학기별 이수 학점에 대한 List<Course> coursePerSemester를 courseService.getCoursePerSemester();로 얻어낸다.
- 이것을 "coursePerSemester"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- coursePerSemester.jsp를 호출한다.

### 3. @RequestMapping("/subjectListPerSemester")
- 이 URL을 호출한 곳에서 int year, int semester의 값을 받는다.
- 이 값을 이용하여 학기별 수강했던 교과목에 대한 List<Course> subjectListPerSemester를 courseService.subjectListPerSemester();로 얻어낸다.
- 이것을 "subjectListPerSemester"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- subjectListPerSemester.jsp를 호출한다.

### 4. @RequestMapping("/creditDetails")
- 이수 구분별 학점 내역에 대한 List<Course> creditDetails를 courseService.getCreditsDetails();로 얻어낸다.
- 이것을 "creditDetails"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- 총 이수 학점에 대한 int totalCredits를 courseService.getSumCredit();로 얻어낸다.
- 이것을 "totalCredits"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- creditDetails.jsp를 호출한다.

### 5. @RequestMapping("/registerForCourse")
- 2017년 1학기에 개설된 모든 과목을 HaspMap에 저장해두고 이것을 다시 ArrayList에 저장한다.
- 2017년 1학기에 개설된 모든 과목에 대한 멤버 변수 ArrayList<Course> courseInfoList_2017_1를 "courseInfoList"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- 또한 새로 수강신청하기 위해 빈 Course객체를 생성하여 Model에 넣어 view에 넘겨준다.
- registerForCourse.jsp를 호출한다.


### 6. @RequestMapping("/doRegister")
- 사용자가 2017년 1학기 수강신청을 위해 입력한 code에 대한 에러처리를 한다.
- -> `public String doRegister(Model model, @Valid Course course, BindingResult result)` 제약조건을 확인할 인자에 @Valid의 annotation을 달아준다.
- -> `if (result.hasErrors()) {
			System.out.println("Form data does not validate");
			List<ObjectError> errors = result.getAllErrors();
		        for (ObjectError error : errors) {
				System.out.println(error.getDefaultMessage());
			}
			return "registerForCourse";
		}`

		
		


- 1. 수강 신청 성공
- -> `model.addAttribute("message", "If you want to show your successful result, then click /'show my registration/'");`
- -> 위와 같이 "message"를 Model에 넣어 view에 넘겨준다.
- -> registerSuccess.jsp를 호출한다.

- 2. 수강 신청 실패
- 1) 이미 신청한 과목 코드를 입력한 경우
- -> `model.addAttribute("message", "You already registered this code");`
- -> 위와 같이 "message"를 Model에 넣어 view에 넘겨준다.
- -> registerFail.jsp를 호출한다.
- 2) 2017-1에 개설되지 않은 과목 코드를 입력한 경우
- -> `model.addAttribute("message", "This course is not offer this semester");`
- -> 위와 같이 "message"를 Model에 넣어 view에 넘겨준다.
- -> registerFail.jsp를 호출한다.

### 7. @RequestMapping("/registrationDetails")
- 내가 수강 신청한 모든 과목인 List<Course> registrationDetails를 courseService.getRegistrationDetails();로 얻어낸다.
- 이것을 "registrationDetails"라는 key id로 Model에 넣고 이 Model을 view에 넘겨준다.	
- registrationDetails.jsp를 호출한다.
	




# Service
##  CourseService.java
* CourseDAO의 메서드를 호출하여 적절한 결과값을 얻어옴



# DAO
##  CourseDAO.java
- ex. `return jdbcTemplateObject.queryForObject(sqlStatement, new Object[] { year }, new CourseMapper());`
- sql문을 통해 DB에서 적절한 값을 얻어 온다.

##  CourseMapper.java
- 
public class CourseMapper implements RowMapper<Course> {

	public Course mapRow(ResultSet resultSet, int rowNum) throws SQLException {
		Course course = new Course();
		course.setYear(resultSet.getInt("year")); 
		course.setSemester(resultSet.getInt("semester"));
		course.setCode(resultSet.getString("code"));
		course.setSubject(resultSet.getString("subject"));
		course.setDivision(resultSet.getString("division"));
		course.setCredit(resultSet.getInt("credit"));

		return course;
	}

}
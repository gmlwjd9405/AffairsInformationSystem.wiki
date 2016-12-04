# Welcome to the AffairsInformationSystem wiki!
: This is the home page for affairs information system
## M(model)
### * Course.java
* 학사 정보
- year, semester, code, division, credit에 대한 정보를 가짐
- 새로운 과목을 수강신청할 때 code를 입력하는 데 필요한 제약조건 존재
  1. `@Size(min=7, max=7, message="The Code Number must be 7 chars")`
  2. `@NotEmpty(message="The Code Number Cannot Be Empty")`
## Code Convention

### CheckStyle 적용

- **네이버 코딩 컨벤션 사용**

[intelliJ, Checkstyle 과 formatter 셋업하기](https://juneyr.dev/checkstyle)

[캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)

[InteliJ 네이버 Java 코딩 컨벤션 적용하기 + Checkstyle](https://bestinu.tistory.com/64)



## 네이밍 규칙

---

- 클래스 : **UpperCamelCase,** and·or와 같은 접속사를 사용하지 않고 25자 내외로 작성
- 메서드 : **lowerCamelCase**
- 변수 : **lowerCamelCase**
- DB 테이블: **lower_snake_case**
- 패키지: **kebab-case**
- ENUM, 상수: **Upper_snake_case** ex) ERROR_CODE
- 컬렉션(Collection): **컬렉션을 명시**한다.
- LocalDateTime: 접미사에 **Time**을 붙인다. ex) currentDateTime
- LocalDate: 접미사에 **Date**를 붙인다. ex) todayDate



## 메소드 명

---

- 메서드 규칙 : **lowerCamelCase**
- 메서드가 하는 역할을 자세하게 설명하기!
- get/set 남발 금지 🥲🥲

### Controller : `접두사 + 도메인`

- getProject : 단 건 상세 조회 유형
- getProjectList : 목록 조회 유형
- addProject : 등록 유형
- modifyProject : 수정 유형
- removeProject : 삭제 유형

### Service : `접두사 + 도메인`

- getProject : 단 건 상세 조회 유형
- getProjectList : 목록 조회 유형
- addProject : 등록 유형
- modifyProject : 수정 유형
- removeProject : 삭제 유형

### 팩토리 메서드 명명 규칙

- `from` : 하나의 매개 변수를 받아서 객체를 생성
- `of` : 여러개의 매개 변수를 받아서 객체를 생성
- `toEntity()` : DTO에서 엔티티를 만들때 사용

### Boolean 값 반환 메서드명 기준

- `isNumber()` : 맞는지 틀린지 체크
- `hasData()` : 가지고 있는지 체크
- `canOrder()` : 할 수 있는지 체크

### Reference

[좋은 코드를 위한 자바 메서드 네이밍](https://tecoble.techcourse.co.kr/post/2020-04-26-Method-Naming/)

[Java static code analysis: The members of an interface or class declaration should appear in a pre-defined order](https://rules.sonarsource.com/java/RSPEC-1213/)

[Spring Convention](https://www.notion.so/Spring-Convention-93c685e4fee34075889da3d42ad95a6f?pvs=21)


## Entity 
---

```java
@Entity
@Table(name = "member")
@Getter
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Member extends BaseEntity {
	
	@Id
	@GeneratedValue
	@Column(name = "study_id")
	private Long id;

	@Column(name = "username")
	private String username;

  @Column(name = "name")
	private String name;
}
```


### 엔티티 내부 선언 순서

1. 클래스 변수 (static)
2. 인스턴스 변수
3. 생성자
4. 메서드 ( public method를 위에, private method를 아래에 배치)

**참고** : https://rules.sonarsource.com/java/RSPEC-1213/

### Reference

[JPA 선호하는 패턴 - Yun Blog | 기술 블로그](https://cheese10yun.github.io/jpa-preference/)


### 디렉토리 설정

---

- **global**
    - 전체적인 프로그램에 영향을 주는 설정 파일 등을 포함한다.
    - 역할에 따라 패키지로 구분한다. (util, config, constant …)

```markdown
dnd
├── main
|    | 
|    ├── user
|    |    ├── domain
|    |    |     ├── User.class
|    |    |     ├── UserStatus.class    
|    |    |     └── UserRepository.class
|    |    |
|    |    |── dto
|    |    |    ├── request  
|    |    |    |      └── UserRequest.class   
|    |    |    └── response
|    |    |           └── UserResponse.class
|    |    |
|    |    ├── presentation
|    |    |       └── UserController.class
|    |    |
|    |    └── application
|    |            └── UserService.class
|    |    
|    └──  global
|          ├── config
|          |      └── WebConfig.class
|          ├── util
|          |
|          ├── response
|          |     ├── ApiResponse.class
|          |     └── ErrorResponse.class
|          |
|          └── error 
|                ├── ErrorCode.class 
|                └── ControllerAdvice.class
├── resource
│      ├── static
│      ├── templates
│      ├── application.yml
│      └── application-dev.properties
│      
└── DndApplication.class
```

## URL

---

URL은 RESTful API 설계 가이드에 따라 작성

- HTTP Method로 구분할 수 있는 get, put 등의 행위는 url에 표현하지 않는다.
- 마지막에 `/` 를 포함하지 않는다.
- `_(underbar)` 대신 `-(dash)`를 사용한다.
- 소문자를 사용한다.
- 확장자는 포함하지 않는다.
- /members (자원을 복수형으로 표현)
- 전달하고자 하는 자원의 명사를 사용하되, 컨트롤 자원을 의미하는 경우 예외적으로 동사를 허용한다.
    - [`http://api.college.com/course/write`](http://api.college.com/course/write) : POST
    - [`http://api.example.com/cart-management/users/{id}/cart/checkout`] : HTTP Method에 포함되어있지 않은 동작인 경우 동사를 사용
- 메서드와 URI를 일관성 있게 사용하기
    
    ex) `join()` : /api/v1/members/`join` 
    

### Reference

[웹 API 디자인 모범 사례 - Azure Architecture Center](https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design)
## 📋 Directory Convention

- **domain**
    - Entity, Enum, Repository를 관리한다.
- **dto**
    - 요청,응답에 사용되는 DTO들을 관리한다.
- **presentation**
    - 클라이언트와의 통신을 담당하는 Controller를 관리한다.
- **applicaiton**
    - 비즈니스 로직을 담당하는 Service를 관리한다.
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
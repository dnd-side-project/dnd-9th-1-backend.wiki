## 📋 REST API Convention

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
    

### ✅ Reference

- 🔗[웹 API 디자인 모범 사례 - Azure Architecture Center](https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design)
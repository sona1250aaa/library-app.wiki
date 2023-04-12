# User
+ 도서관 사용자를 등록 할 수 있어야 한다.
  + HTTP Method: POST
  + HTTP Path: /user
  + HTTP Body: JSON
    + ex) {"name": String (null 불가능),
          "age" : Integer
         } 
  + 결과 반환 x (HTTP.Status =200 OK)
+ 도서관 사용자 조회
  +  HTTP Method: GET
  +  HTTP Path: /user
  +  HTTP Body: JSON
    + ex) ex) { "id":  Long,
          "name": String (null 불가능),
          "age" : Integer
         } 


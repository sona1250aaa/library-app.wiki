# User
+ 도서관 사용자를 등록 할 수 있어야 한다.
  + HTTP Method: POST
  + HTTP Path: /user
  + HTTP Body: JSON
     {"name": String (null 불가능),
          "age" : Integer
         } 
  + 결과 반환 x (HTTP.Status =200 OK)

+ 도서관 사용자 조회
  + HTTP Method: GET
  + HTTP Path: /user
  + 쿼리: 없음
  + 결과반환  
         [{ "id":  Long,
          "name": String (null 불가능),
          "age" : Integer
         }] 

+ 도서관 사용자 이름을 업데이트 할 수 있어야 한다.
  + HTTP Method: PUT
  + HTTP Path: /user
  + HTTP Body: (JSON)  
         [{ "id":  Long,
          "name": String (변경해야 하는 이름이 들어온다),
         }] 
         
+ 도서관 사용자를 삭제 할 수 있어야 한다.
  + HTTP Method: DELETE
  + HTTP Path: /user
  + 쿼리:
    + 문자열 name(삭제되어야 하는 사용자의 이름)
  + 결과반환 x(HTTP Status 200 ok)

# Book
+ 도서관에 책을 등록할 수 있다.
  + HTTP Method: POST
  + HTTP Path: /book
  + HTTP Body: (JSON)
         [{ "name": String //책의 이름
         }] 
  + 결과반환 x(HTTP Status 200 ok)

+ 사용자가 책을 빌릴 수 있고 다른 사용자가 해당 책을 대여 했으면, 대여 불가능
  + HTTP Method: POST
  + HTTP Path: /book/loan
  + HTTP Body: (JSON)
         [{ "userName": String //대여유저의 이름
            "bookName": String //책의 이름      
         }] 
  + 결과반환 x(HTTP Status 200 ok)

+ 사용자가 빌린 책을 반납 할 수 있어야 한다
  + HTTP Method: PUT
  + HTTP Path: /book/return
  + HTTP Body: (JSON)
         [{ "userName": String //대여유저의 이름
            "bookName": String //책의 이름      
         }] 
  + 결과반환 x(HTTP Status 200 ok)











***
<div align="center"><img src="https://user-images.githubusercontent.com/39892463/50344785-d4ba5200-056f-11e9-9630-4ee0e01c81b5.png" width="50%"></div>
<p>　</p>
<p>　</p>
<p>　</p>



<p>　</p>

<div align="center">

> # **HTTP Request / Response**

</div>
<p>　</p>
<div align="center"><img src="https://user-images.githubusercontent.com/39892463/50375607-6cd53b80-0643-11e9-83d4-3f715a530f8e.jpg" width="50%"></div>

<p>　</p>

HTTP에서 교환하는 정보를 HTTP메시지,  
Client가 Server로 요청하는 HTTP메시지를 Request 메시지,  
Server가 Client로 응답하는 HTTP메시지를 Response메시지 라고 합니다.
<p>　</p>

> 리퀘스트 송신

`GET /index.html HTTP/1.1`  
`HOST: www.naver.com`

= HTTP/1.1버전의 프로토콜로 GET 방식으로 HOST가 www.naver.com 인 곳에서 index.html을 요청한다. 

<p>　</p>

> 리스폰스 송신

`HTTP/1.1 200 OK`  
`Date: Mon, 24 Dec 2018 06:50:15 GMT`  
`Content-Length: 362`  
`Content_Type: text/html`  
`<html>`  
`...`  

= HTTP/1.1버전의 프로토콜이며, Request에 대한 처리 메시지는 200 이다. 다시말해 OK 이다.  
내가 전달할 메시지는 2018년 12월 24일 월요일 6시50분15초에 만들어 졌으며  
내용의 길이는 362이고 내용은 text/html 타입이다.  
보낼 내용은 <html> ... 이다.  


<p>　</p>

### Client

> Request 요청

<img src="https://user-images.githubusercontent.com/39892463/50423235-26c3e600-0896-11e9-8791-6173572edd9c.PNG"> 　　　　　　　　
<img src="https://user-images.githubusercontent.com/39892463/50422889-05f99180-0892-11e9-857f-9e9215ebc54b.PNG">


  
<p>　</p>

> Response 수신
<img src="https://user-images.githubusercontent.com/39892463/50422902-3ccfa780-0892-11e9-92c0-6c3491d4f0f7.PNG">
<img src="https://user-images.githubusercontent.com/39892463/50423049-84a2fe80-0893-11e9-858f-32136e820fbd.PNG">
Response{protocol=http/1.1, code=200, message=OK, url=http://jsonplaceholder.typicode.com/posts?userId=1}
<p>　</p>

Android Client에서 직접 jsonplaceholder.typicode.com 이라는 Server에 GET 방식의 코드를 작성해보았습니다.  
Response Log에서 프로토콜버전과 리퀘스트처리 결과를 나타내는 상태코드가 정상적으로 확인 되었음을 볼 수 있었습니다.

<p>　</p>
<p>　</p>

### HTTP 메소드

<div align="center">
<img src="https://user-images.githubusercontent.com/39892463/50423504-ca62c580-0899-11e9-92ab-59fbdf0ee028.PNG">
</div>






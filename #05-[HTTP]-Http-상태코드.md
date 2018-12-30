
***
<div align="center"><img src="https://user-images.githubusercontent.com/39892463/50344785-d4ba5200-056f-11e9-9630-4ee0e01c81b5.png" width="50%"></div>
<p>　</p>
<p>　</p>
<p>　</p>

# 상태 코드

> 상태코드란?
 * 클라이언트가 HTTP Request를 보낸 결과,  
즉 서버가 정상적으로 처리되었는지 아니면 에러가 발생했는지를 알려주는게 HTTP 상태코드입니다.

<p>　</p>

> 상태코드 클래스  

|상태| 클래스| 설명| 
|:-------:|:-------:|:------| 
|1XX|Infomational|리퀘스트를 받아들여 처리중
|2XX|Success|리퀘스트를 정상적으로 처리 했음
|3XX|Redirection|리퀘스트를 완료하기 위해서 추가 동작이 필요
|4XX|Client Error|서버는 리퀘스트 이해 불가능
|5XX|Server Error|서버는 리퀘스트 처리 실패

<p>　</p>

> 상태코드 종류

| 상태코드| 메시지| 설명| 
|:-------:|:-------:|:------| 
 100 | Continue | 클라이언트로 부터 일부 요청을 받았으며 나머지 정보를 계속 요청함
 101 | Switching protocols | 
 200 | OK | 요청이 성공적으로 수행되었음
 201 | Created | PUT 메소드에 의해 원격지 서버에 파일 생성됨
 202 | Accepted | 웹 서버가 명령 수신함
 203 | Non-authoritative information | 서버가 클라이언트 요구 중 일부만 전송
 204 | No content | 사용자 요구 처리하였으나 전송할 데이터가 없음
 301 | Moved permanently | 요구한 데이터를 변경된 타 URL에 요청함
 302 | Not temporarily| 
 304 | Not modified | 컴퓨터 로컬의 캐시 정보를 이용함, 대개 gif 등은 웹 서버에 요청하지 않음
 400 | Bad request | 사용자의 잘못된 요청을 처리할 수 없음
 401 | Unauthorized | 인증이 필요한 페이지를 요청한 경우
 402 | Payment required | 예약됨
 403 | Forbidden | 접근 금지, 디렉터리 리스팅 요청 및 관리자 페이지 접근 등을 차단
 404 | Not found | 요청한 페이지 없음
 405 | Method not allowed | 허용되지 않는 http method 사용함
 407 | Proxy authentication required | 프락시 인증 요구됨
 408 | Request timeout | 요청 시간 초과
 410 | Gone | 영구적으로 사용 금지
 412 | Precondition failed | 전체 조건 실패
 414 | Request-URI too long | 요청 URL 길이가 긴 경우임
 500 | Internal server error | 내부 서버 오류
 501 | Not implemented | 웹 서버가 처리할 수 없음
 503 | Service unnailable | 서비스 제공 불가
 504 | Gateway timeout | 게이트웨이 시간 초과
 505 | HTTP version not supported | 해당 http 버전 지원되지 않음
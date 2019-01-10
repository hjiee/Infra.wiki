
***
<div align="center"><img src="https://user-images.githubusercontent.com/39892463/50344785-d4ba5200-056f-11e9-9630-4ee0e01c81b5.png" width="50%"></div>
<p>　</p>
<p>　</p>
<p>　</p>

# HTTP 메시지 헤더  
* 클라이언트나 서버가 리퀘스트나 리스폰스를 처리하기위한 정보가 들어있다.

<p>　</p>

## HTTP 헤더필드  
 
 **`헤더 필드명 : 필드 값`**

HTTP 헤더필드는 위의 구조로 이루어져 있으며 크게 4가지로 분류할 수 있습니다.

<p>　</p>

**1. 일반적 헤더 필드**  
 * 리퀘스트 메시지와 리스폰스 메시지 둘다 사용되는 헤더

**2. 리퀘스트 헤더 필드**  
 * 클라이언트 측에서 서버측으로 송신된 리퀘스트 메시지에 사용되는 헤더
 * 리스퀘스의 부가적 정보와 클라이언트의 정보, 리스폰스의 콘텐츠에 관한 우선 순위등을 부가한다.

**3. 리스폰스 헤더 필드**
 * 서버측에서 클라이언트 측으로 송신한 리스폰스 메시지에 사용되는 헤더
 * 리스폰스의 정보와 서버의 정보, 클라이언트의 추가정보 요구등을 부가한다.

**4. 엔티티 헤더필드**  
 * 리퀘스트 메시지와 리스폰스 메시지에 포함된 엔티티에 사용되는 헤더.
 * 콘텐츠 갱신 시간등의 엔티티에 관한 정보를 부가한다.

<p>　</p>

***

<p>　</p>


> 일반적 헤더 필드

| 헤더 필드 명 | 설명 |값 |
|:-------:|:-------:|:-------:|
| Cache-Control | 캐싱 동작 지정 | <Request> - no-cache / no-store / max-age / max-state / min-fresh / no-transform / only-if-cached / cache-extension  <Response> - public / private / must-revalidate / proxy-revalidate / s-maxage |
| Connection | Hop-by-hop헤더, 커넥션관리 | close / Keep-alive |
| Date | 메시지 생성 날짜 | Fri Jan 11 17:00:00 2019 |
| Pragma | 메시지 제어 | no-cache |
| Trailer | 메시지의 끝에 있는 헤더의 일람 | Expires |
| Transfer-Encoding | 메시지 바디의 전송 코딩 형식 지정 | chunked |
| Upgrade | 다른 프로토콜에 업그레이드 | TLS/1.0 HTTP/1.1 |
| Via | 프록시 서버에 관한 정보 | 1.0 gw.hack.jp |
| Warning | 에러 통지 | Response is state / Disconnection operation |

<p>　</p>

> 리퀘스트 헤더 필드

| 헤더 필드 명 | 설명 |값|
|:-------:|:-------:|:-------:|
| Accept | 유저 에이전트가 처리 가능한 미디어 타입| text/plain: q=0.3, text/ html
| Accept-Charset | 문자셋 우선 순위| iso-8859-5,unicode-1-1:q+0.8
| Accept-Encoding | 콘텐츠 인코딩 우선 순위 | gzip / defalate / compress / identity
| Accept-Language | 언어(자연어) 우선 순위 |ko-kr / en-us
| Authorization | 웹 인증을 위한 정보 | basic dWv....
| Except | 서버에 대한 특정 동작의 기대 |100-continue
| From | 유저의 메일 주소 |info@naver.com
| Host | 요구된 리소스의 호스트 |www.naver.com
| If-Match | 엔티티 태그의 비교 | - 
| If-Modified-Since | 리소스의 갱신 시간 비교 | Tue. 15 Apr 2019 00:00:00 GMT
| If-None-Match | 엔티티 태그의 비교(If-Match 와 반대) | - 
| If-Range | 리소스의 갱신되지 않은 경우 엔티티의 byte범위의 요구를 송신 | - 
| If-Unmodified-Since | 리소스의 갱신 시간 비교(If-Modified-Since 와 반대) | -
| Max-Forwardd | 최대 전송 홉 수 |-
| Proxy-Authorization | 프록시 서버의 클라이언트 인증을 위한 정보 |-
| Range | 엔티티 바이트 범위 요구 |-
| Referer| Request 중의 URI를 취득하는 곳 |-
| TE | 전송 인코딩의 우선순위 | gzip, deflate:q=0.5
| User-Agent | HTTP 클라이언트의 정보 |Mozilla/5.0 (Windows NT 6.1) ...

<p>　</p>

> 리스폰스 헤더 필드

| 헤더 필드 명 | 설명 |값|
|:-------:|:-------:|:-------:|
 | Accept-Ranges | 바이트 단위의 요구를 수산할 수 있는 지 여부 | 
 | Age | 리소스의 지정 경과 시간 | 
 | Etag | 리소스 특정하기 위한 정보 | 
 | Location | 클라이언트를 지정한 URI에 redirect | 
 | Proxy-Authenticate | 프록시 서버의 클라이언트 인증을 위한 정보 | 
 | Retry-Afterrequest |  재시행의 타이밍 요구 | 
 | ServerHTTP 서버 정보 | 
 | Vary | 프록시 서버에 대한 캐시 관리 정보 | 
 | WWW-Authenticate | 서버의 클라이언트 인증을 위한 정보 | 

<p>　</p>

> 엔티티 헤더 필드

| 헤더 필드 명 | 설명 |
|:-------:|:-------:|
 |Allow|리소스가 제공하는 HTTP 메소드 |
 |Content-Encoding  |엔티티 바디에 적용되는 콘텐츠 인코딩 |
 |Content-Language  |엔티티의 자연어  
 |Content-Length  |엔티티 바디의 사이즈(단위: byte) |
 |Content-Location  |리소스에 대응하는 대체 URI |
 |Content-MD5  |엔티티 바디의 메시지 다이제스트 |
 |Content-Range  |엔티티 바디의 범위 위치 |
 |Content-Type  |엔티티 바디의 미디어 타입 |
 |Expires |엔티티 바디의 유효기간 날짜 |
 |Last-Modified |리소스의 최종 갱신 날짜 |

<p>　</p>

***

<p>　</p>

> Request   
<img src="https://user-images.githubusercontent.com/39892463/50640431-346d2000-0fa8-11e9-873b-778860260d0b.PNG">

* Host: 요구된 리소스의 정보
* User-Agent : Http 클라이언트 정보.

<p>　</p>


> Response  
<img src="https://user-images.githubusercontent.com/39892463/50640434-3636e380-0fa8-11e9-8f86-073b1aa909a7.PNG">

* Status Code
  - 304(수정되지 않음) : 마지막 요청 이후 요청한 페이지는 수정되지 않았다.
* Date : 메시지 생성날짜 
* Cache-Control : 캐싱 동작지정
  - max-age = 1209600(초)(14일) (max-age : 리스폰스의 최대 경과시간.)
* Connection : 커넥션관리
  - keep-alive
* Server : http서버정보
  - TS5K

<p>　</p>

***

<img src="https://user-images.githubusercontent.com/39892463/50724468-4deda380-1131-11e9-8c56-e42c8f1f49d8.PNG">

<p>　</p>

> Request
 * Host : 요구된 리소스의 정보
 * Accept : 유저 에이전트가 처리 가능한 미디어 타입.
 * User-Agent : Http 클라이언트 정보.
   * Mozilla/5.0


> Response
 * Content-Type : 엔티티바디의 미디어 타입
   * text/html
 * Cache-Control : 캐싱 동작지정
   * no-cache : 유효성의 재확인 없이는 캐시사용 금지
 * Accept-Ranges : 바이트단위의 요구를 수신할 수 있는지 없는지 여부
   * none
 * Vary : 프록시 서버에대한 캐시 관리 정보
   * Accept-Encoding : 콘텐츠 인코딩 우선순위
 * Transfer-Encoding : 메시지바디의 전송코딩 형식 지정
   * chunked


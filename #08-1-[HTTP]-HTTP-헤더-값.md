
***
<div align="center"><img src="https://user-images.githubusercontent.com/39892463/50344785-d4ba5200-056f-11e9-9630-4ee0e01c81b5.png" width="50%"></div>

<p>　</p>
<p>　</p>

## 일반 헤더 필드

> Cache_control

 * 캐시 리퀘스트 디렉티브  

| 디렉티브 | 파라미터 | 설명 |
|:-------:|:-------:|:-------:|
| no-cache | 없음 | 오리진 서버에 강제적인 재검증 |
| no-store | 없음 | 캐시는 리퀘스트,리스폰스의 일부분을 보전해서는 안됨| 
| max-age = [초] | 필수 | 유효성의 재확인을 하지 않고 리소스를 캐시에 보존해두는 최대 시간| 
| max-state = [초] | 샐략 가능 | 기한이 지난 리스폰스를 수신| 
| min-state = [초] | 필수 | 지정한 시간 이후에 변경된 리스폰스를 보냄|
| no-transform | 없음 | 프록시는 미디어 타입을 변환해서는 안됨 | 
| only-transform | 없음 | 캐시에서는 리소스를 취득 | 
| cache-extension | - | 새로운 디렉티브를 위해서 토큰 |  

<p>　</p>


 * 캐시 리스폰스 디렉티브  

| 디렉티브 | 파라미터 | 설명 |
|:-------:|:-------:|:-------:|
| public | 없음| 어딘가에 리스폰스 캐시가 가능 |
| private | 생략가능| 특정유저에 대해서만 리스폰스 |
| no_cache | 생략가능| 유효성의 재확인 없이는 캐시는 사용해서는 안됨 |
| no-store | 없음 | 캐시는 리퀘스트,리스폰스의 일부분을 보존해서는 안됨 |
| no-transform| 없음 | 프록시는 미디어타입을 변경해서는 안됨 |
| must-revalidate | 없음 | 캐시 가능하지만 오리진 서버에 리소스의 재확인을 요구(리소스를 요구할수없을 때는 504(Gateway Timeout)를 반환) |
| proxy-revalidate | 없음 | 중간 캐시서버에 대해서 캐시했던 리스폰스의 유효성의 재확인을 요구 |
| max-age = [초] | 필수 | 유효성의 재확인을 하지 않고 리소스를 캐시에 보존해두는 최대 시간 |
| s-maxage = [초] | 필수 | 공유캐시서버의 리스폰스 최대 age값  |
| cache-extension | - | 새로운 디렉티브를 위한 토큰 |

<p>　</p>

> Connection
 * Close - 서버측에서 명시적으로 접속을 끊고 싶을 경우에 Close 지정
 * Keep-Alive - HTTP/1.1은 Default / 이전버전에서 지속적 접속을 하고 싶은 경우에는 Connection 헤더필드에 Keep-Alive 지정

<p>　</p>

> Warning

| 코드 | 경고문 | 설명 |
|:-------:|:-------:|:-------:|
| 110 | Response is state | 프록시가 유효기한이 지난 리소스를 반환했다. |
| 111 | Revalidation failed | 프록시가 리소스의 유효성 재화인에 실패했다.(서버에 도달할수 없는 등의 이유) |
| 112 | Disconnection operation | 프록시가 네트워크로부터 고의로 끊겨 있다. |
| 113 | Heurstic expiration  |리스폰스가 24시간이상 경과하고 있는 경우(캐시의 유효기한을 24시간 이상으로 설정하고 있는경우) |
| 199 | Miscellaneous warning | 임의의 경고문  |
| 214 | Transformation applied | 프록시가 인코딩과 미디어 타입 등에 대응해서 무언가의 처리를 한 경우  |
| 299 | Miscelaneous persistent warning | 임의의 경고문 |

<p>　</p>
<p>　</p>

## 리퀘스트 헤더 필드

> Accept-Encoding 
 * gzip
  * 파일 압축프로그램 gzip에서 생성된 인코딩 포맷으로 Lempel-Ziv 부호와 32비트 CRC를 사용합니다.
 * compress
  * UNIX 파일 압축프로그램 compress에 의해서 만들어진 인코딩 포맷으로 Lempel_ZIv-Welch 부호를 사용합니다.
 * deflate
  * Zlib 포맷과 deflate 압축 알고리즘에 의해서 만들어진 인코딩 포맷을 조합한 것입니다.
 * identify 
  * 압축과 변형을 하지 않는 디폴트 인코딩 포맷입니다.

> Cookie : 서버에서 수신한 쿠키정보 
 * status = enable

<p>　</p>
<p>　</p>

## 리스폰스 헤더 필드

> Set-Cookie : 상태관리 캐시를 위한 쿠키정보

| 속성| 설명 |
|:-------:|:-------:|
| NMAE=VALUE| 쿠키에 부여된 이름과 값(필수) | 
| Expires=DATE | 쿠키유효 기한(지정되지 않은 경우는 브라우저를 닫을 때 까지) | 
| Path=PATH | 쿠키적용 대상이 되는 서버상의 디렉토리(지정하지 않은 경우는 도큐먼트와 같은 디렉토리 | 
| Domain=도메인 명 | 쿠키적용 대상이 되는 도메인명(지정하지 않은 경우는 쿠키를 생성한 서버의 도메인) |
| Secure | HTTPS로 통신하고 있는 경우에만 쿠키를 송신 |
| HttpOnly |쿠키를 자바스크립트에서 액세스하지 못하도록 제한 | 

<p>　</p>
<p>　</p>
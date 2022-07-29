서버 개발하면서 공유할 내용을 정리한 위키

# 예외 처리
개발의 편의성을 위해 예외를 처리하여 적절한 HTTP 상태코드와 Common Error Response로 반환하는 로직을 구현하였다. 다만, 해당 방식이 익숙하지 않을 경우 사용하기 어려울 것으로 예상되어 글을 작성한다.  

## Common Response Type
**JSON Type**
``` json
{
  "code": "String",
  "message": "String"
}
```
**Example**
``` json
{
  "code": "NOT_FOUND_GAME_BOARD",
  "message": "해당 게임판을 찾을 수 없습니다."
}
```
공통되는 예외 반환 타입은 위와 같다. 파라미터 유효성 오류나 Not Found와 같은 예외상황인 경우, 적절한 HTTP 상태코드를 선택한다. 이후, 추가적인 정보들을 위와 같은 형식으로 Body에 실어 반환해준다.  
`code`는 에러가 발생한 이유를 나타내며, `message`는 추가적인 에러 메세지를 제공한다.

## Global Exception Handler
위와 같은 형식의 정보를 공통적으로 내려주기 위해, Global Exception Handler를 구현하였다. 이를 사용하여 예외 처리 작업을 하려면, 다음 2가지에 대해 알고있어야 한다.
- `knu.nono.yesgram.exception.ErrorCode`
- `knu.nono.yesgram.exception.ResponseException`

### ErrorCode
우선 `ErrorCode`은 Enum 타입으로, 위에서 언급한 공통 예외 반환타입에 대한 정보를 관리한다. 해당 Enum 클래스에 추가하고자하는 에러를 정의해주면 된다.

``` Java
public enum ErrorCode {
  INVALID_PARAM(HttpStatus.BAD_REQUEST, "유효하지 않은 파라미터입니다."),
  NOT_FOUND(HttpStatus.NOT_FOUND, "Not Found");

  // ...
}
```
위와 같은 방식으로 사용하면 된다. 양식은 `code(http_status_code, message)`의 형태이다. 즉 `INVALID_PARAM(HttpStatus.BAD_REQUEST, "유효하지 않은 파라미터입니다.")`는 다음과 같이 변환된다.

// 상태코드는 400
``` json
{
  "code" : "INVALID_PARAM",
  "message" : "유효하지 않은 파라미터입니다."
}
```

추가하고 싶은 반환 타입이 있다면, 위처럼 적절한 값을 정의해주면 된다.

### ResponseException
`ErrorCode`가 공통 예외 반환타입에 대한 정보를 관리한다면, `ResponseException` 클래스는 실제 예외를 만드는 것과 관련이 있다. 개발의 편의를 위해 `ResponseException`를 만들었으며, 이를 상속받는 예외 클래스는 Global Exception Handler에 의해 자동으로 적절한 반환값으로 변환된다. 즉, 해당 클래스를 상속받는 커스텀한 예외 클래스를 만들어서 사용하면 된다.  

``` Java
public class ResponseException extends RuntimeException {
  private final ErrorCode errorCode;

  public ResponseException(ErrorCode errorCode) {
    this.errorCode = errorCode;
  }
}
```
`ResponseException` 클래스의 정의는 위와 같은데, 생성자로 `ErrorCode`를 받는다.  

``` Java
public class CustomNotFoundException extends ResponseException {
  public CustomNotFoundException() {
    super(ErrorCode.NOT_FOUND);
  }
}
```
새로운 예외 클래스는 위처럼 정의하면 된다. `ResponseException`을 상속받고, 생성자에서 `super`를 통해 `ResponseException`의 생성자를 호출해주면 된다. 이 때, 원하는 ErrorCode를 넣어주면 해당 에러가 발생했을 때, Global Exception Handler에 의해 넣어준 ErrorCode에 맞는 값이 반환된다.

``` Java
@GetMapping("/user/{id}")
public ResponseEntity<User> getUser(Long id) {
  // ...
		
  if (user == null) {
    throw new CustomNotFoundException();
  }
		
  // ...
}
```
실제 사용은 위처럼 그냥 해당 에러를 Throw해주면 된다.
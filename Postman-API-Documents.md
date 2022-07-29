[Postman으로 작성된 API Documents](https://documenter.getpostman.com/view/13315664/UzXPwGHf)를 보는 방법과 추가적인 방법을 기록한다.

# Postman 화면 구성
## 목차
![목차](https://user-images.githubusercontent.com/23000498/181747869-efe6675c-355a-42d9-9bb3-55d2520f6889.png)  
좌측 섹션의 목차를 통해 원하는 API 스펙으로 바로 이동할 수 있다.

## 스펙
![스펙](https://user-images.githubusercontent.com/23000498/181747865-bcacc8fe-b9b2-4808-aedf-a558590a42b5.png)  
실제 API 스펙이 정리되어 있다.

### Request Parameter
- `Property`는 파라미터의 이름을 나타낸다. 
- `Type`은 파라미터의 형식을 나타내는데, *String*, *int* 등이 그 예시이다.  
- `In` 필드는 파라미터의 위치를 나타낸다. 
    - 값이 `path`라면 Url Path에 포함된 파라미터를 의미한다.
    - 값이 `query`라면 쿼리파라미터를 의미한다. 
    - 값이 `body`인 경우 Request Body에 위치한 파라미터를 의미하는데, 이는 항상 json 포맷으로 구성해야 한다.
- `Description` 필드는 추가적인 설명을 나타낸다. 
- `Required` 필드는 해당 파라미터의 필수 여부를 나타낸다. 
- `Default` 필드는 해당 파라미터가 존재하지 않을 경우 기본값을 나타낸다.

### Response Parameter
- `Property`는 파라미터의 이름을 나타낸다. 
- `Type`은 파라미터의 형식을 나타내는데, *String*, *int* 등이 그 예시이다.  
- `Description` 필드는 추가적인 설명을 나타낸다. 
- `Nullable` 필드가 참일 경우, null일 가능성을 포함한다.

## 예시
![예시](https://user-images.githubusercontent.com/23000498/181747856-6e448468-5ff8-47fe-b6aa-11b6113ec53a.png)  
우측 섹션을 통해 해당 API의 예시를 볼 수 있다.  

![image](https://user-images.githubusercontent.com/23000498/181749423-8a5925c6-d433-40d9-9443-0008d40b1f23.png)  
우측 상단, 위 사진으로는 `게임판 상세정보 얻기`을 클릭하면 다른 예시도 볼 수 있다.  

# Common Error Response
개발의 편의성을 높이기 위해 공통적으로 사용되는 에러타입을 정의한다.

## Scheme
**Response Body**
``` json
{
  "code": "String",
  "message": "String"
}
```
Reseponse Body에 JSON 포맷으로 반환한다.

- code : 에러가 발생한 이유를 나타내는 코드
- message : 에러 메세지

code는 HTTP 상태코드와 별개로 정확한 이유를 나타내는 코드이다. 예를들어 HTTP 상태코드가 400으로 같더라도, code는 "invalid_parameter"나 "missing_parameter"처럼 다른 값을 가질 수 있다. 

**Example**
``` json
{
  "code": "NOT_FOUND_GAME_BOARD",
  "message": "해당 게임판을 찾을 수 없습니다."
}
```

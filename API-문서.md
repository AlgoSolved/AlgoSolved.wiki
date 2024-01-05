# API 문서

**Restful API 원칙에 얽매이지 않습니다**
- 리소스(명사) 중심 URI 설계와 HTTP 메서드 사용이 개발 요구사항에 맞지 않을 때가 많습니다.
- HATEOAS를 적용하기 어렵고 적용했을 때 이점도 작습니다.

## API 설계규칙
- 엔드포인트 Url 은 `/api/<API Version>/<Resource>` 로 시작합니다.
  - ex) `/api/v1/solutions/...`
- kebab case 를 사용합니다.
  - ex) `/problem_provider` (x) `/problem-provider` (o)
- 단위 별로 / 를 사용합니다.
  - ex) `/api\v1\solutions` (x) `/api/v1/solutions` (o)
- 마지막에 / 를 붙이지 않습니다.
  - ex) `/api\v1\solutions/` (x) `/api/v1/solutions` (o)
- HTTP 메서드를 사용해 CRUD 를 표현합니다.
   - ex) `POST /problem-provider/1/delete` (x) `DELETE /problem-provider/1` (o)
- url 에는 오로지 소문자만을 사용합니다.
  - ex) `/problem-PROVIDER` (x) `/problem-provider` (o)

## Response 설계규칙
반환값에는 반드시 `code`, `message` 를 포함시키며, 상황에 따라 `data` 를 포함합니다
```
code: status code 또는 스펙에 따른 코드입니다.
message: code 에 대한 자세한 설명을 작성합니다. 예를 들어, code 가 422 일 경우 왜 처리가 안되었는지 설명합니다.
data?: 클라이언트에게 전달할 데이터입니다. API 요청 성공 또는 실패에 따라 존재하고 반드시 포함되어야하는 필드가 아닙니다.
```

## API 문서
- 수동으로 문서작업하는 것을 지양하고 swagger 를 통해 API 문서 작성을 자동화하는 것을 지향합니다.
- `/api/swagger-ui.html` 에 접속하여 swagger 를 통해 확인합니다



## Reference
- https://wonit.tistory.com/454
- https://medium.com/tech-pentasecurity/restful-api-%EB%84%A4%EC%9D%B4%EB%B0%8D-7c81bdb9da63
- https://hogwart-scholars.tistory.com/entry/Spring-Boot-SpringDoc%EA%B3%BC-Swagger%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-API-%EB%AC%B8%EC%84%9C%ED%99%94-%EC%9E%90%EB%8F%99%ED%99%94%ED%95%98%EA%B8%B0
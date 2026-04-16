# 4-2. 매일 9시에 명언 보내기

이번 실습에서는 매일 정해진 시간에 외부 API에서 명언을 가져와 이메일로 보내는 워크플로우를 만들어봅니다.

흐름은 다음과 같습니다.

`Schedule Trigger` -> `HTTP Request` -> `Edit Fields` -> `Send a message`

## 4-2-1. Zenquotes.io 소개

- `Zenquotes.io`는 역사 속 영향력 있는 인물들의 명언을 JSON 형식으로 가져올 수 있는 간단한 API입니다.
- 회원가입이나 API 키 발급 없이 연동할 수 있다는 점이 큰 장점입니다.

참고 링크:

- [Zen Quotes API | Daily Inspirational Quotes](https://zenquotes.io/)
- [Random Quote Endpoint](https://zenquotes.io/api/random)

## 4-2-2. Schedule Trigger

가장 먼저 `Schedule Trigger` 노드를 추가해 매일 같은 시간에 워크플로우가 실행되도록 설정합니다.

설정값은 다음과 같습니다.

- **Trigger Interval:** `Days`
- **Days Between Triggers:** `1`
- **Trigger at Hour:** `9pm`
- **Trigger at Minute:** `0`

즉, 이 워크플로우는 매일 밤 9시에 한 번 실행됩니다.

> 이미지 삽입 예정: `Schedule Trigger` 설정 화면

## 4-2-3. HTTP Request

이제 외부 API에서 명언을 가져오기 위해 `HTTP Request` 노드를 추가합니다.

- **노드:** `HTTP Request`
- **Method:** `GET`
- **URL:** `https://zenquotes.io/api/random`
- **Authentication:** `None`
- **Send Query Parameters / Send Headers / Send Body:** 모두 `Off`

이 노드는 Zenquotes API로 요청을 보내고, 명언과 저자 정보를 JSON 형태로 받아옵니다.

> 이미지 삽입 예정: `HTTP Request` 설정 화면

## 4-2-4. Edit Fields

Zenquotes API 응답은 보통 `q`, `a` 같은 짧은 키로 반환됩니다.  
후속 단계에서 더 읽기 쉽게 쓰기 위해 `Edit Fields` 노드에서 필드명을 다시 정리합니다.

- **Mode:** `Manual Mapping`

### Fields to Set

1. **Quote**
   - **Type:** `String`
   - **Value:** `{{$json.q}}`
2. **Author**
   - **Type:** `String`
   - **Value:** `{{$json.a}}`

- **Include Other Input Fields:** `Off`

이 단계의 목적은 원본 응답을 사람이 이해하기 쉬운 구조로 바꾸는 것입니다.

> 이미지 삽입 예정: `Edit Fields` 설정 화면

## 4-2-5. Send a message

마지막으로 Gmail을 통해 본인에게 명언 메일을 보냅니다.

먼저 `Sign in with Google`을 눌러 Gmail 계정을 연결합니다.

### OAuth2 토큰 기반 접근

1. n8n이 Google에 접근 허용을 요청합니다.
2. 사용자가 Google에서 접근을 승인합니다.
3. Google이 `Access Token`과 `Refresh Token`을 발급합니다.
4. n8n은 이 토큰으로 Gmail API를 호출합니다.
5. 토큰이 만료되면 `Refresh Token`으로 자동 갱신합니다.

즉, 비밀번호를 직접 노출하지 않고도 안전하게 Gmail을 연동할 수 있습니다.

설정값은 다음과 같습니다.

- **Credential to connect with:** `Gmail account`
- **Resource:** `Message`
- **Operation:** `Send`
- **To:** 본인 이메일 주소
- **Subject:** `오늘의 명언입니다.`
- **Email Type:** `TEXT`

### Message (Expression)

```text
안녕하세요.

오늘의 명언 한 줄 보내드립니다.
{{ $json.author }}의 명언입니다.

"{{ $json.quote }}"

감사합니다
```

> 이미지 삽입 예정: Gmail 로그인 및 `Send a message` 설정 화면

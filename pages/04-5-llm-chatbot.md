# 4-5. LLM 챗봇 구축

이번 실습에서는 n8n의 AI 관련 노드를 활용해 기본적인 LLM 챗봇을 구축합니다.

흐름은 다음과 같습니다.

`When chat message received` -> `AI Agent` -> `OpenAI Chat Model` -> `Simple Memory` -> `Wikipedia / SerpAPI` -> `배포`

이 실습의 목적은 단순 응답형 챗봇이 아니라,  
모델, 메모리, 외부 툴을 결합한 에이전트형 워크플로우의 기본 구조를 익히는 데 있습니다.

## 4-5-1. 트리거 선택 (When chat message received)

가장 먼저 `When chat message received` 트리거를 선택합니다.

이 트리거는 사용자가 채팅창에 메시지를 입력했을 때 워크플로우가 실행되도록 만드는 시작점입니다.

구축 후에는 **Make Chat Publicly Available** 옵션을 활성화해 외부에서 접속 가능한 공개 채팅 형태로 사용할 수 있습니다.

> 이미지 삽입 예정: `When chat message received` 트리거 선택 화면

## 4-5-2. AI Agent

다음으로 `AI Agent` 노드를 추가합니다.

`AI Agent`는 사용자의 질문을 받아 모델, 메모리, 툴을 조합해 응답을 생성하는 중심 노드입니다.

이 실습에서는 이 노드를 챗봇의 두뇌 역할로 사용합니다.

> 이미지 삽입 예정: `AI Agent` 노드 설정 화면

## 4-5-3. 모델 선택 (OpenAI Chat Model)

이제 챗봇이 실제 응답을 생성할 모델을 연결합니다.

- **Credential to connect with:** `n8n free OpenAI API credits`
- **Model:** `From list -> gpt-5-mini`

모델 선택은 응답 품질, 속도, 비용에 직접적인 영향을 줍니다.  
학습 단계에서는 가볍고 빠른 모델로 시작한 뒤, 필요에 따라 상위 모델로 확장하는 방식이 현실적입니다.

> 이미지 삽입 예정: `OpenAI Chat Model` 설정 화면

## 4-5-4. 메모리 선택 (Simple Memory)

다음으로 `Simple Memory`를 연결합니다.

메모리는 챗봇이 이전 대화 내용을 어느 정도 기억하도록 만드는 역할을 합니다.

- **Session ID:** `Connected Chat Trigger Node`
- **Session Key From Previous Node:** `{{ $json.sessionId }}`
- **Context Window Length:** `5`

여기서 `Context Window Length`는 챗봇이 몇 개의 질문과 답변을 기억할지 결정하는 값입니다.

즉, 값이 `5`라면 최근 대화 맥락 일부를 유지하면서 응답할 수 있습니다.

> 이미지 삽입 예정: `Simple Memory` 설정 화면

## 4-5-5. 툴 선택 (Wikipedia, SerpAPI)

기본 모델만으로도 응답은 가능하지만, 외부 정보를 찾아야 하는 질문에는 툴 연결이 훨씬 유리합니다.

이 실습에서는 `Wikipedia`와 `SerpAPI`를 툴로 추가합니다.

### Wikipedia

Wikipedia 툴은 공개 지식 기반 질의에 적합합니다.  
인물, 개념, 역사적 사건처럼 널리 알려진 정보에 대해 빠르게 참고 자료를 가져오는 데 유용합니다.

> 이미지 삽입 예정: `Wikipedia` 툴 설정 화면

### SerpAPI

SerpAPI는 검색 엔진 결과를 API 형태로 가져올 수 있게 해주는 서비스입니다.

참고:
[SerpApi: Google Search API](https://serpapi.com/)

연결 절차는 다음과 같습니다.

1. 사이트에 접속합니다.
2. `Register`를 클릭합니다.
3. 구글 계정을 선택하고 이메일 인증을 진행합니다.
4. 전화번호 인증을 진행합니다.
5. `API Key` 메뉴에서 키를 복사합니다.
6. n8n에서 SerpAPI 자격 증명을 연결합니다.

이 과정을 거치면 챗봇이 위키피디아뿐 아니라 실시간 검색 결과도 참고할 수 있게 됩니다.

> 이미지 삽입 예정: SerpAPI 가입, 인증, API Key 확인, 연결 화면

## 4-5-6. 챗봇 배포

모든 구성이 끝나면 챗봇을 외부에서 접근 가능하도록 배포합니다.

- **Make Chat Publicly Available** 토글을 활성화합니다.
- `Publish`를 클릭합니다.
- 생성된 `Chat URL`에 접속해 실제 동작을 확인합니다.

이 단계까지 완료하면, 단순 워크플로우를 넘어서 실제 사용 가능한 공개형 LLM 챗봇이 완성됩니다.

> 이미지 삽입 예정: 공개 토글 활성화 및 `Publish` 화면

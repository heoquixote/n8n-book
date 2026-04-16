# 4-7. ChatGPT MCP 연동

이번 실습에서는 n8n의 MCP 기능을 활성화하고, 이를 ChatGPT와 연결해 워크플로우를 직접 실행하는 흐름을 구성합니다.

핵심은 단순히 n8n 안에서 자동화를 만드는 것을 넘어,  
`ChatGPT -> MCP -> n8n Workflow`로 이어지는 실행 구조를 만드는 데 있습니다.

## 4-7-1. n8n MCP 활성화

먼저 n8n에서 인스턴스 수준 MCP 기능을 켭니다.

1. `Settings`로 이동합니다.
2. `Instance-level MCP`를 클릭합니다.
3. `Disabled` 토글을 눌러 활성화합니다.
4. 활성화 후 표시되는 `Server URL`을 복사합니다.

이 URL은 이후 ChatGPT 쪽 MCP 서버 설정에 사용됩니다.

> 이미지 삽입 예정: `Instance-level MCP` 활성화 화면

## 4-7-2. ChatGPT - n8n 연동

이제 ChatGPT에서 n8n MCP 서버를 등록합니다.

1. ChatGPT에 접속합니다.  
   [ChatGPT](https://chatgpt.com/)
2. 설정을 엽니다.
3. `앱 -> 고급 설정`으로 이동합니다.
4. `개발자 모드`를 활성화합니다.
5. 앱 아이콘, 이름, MCP 서버 URL을 입력합니다.
6. MCP 서버 URL에는 앞 단계에서 복사한 n8n의 `Server URL`을 입력합니다.
7. `Allow`를 클릭해 연결을 허용합니다.

이 과정을 마치면 ChatGPT가 n8n의 MCP 서버와 통신할 수 있는 상태가 됩니다.

> 이미지 삽입 예정: ChatGPT 설정, 개발자 모드, MCP 서버 등록 화면

## 4-7-3. 워크플로우 MCP 활성화

다음으로 실제로 MCP를 통해 실행할 수 있는 워크플로우를 준비해야 합니다.

예시 워크플로우:

- 설문 제출 시 Google Spreadsheet에 행 추가

설정 절차는 다음과 같습니다.

1. 워크플로우를 구축합니다.
2. 워크플로우를 `Published` 상태로 게시합니다.
3. `Instance-level MCP`가 활성화되어 있는지 다시 확인합니다.
4. 해당 워크플로우에서 `Available in MCP` 토글을 활성화합니다.

### MCP에서 사용할 수 있는 트리거 노드 종류

- `On a schedule`
- `On webhook call`
- `On form submission`
- `On chat message`

즉, 모든 워크플로우가 MCP에 노출되는 것은 아니며, MCP와 호환 가능한 트리거 구조를 가져야 합니다.

> 이미지 삽입 예정: 워크플로우 게시 및 `Available in MCP` 활성화 화면

## 4-7-4. ChatGPT에서 MCP 활용

이제 ChatGPT에서 MCP를 통해 n8n 워크플로우를 호출할 수 있습니다.

예를 들어 Google Sheet 업데이트를 요청하면, ChatGPT는 MCP를 통해 연결된 n8n 워크플로우 실행을 제안할 수 있습니다.

이때 사용 흐름은 다음과 같습니다.

1. ChatGPT에 요청을 입력합니다.
2. MCP 사용 확인 창이 나타납니다.
3. **ExecuteWorkflow** 버튼을 클릭합니다.
4. n8n 워크플로우가 실제로 실행됩니다.
5. 실행 결과를 다시 ChatGPT 답변으로 확인할 수 있습니다.

즉, 사용자는 더 이상 n8n 화면에 직접 들어가 노드를 눌러 실행하지 않아도,  
ChatGPT 대화창에서 자연어로 워크플로우를 실행하고 결과를 확인할 수 있게 됩니다.

## 왜 이 구조가 중요한가?

이 구조는 자동화의 사용 방식을 크게 바꿉니다.

- 기존: 사용자가 n8n UI에 들어가 직접 워크플로우를 실행
- MCP 연동 후: 사용자가 ChatGPT에 자연어로 요청하고, n8n이 백엔드 실행기 역할을 수행

즉, n8n은 실행 엔진이 되고, ChatGPT는 사용자 인터페이스와 오케스트레이션 레이어 역할을 하게 됩니다.

이 관점은 이후 에이전트 기반 자동화, 내부 업무 챗봇, 자연어 기반 운영 도구를 설계할 때 매우 중요한 출발점이 됩니다.

> 이미지 삽입 예정: ChatGPT에서 `ExecuteWorkflow` 호출 및 실행 결과 확인 화면

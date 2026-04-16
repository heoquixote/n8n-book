# 4. n8n 워크플로우 구축

이 장에서는 앞에서 배운 개념을 바탕으로 실제 n8n 워크플로우를 만드는 흐름을 다룹니다.

## 이 장에서 다룰 내용

- 트리거 노드 추가
- 데이터 조회 노드 연결
- 조건 분기와 필터 처리
- 실행 결과 확인

## 하위 목차

- [4-1. 기초 워크플로우 구축](./04-1-basic-workflow-building.md)
- [4-2. 매일 9시에 명언 보내기](./04-2-send-daily-quotes.md)
- [4-3. DONKI Solar flare 데이터 스프레드시트 적재](./04-3-donki-solar-flare-to-sheets.md)
- [4-4. n8n 블로그 크롤링](./04-4-n8n-blog-crawling.md)
- [4-5. LLM 챗봇 구축](./04-5-llm-chatbot.md)
- [4-6. Text-to-SQL 구축](./04-6-text-to-sql.md)
- [4-7. ChatGPT MCP 연동](./04-7-chatgpt-mcp-integration.md)

## 집필 메모

- 1회차 문서의 실습 파트를 이 장으로 이동
- `Manual Trigger`, 데이터 조회, `IF`, `Filter` 순서로 기본 예제 구성
- 각 단계마다 입력 데이터와 출력 데이터가 어떻게 바뀌는지 함께 설명

## 집필 방향

이 장은 단순히 노드를 배치하는 방법만 설명하는 것이 아니라,  
각 단계에서 어떤 입력이 들어오고 어떤 출력이 나오는지까지 함께 이해하도록 구성합니다.

특히 `Trigger -> Datastore -> IF -> Filter -> Execute` 흐름은 이후 대부분의 n8n 실습에서 반복해서 등장하는 가장 기본적인 패턴입니다.

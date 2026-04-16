# 4-3. DONKI Solar flare 데이터 스프레드시트 적재

이번 실습에서는 NASA의 `DONKI Solar Flare` 데이터를 주기적으로 수집해 Google Spreadsheet에 적재하고, 적재 결과를 이메일로 보내는 워크플로우를 만들어봅니다.

흐름은 다음과 같습니다.

`Schedule Trigger` -> `NASA DONKI Solar Flare` -> `Google Sheets` -> `Aggregate Items` -> `Prepare Email Data` -> `Send a message`

## 4-3-1. 개념

- `DONKI`는 NASA 산하 `CCMC(Community Coordinated Modeling Center)`가 운영하는 우주기상 이벤트 데이터 허브입니다.
- 그중 `Solar Flare` 데이터는 태양에서 발생한 X-ray 플레어의 발생 시점, 세기, 위치, 활성영역 정보를 API로 제공합니다.

즉, 이 실습은 공공 API 데이터 수집 -> 스프레드시트 적재 -> 적재 결과 알림이라는 전형적인 데이터 자동화 패턴을 연습하는 데 적합합니다.

> 이미지 삽입 예정: DONKI 개념 설명 이미지

## 4-3-2. Schedule Trigger

먼저 `Schedule Trigger` 노드로 매주 정해진 시간에 워크플로우가 실행되도록 설정합니다.

- **Trigger Interval:** `Weeks`
- **Days Between Triggers:** `1`
- **Trigger on Weekdays:** `Monday`
- **Trigger at Hour:** `9pm`
- **Trigger at Minute:** `0`

즉, 매주 월요일 밤 9시에 한 번 실행되는 구조입니다.

> 이미지 삽입 예정: `Schedule Trigger` 설정 화면

## 4-3-3. NASA API용 자격 증명 발급하기

NASA API를 사용하려면 먼저 API Key를 발급받아야 합니다.

1. 사이트에 접속합니다.  
   [NASA Open APIs](https://api.nasa.gov/)
2. API Key 발급 폼을 작성합니다.
3. 이메일을 확인해 발급된 키를 확인합니다.
4. 이후 n8n의 `DONKI Solar Flare` 노드에서 이 자격 증명을 연결합니다.

노드 설정은 다음과 같습니다.

- **Credential to connect with:** `Nasa account`
- **Resource:** `DONKI Solar Flare`
- **Operation:** `get`
- **Start Date:** `{{ $today.minus(7, 'days') }}`

여기서 `{{ $today.minus(7, 'days') }}` 표현식은 오늘 기준 7일 전 날짜를 계산합니다.

### n8n Expression DSL

n8n의 표현식은 JavaScript 문법을 기반으로 하면서,  
n8n 실행 컨텍스트와 날짜 처리를 위한 Luxon 객체가 함께 제공되는 DSL입니다.

참고:
[Expressions | n8n Docs](https://docs.n8n.io/code/expressions/)

> 이미지 삽입 예정: NASA API Key 발급 화면, 메일 확인 화면, DONKI 노드 설정 화면

## 4-3-4. Google Spreadsheet 연동하기

이제 적재 대상인 Google Spreadsheet를 준비합니다.

1. [Google Sheets](https://docs.google.com/spreadsheets/)에 접속합니다.
2. 새 스프레드시트를 만듭니다.
3. `Sign in with Google`을 눌러 계정을 연결합니다.
4. Google 계정 인증을 완료합니다.

이후 `Google Sheets` 노드 설정은 다음과 같습니다.

- **Credential to connect with:** `Google Sheets account`
- **Resource:** `Sheet Within Document`
- **Operation:** `Append Row`
- **Document:** `From list -> [데넥 10기] DONKI Solar flare`
- **Sheet:** `From list -> 시트1`
- **Mapping Column Mode:** `Map Automatically`

즉, API로 받은 데이터를 스프레드시트의 새 행으로 자동 추가하는 구조입니다.

> 이미지 삽입 예정: Google Sheets 생성 및 인증 화면

## 4-3-5. Aggregate Items

Google Sheets 적재 후에는 몇 건이 적재되었는지 집계하기 위해 `Aggregate Items` 노드를 사용합니다.

- **Aggregate:** `All Item Data (Into a Single List)`
- **Put Output in Field:** `data`
- **Include:** `All Fields`

이 단계의 목적은 여러 아이템을 하나의 리스트로 묶어서 후속 단계에서 건수 계산이 가능하도록 만드는 것입니다.

> 이미지 삽입 예정: `Aggregate Items` 설정 화면

## 4-3-6. Prepare Email Data

이제 이메일에 담을 최소 요약 데이터를 준비합니다.

- **Mode:** `Manual Mapping`

### Fields to Set

1. **row_count**
   - **Type:** `Number`
   - **Value:**

```text
{{ $('Aggregate Items').item.json.data.length }}
```

2. **timestamp**
   - **Type:** `String`
   - **Value:**

```text
{{ $now.format('yyyy-MM-dd HH:mm:ss') }}
```

이 단계에서는 "이번 실행에서 몇 건이 적재되었는가"와 "언제 실행되었는가"를 명시적으로 만듭니다.

> 이미지 삽입 예정: `Prepare Email Data` 설정 화면

## 4-3-7. Send a message

마지막으로 Gmail 노드로 적재 완료 알림을 보냅니다.

- **Credential to connect with:** `Gmail account`
- **Resource:** `Message`
- **Operation:** `Send`
- **To:** 본인 메일
- **Subject:** `DONKI 데이터 적재 완료`
- **Email Type:** `HTML`

### Message (Expression)

```text
{{ '이번 실행에서 총 ' + $json.row_count + '개의 데이터가 Google Sheet에 적재되었습니다.' }}
```

이렇게 하면 단순 수집에서 끝나지 않고, 적재 결과를 자동으로 확인하는 운영형 워크플로우가 완성됩니다.

> 이미지 삽입 예정: `Send a message` 설정 화면

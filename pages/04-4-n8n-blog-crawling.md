# 4-4. n8n 블로그 크롤링

이번 실습에서는 `n8n Blog` 메인 페이지에서 소개되는 use case 글의 제목과 URL을 수집하고,  
각 글의 상세 페이지에 들어가 발행일, 저자, 본문까지 정형 데이터로 추출하는 워크플로우를 만들어봅니다.

흐름은 다음과 같습니다.

`HTTP Request` -> `HTML` -> `Code in Python` -> `Fetch Blog Content` -> `Extract Blog Content`

## 4-4-1. 개요

실습 대상 사이트:

- [n8n Blog](https://blog.n8n.io/)

이 실습의 목표는 크게 두 단계입니다.

1. 메인 페이지에서 블로그 글의 제목과 URL 수집
2. 각 글 페이지에서 본문, 저자, 발행일 추출

즉, 단순 페이지 요청을 넘어서 "목록 수집 -> 상세 페이지 확장 -> 구조화 데이터 생성"이라는 크롤링의 기본 패턴을 연습하는 실습입니다.

> 이미지 삽입 예정: n8n Blog 메인 화면

## 4-4-2. HTTP Request

먼저 블로그 메인 페이지 HTML을 가져옵니다.

- **Method:** `GET`
- **URL:** `https://blog.n8n.io`
- **Authentication:** `None`
- **Send Query Parameters / Send Headers / Send Body:** 모두 `Off`

이 단계에서는 단순히 원본 HTML 문서를 가져오는 것이 목적입니다.

> 이미지 삽입 예정: `HTTP Request` 설정 화면

## 4-4-3. HTML

이제 HTML 노드를 사용해 필요한 요소를 추출합니다.

- **Operation:** `Extract HTML Content`
- **Source Data:** `JSON`
- **JSON Property:** `data`

### Extraction Value #1

- **Key:** `title`
- **CSS Selector:** `.post-item-title a`
- **Return Value:** `HTML`
- **Return Array:** `On`

### Extraction Value #2

- **Key:** `url`
- **CSS Selector:** `.item-item-title a`
- **Return Value:** `Attribute`
- **Attribute:** `href`
- **Return Array:** `On`

이 단계에서는 블로그 목록에서 제목 배열과 URL 배열을 각각 추출합니다.

> 이미지 삽입 예정: `HTML` 노드 설정 화면

## 4-4-4. Code in Python

앞 단계에서 추출한 `title[]`, `url[]` 배열을 아이템 단위 데이터로 바꾸기 위해 Python 코드 노드를 사용합니다.

- **Mode:** `Run Once for All Items`
- **Language:** `Python`

```python
BASE_URL = "https://blog.n8n.io"

data = _items[0]["json"]
titles = data.get("title", [])
urls = data.get("url", [])

n = min(len(titles), len(urls))

out = []
for i in range(n):
    out.append({
        "json": {
            "title": titles[i],
            "path": urls[i],
            "url": f"{BASE_URL}{urls[i]}",
            "index": i
        }
    })

return out
```

이 코드의 목적은 다음과 같습니다.

- 제목과 URL 배열 길이를 맞춥니다.
- 각 글을 하나의 아이템으로 변환합니다.
- 상대 경로 URL을 절대 경로 URL로 바꿉니다.

즉, 후속 단계에서 상세 페이지를 개별적으로 순회할 수 있도록 데이터 구조를 정리하는 단계입니다.

> 이미지 삽입 예정: `Code in Python` 설정 화면

## 4-4-5. Fetch Blog Content

이제 각 블로그 상세 페이지의 HTML을 가져옵니다.

- **Method:** `GET`
- **URL:** `{{ $('Code in Python').item.json.url }}`
- **Authentication:** `None`
- **Send Query Parameters / Send Headers / Send Body:** 모두 `Off`

앞 단계에서 만든 절대 URL을 기준으로 각 상세 페이지를 요청하게 됩니다.

> 이미지 삽입 예정: `Fetch Blog Content` 설정 화면

## 4-4-6. Extract Blog Content

마지막으로 상세 페이지에서 필요한 정보를 추출합니다.

- **Operation:** `Extract HTML Content`
- **Source Data:** `JSON`
- **JSON Property:** `data`

### Extraction Value #1

- **Key:** `content`
- **CSS Selector:** `.post-content`
- **Return Value:** `HTML`
- **Return Array:** `Off`

### Extraction Value #2

- **Key:** `author`
- **CSS Selector:** `.post-hero-author-name`
- **Return Value:** `HTML`
- **Return Array:** `Off`

### Extraction Value #3

- **Key:** `publishDate`
- **CSS Selector:** `.post-date, time`
- **Return Value:** `HTML`
- **Return Array:** `Off`

이 단계가 끝나면 각 블로그 글마다 다음과 같은 구조화 데이터가 만들어집니다.

- 제목
- URL
- 본문 HTML
- 저자
- 발행일

즉, 웹 페이지를 단순히 읽는 수준을 넘어 이후 데이터 저장, 요약, 분석에 활용할 수 있는 정형 데이터 형태로 전환하는 워크플로우가 완성됩니다.

> 이미지 삽입 예정: `Extract Blog Content` 설정 화면

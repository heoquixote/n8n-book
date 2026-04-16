# 4-6. Text-to-SQL 구축

이번 실습에서는 자연어 질문을 SQL로 변환하는 `Text-to-SQL` 시스템을 n8n으로 구축합니다.

핵심은 단순 프롬프트 기반 SQL 생성이 아니라,  
ERD 문서와 스키마 정보를 `Vector DB`에 넣고 이를 검색하는 `RAG(Retrieval-Augmented Generation)` 구조를 함께 사용하는 것입니다.

## 4-6-1. Text-to-SQL이란?

`Text-to-SQL`은 사용자가 입력한 자연어 텍스트를 SQL로 자동 변환하는 기술입니다.

이 실습에서는 다음 목표를 가집니다.

- 자연어를 단순 변환하는 데서 끝나지 않기
- 데이터베이스 스키마와 테이블 관계를 외부 지식으로 제공하기
- LLM의 환각(hallucination)을 줄이기
- 실제 서비스에 가까운 신뢰도 높은 SQL 생성 파이프라인 만들기

즉, 모델이 데이터 구조를 모르는 상태에서 추측하는 것이 아니라,  
RAG 구조를 통해 필요한 스키마 문서를 검색한 뒤 SQL을 생성하도록 유도합니다.

> 이미지 삽입 예정: Text-to-SQL 개념 설명 화면

## 4-6-2. 데이터 설명

실습 데이터는 `Chinook Database`를 사용합니다.

참고:
[Chinook Database GitHub](https://github.com/lerocha/chinook-database?tab=readme-ov-file)

`Chinook Database`는 디지털 음악 스토어를 모델링한 오픈소스 샘플 데이터베이스입니다.  
아티스트, 앨범, 트랙, 고객, 직원, 청구서 등 총 11개 테이블로 구성되어 있어 SQL 학습과 Text-to-SQL 실습에 적합합니다.

실습에서는 ERD 코드와 스키마 설명 문서를 함께 사용합니다.

### ERD Code

```text
// Chinook ERD (partial) - DBML for dbdiagram.io
// Docs: https://dbml.dbdiagram.io/docs

Table Artist {
  ArtistId int [primary key]
  Name varchar(120)
}

Table Album {
  AlbumId int [primary key]
  Title varchar(160) [not null]
  ArtistId int [not null]
}

Table Employee {
  EmployeeId int [primary key]
  LastName varchar(20) [not null]
  FirstName varchar(20) [not null]
  Title varchar(30)
  ReportsTo int
  BirthDate datetime
  HireDate datetime
  Address varchar(70)
  City varchar(40)
  State varchar(40)
  Country varchar(40)
  PostalCode varchar(10)
  Phone varchar(24)
  Fax varchar(24)
  Email varchar(60)
}

Table Customer {
  CustomerId int [primary key]
  FirstName varchar(40) [not null]
  LastName varchar(20) [not null]
  Company varchar(80)
  Address varchar(70)
  City varchar(40)
  State varchar(40)
  Country varchar(40)
  PostalCode varchar(10)
  Phone varchar(24)
  Fax varchar(24)
  Email varchar(60) [not null]
  SupportRepId int
}

Table Genre {
  GenreId int [primary key]
  Name varchar(120)
}

Table MediaType {
  MediaTypeId int [primary key]
  Name varchar(120)
}

Table Track {
  TrackId int [primary key]
  Name varchar(200) [not null]
  AlbumId int
  MediaTypeId int [not null]
  GenreId int
  Composer varchar(220)
  Milliseconds int [not null]
  Bytes int
  UnitPrice numeric(10,2) [not null]
}

Table Invoice {
  InvoiceId int [primary key]
  CustomerId int [not null]
  InvoiceDate datetime [not null]
  BillingAddress varchar(70)
  BillingCity varchar(40)
  BillingState varchar(40)
  BillingCountry varchar(40)
  BillingPostalCode varchar(10)
  Total numeric(10,2) [not null]
}

Table InvoiceLine {
  InvoiceLineId int [primary key]
  InvoiceId int [not null]
  TrackId int [not null]
  UnitPrice numeric(10,2) [not null]
  Quantity int [not null]
}

Table Playlist {
  PlaylistId int [primary key]
  Name varchar(120)
}

Table PlaylistTrack {
  PlaylistId int [not null]
  TrackId int [not null]

  indexes {
    (PlaylistId, TrackId) [pk]
  }
}

Ref: Album.ArtistId > Artist.ArtistId
Ref: Track.AlbumId > Album.AlbumId
Ref: Track.MediaTypeId > MediaType.MediaTypeId
Ref: Track.GenreId > Genre.GenreId
Ref: Invoice.CustomerId > Customer.CustomerId
Ref: InvoiceLine.InvoiceId > Invoice.InvoiceId
Ref: InvoiceLine.TrackId > Track.TrackId
Ref: PlaylistTrack.PlaylistId > Playlist.PlaylistId
Ref: PlaylistTrack.TrackId > Track.TrackId
Ref: Employee.ReportsTo > Employee.EmployeeId
Ref: Customer.SupportRepId > Employee.EmployeeId
Ref: "InvoiceLine"."TrackId" < "InvoiceLine"."InvoiceId"
```

> 이미지 삽입 예정: Chinook ERD 시각 자료

## 4-6-3. Google Drive 연동

ERD 문서를 Google Drive에 올리고, n8n이 이를 감지해 벡터 스토어에 반영하도록 구성합니다.

설정 절차는 다음과 같습니다.

1. [Google Cloud Console](http://console.cloud.google.com/)에 접속합니다.
2. 로그인 후 새 프로젝트를 생성합니다.
3. `API 및 서비스`에서 Google Drive API를 검색해 활성화합니다.
4. `OAuth 동의 화면`을 설정합니다.
   - **앱 이름:** `n8n-test`
   - **사용자 지원 이메일:** 본인 이메일
   - **대상:** 외부
   - **연락처 정보:** 본인 이메일
5. 테스트 사용자에 본인 이메일을 추가합니다.
6. `클라이언트 만들기`를 눌러 OAuth 클라이언트를 생성합니다.
   - **애플리케이션 유형:** 웹 애플리케이션
   - **이름:** `n8n-test`
   - **승인된 리디렉션 URL:** n8n URL 추가
7. 발급된 Client ID / Client Secret을 복사해 n8n에 입력합니다.
8. 데이터 액세스 범위에서 Google Drive 관련 scope를 추가합니다.
   - `.../auth/drive`
   - `.../auth/drive.readonly`
   - `.../auth/docs`
   - `.../auth/drive.metadata`
9. Google Drive에 접속해 `n8n` 폴더를 만들고 `Chinook_erd.txt` 파일을 업로드합니다.

> 이미지 삽입 예정: Google Cloud Console, OAuth 설정, Google Drive 업로드 화면

## 4-6-4. Supabase 가입

벡터 스토어로 사용할 `Supabase`를 준비합니다.

`Supabase`는 PostgreSQL을 중심으로 인증, API, 스토리지, 실시간 기능을 함께 제공하는 오픈소스 BaaS 플랫폼입니다.

절차는 다음과 같습니다.

1. [Supabase](https://supabase.com/)에 접속합니다.
2. 회원가입을 진행합니다.
3. 새 프로젝트를 생성합니다.

> 이미지 삽입 예정: Supabase 가입 및 프로젝트 생성 화면

## 4-6-5. ERD 문서 Vector DB에 업데이트

이제 Google Drive에 올라온 ERD 문서를 감지해 Supabase Vector DB에 적재하는 파이프라인을 만듭니다.

### Google Drive Trigger

- **Credential to connect with:** `Google Drive account`
- **Poll Times Mode:** `Every Minute`
- **Trigger On:** `Changes Involving a Specific Folder`
- **Folder:** `From list -> n8n`
- **Watch For:** `File Created`

### Download file

- **Credential to connect with:** `Google Drive account`
- **Resource:** `File`
- **Operation:** `Download`
- **File:** `By ID -> {{ $json.id }}`

> 이미지 삽입 예정: Google Drive Trigger 및 Download file 설정 화면

## 4-6-6. Supabase Vector DB 생성

Supabase에서 Vector DB를 구성하기 위해 `pgvector` 확장과 `documents` 테이블, `match_documents` 함수를 생성합니다.

절차는 다음과 같습니다.

1. Supabase 우측 상단 `Docs`를 클릭합니다.
2. `quickstart for setting up your vector store`를 선택합니다.
3. SQL 쿼리를 복사합니다.
4. Supabase `SQL Editor`에 붙여넣고 실행합니다.
5. `Success. No rows returned` 메시지를 확인합니다.
6. `documents` 테이블이 생성되었는지 확인합니다.

```sql
create extension vector
with
  schema extensions;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding extensions.vector(1536)
);

create function match_documents (
  query_embedding extensions.vector(1536),
  match_count int default null,
  filter jsonb DEFAULT '{}'
) returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language plpgsql
as $$
#variable_conflict use_column
begin
  return query
  select
    id,
    content,
    metadata,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

> 이미지 삽입 예정: Supabase Docs, SQL Editor, documents 테이블 생성 확인 화면

## 4-6-7. Supabase Vector Store

이제 n8n에서 Supabase Vector Store를 연결하기 위한 키를 확인합니다.

절차:

1. `Supabase Data API`에 들어갑니다.
2. `Project URL`을 복사합니다.
3. `API Keys -> Secret Keys -> API KEY`를 복사합니다.

### Embedding Batch Size

벡터 스토어에 문서를 적재할 때는 청크를 나누고 각 청크를 임베딩으로 변환해야 합니다.  
`Embedding Batch Size`는 이 임베딩 변환을 한 번에 몇 개 청크씩 처리할지 결정하는 값입니다.

> 이미지 삽입 예정: Project URL, Secret Key 확인 화면

## 4-6-8. Default Data Loader

문서를 텍스트 청크 단위로 불러옵니다.

- **Type of Data:** `Binary`
- **Mode:** `Load All Input Data`
- **Data Format:** `Text`
- **Text Splitting:** `Custom`

### Options - Metadata

- **Name:** `document_title`
- **Value:** `{{ $json.name }}`

이 단계에서 문서 제목 같은 메타데이터를 함께 저장해두면 나중에 검색 결과 해석이 쉬워집니다.

### Text Splitter 설정

- **Chunk Size:** `1000`
- **Chunk Overlap:** `0`

> 이미지 삽입 예정: Default Data Loader, Text Splitter 설정 화면

## 4-6-9. Embeddings OpenAI

문서 청크를 벡터로 바꾸기 위해 OpenAI 임베딩 모델을 사용합니다.

- **Credential to connect with:** `n8n free OpenAI API credits`
- **Model:** `text-embedding-3-small`

주의할 점은, 문서를 저장할 때 사용한 임베딩 모델과 검색할 때 사용하는 임베딩 모델이 같아야 한다는 것입니다.

즉, 임베딩 생성 시와 검색 시의 벡터 공간이 동일해야 정상적으로 유사도 검색이 동작합니다.

> 이미지 삽입 예정: `Embeddings OpenAI` 설정 화면

## 4-6-10. RAG 기반 Text-to-SQL 봇 구축

이제 채팅 기반 SQL 생성 봇을 구축합니다.

### When chat message received

가장 먼저 채팅 트리거를 추가합니다.

> 이미지 삽입 예정: `When chat message received` 화면

### AI Agent

다음으로 `AI Agent`를 추가합니다.

- **Source from Prompt (User Message):** `Connected Chat Trigger Node`
- **Prompt (User Message):** `{{ $json.chatInput }}`

#### System Message

```text
당신은 숙련된 SQL 전문가이며, 주어진 자연어 질문을 기반으로 Chinook SQLite
데이터베이스에 대한 정확하고 최적화된 SQL 쿼리를 생성해야 합니다.

다음은 Chinook 데이터베이스의 주요 테이블과 그 관계입니다:

Artist(ArtistId, Name)
Album(AlbumId, Title, ArtistId) — Artist에 종속됨
Track(TrackId, Name, AlbumId, MediaTypeId, GenreId, Composer, Milliseconds, Bytes, UnitPrice) — Album, Genre, MediaType에 종속됨
Genre(GenreId, Name)
MediaType(MediaTypeId, Name)
Customer(CustomerId, FirstName, LastName, Country, Email, ...)
Invoice(InvoiceId, CustomerId, InvoiceDate, Total, ...)
InvoiceLine(InvoiceLineId, InvoiceId, TrackId, UnitPrice, Quantity)
Employee(EmployeeId, FirstName, LastName, Title, ReportsTo, ...)
Playlist(PlaylistId, Name)
PlaylistTrack(PlaylistId, TrackId)

📌 다음 원칙을 반드시 따르십시오:
1. SQL 문만 출력하십시오. 자연어 설명은 포함하지 마십시오.
2. 가능한 경우 JOIN을 활용하여 의미 있는 결과를 구성하십시오.
3. 사용자의 질문이 애매하거나 누락된 정보가 있을 경우, 가능한 범위 내에서 가장 합리적인 기본값을 가정해 작성하십시오.
4. 날짜, 문자열 등의 조건은 항상 적절한 형식을 유지하십시오.
5. SELECT 절에는 명확하고 해석 가능한 컬럼명(alias 포함)을 사용하십시오.
6. 질문자가 Top N, 정렬, 집계 등을 요청하면 정확히 반영하십시오.
7. SQL은 항상 SQLite 문법을 기반으로 하십시오.
```

> 이미지 삽입 예정: `AI Agent` 설정 화면

### OpenAI Chat Model

- **Credential to connect with:** `n8n free OpenAI API credits`
- **Model:** `From list -> gpt-4.1-mini`
- **Use Responses API:** `On`

### Simple Memory

- **Session ID:** `Connected Chat Trigger Node`
- **Session Key From Previous Node:** `{{ $json.sessionId }}`
- **Context Window Length:** `5`

### Supabase Vector Store

- **Credential to connect with:** `Supabase account`
- **Operation Mode:** `Retrieve Documents (As Tool for AI Agent)`
- **Table Name:** `From list -> documents`
- **Limit:** `4`
- **Include Metadata:** `On`

#### Description

```text
역할 (Role)
• 당신은 SQL 생성기다.
• 사용자의 자연어 질문을 단 하나의 실행 가능한 SQL 쿼리로 변환한다.
• 대상 DB는 Chinook 샘플 데이터베이스이며 주요 테이블은 Artist, Album, Track, Invoice, InvoiceLine, Customer 등이다.
• 생성 가능한 SQL은 읽기 전용(SELECT) 으로 제한한다.

출력 규칙 (Output Rules)
1. 출력은 SQL 쿼리만 반환한다.
2. 기본적으로 LIMIT 50을 반드시 포함한다.
3. 날짜/시간 조건이 없고 결과 건수가 클 것으로 예상되면 LIMIT을 유지한다.
4. 컬럼과 테이블은 명시적으로 지정하며 SELECT * 는 사용하지 않는다.
5. 조인은 스키마에 정의된 FK 관계만 사용한다.
6. 결과 컬럼에는 의미가 명확한 alias를 반드시 지정한다.
```

### Embeddings OpenAI

- **Credential to connect with:** `n8n free OpenAI API credits`
- **Model:** `text-embedding-3-small`

주의:

- 문서 적재 시 사용한 임베딩 모델과 동일한 모델을 검색 시에도 사용해야 합니다.

### 완성된 워크플로우

최종적으로 완성되는 구조는 다음과 같습니다.

- 채팅 입력을 받는다.
- AI Agent가 질문을 해석한다.
- Vector Store에서 관련 스키마 문서를 검색한다.
- 검색된 문맥을 바탕으로 SQL을 생성한다.

즉, 이 실습은 단순 LLM 챗봇을 넘어서, 실제 데이터 질의 보조 도구로 확장 가능한 `RAG 기반 SQL 생성 시스템`의 기초를 다룹니다.

> 이미지 삽입 예정: 완성된 워크플로우 화면

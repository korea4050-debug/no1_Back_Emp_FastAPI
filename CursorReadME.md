# CursorReadME — 프로젝트 구조 및 설명 (GraphQL 브랜치)

## 브랜치

**현재 브랜치: GraphQL** — FastAPI + Strawberry GraphQL, DB 없이 메모리 기반 직원 CRUD.

---

## 프로젝트 구조

```
no1_Back_Emp_FastAPI/
├── main.py              # FastAPI 앱 + Strawberry GraphQL 스키마
├── requirements.txt     # Python 의존성 목록
├── README.md            # 프로젝트 개요
├── CursorReadME.md      # 프로젝트 구조·설명 (본 문서)
├── .gitignore           # Git 제외 파일
└── venv/                # 가상환경 (패키지 설치 위치)
```

---

## 파일 설명

### main.py

FastAPI + **Strawberry GraphQL** 진입점. 직원(Emp) CRUD를 GraphQL Query/Mutation으로 제공합니다.

| 구분 | 설명 |
|------|------|
| **타입** | `Emp` (strawberry.type) — id, name, age, job, language, pay |
| **입력** | `EmployeeInput` (strawberry.input) — 생성/수정 시 사용 |
| **데이터** | `Employees` — 전역 리스트, DB 없이 메모리 저장 |
| **CORS** | `http://localhost:3000` 허용 |
| **엔드포인트** | `POST /graphql` (GraphQL 플레이그라운드 포함) |

#### GraphQL 스키마

| 구분 | 필드/뮤테이션 | 설명 |
|------|----------------|------|
| **Query** | `employees` | 직원 목록 조회 |
| **Mutation** | `createEmployee(input)` | 직원 추가 |
| **Mutation** | `updateEmployee(id, input)` | 직원 수정 |
| **Mutation** | `deleteEmployee(id)` | 직원 삭제 |

#### main.py 내부 구조 요약

```
Emp (strawberry.type)      → 직원 타입
EmployeeInput (strawberry.input) → 생성/수정 입력
Employees (List[Emp])      → 메모리 저장소
Query.employees()          → 직원 목록 조회
Mutation.createEmployee()  → 직원 추가
Mutation.updateEmployee()  → 직원 수정
Mutation.deleteEmployee()  → 직원 삭제
GraphQLRouter              → /graphql 라우트
```

---

### requirements.txt

| 패키지 | 버전 | 용도 |
|--------|------|------|
| fastapi | 0.128.7 | 웹 프레임워크 |
| pydantic | 2.12.5 | 스키마/검증 (FastAPI 의존) |
| starlette | 0.52.1 | ASGI 기반 |
| uvicorn | 0.40.0 | ASGI 서버 |
| strawberry-graphql | 0.291.3 | GraphQL 스키마·리졸버 |

---

### venv/

가상환경. `pip install -r requirements.txt`로 설치한 패키지는  
`venv\Lib\site-packages` 아래에 있습니다.

---

## 실행 방법

1. **가상환경 활성화** (PowerShell)
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
2. **의존성 설치** (strawberry-graphql 추가 시)
   ```powershell
   pip install -r requirements.txt
   ```
3. **서버 실행**
   ```powershell
   uvicorn main:app --reload --port 3001
   ```
4. **접속**
   - **GraphQL 플레이그라운드**: http://127.0.0.1:3001/graphql  
   - API 문서: http://127.0.0.1:3001/docs  

---

## GraphQL 사용 예시

**직원 목록 조회 (Query)**

```graphql
query {
  employees {
    id
    name
    age
    job
    language
    pay
  }
}
```

**직원 추가 (Mutation)**

```graphql
mutation {
  createEmployee(input: {
    name: "홍길동"
    age: 30
    job: "backend"
    language: "python"
    pay: 350
  }) {
    id
    name
  }
}
```

**직원 수정 (Mutation)**

```graphql
mutation {
  updateEmployee(id: "1", input: {
    name: "John Doe"
    age: 36
    job: "frontend"
    language: "react"
    pay: 450
  }) {
    id
    name
    pay
  }
}
```

**직원 삭제 (Mutation)**

```graphql
mutation {
  deleteEmployee(id: "4")
}
```

---

## 참고

- 데이터는 **DB 없이 메모리**에만 저장되며, 서버 재시작 시 초기 데이터로 돌아갑니다.
- 다른 브랜치: **Restful API** (REST 스타일), **main** 등은 별도 구조를 가질 수 있습니다.

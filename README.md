# FlowTrack

입출고 엑셀을 올리면 품목별 재고를 집계하고, 이상 징후를 찾아 리포트로 보여주는 물류 자동화 대시보드입니다.
리포트 화면에서 재고 상황을 자연어로 물어볼 수 있습니다.

`Python` `FastAPI` `Pydantic` `pandas` `OpenAI Function Calling` `Jinja2`

![재고 분석 리포트](docs/images/report.png)

> 앱에 들어 있는 샘플 엑셀로 실행한 화면입니다. API 키 없이 실행해 요약과 답변은 규칙 기반(mock)으로 나온 결과입니다.

## 주요 기능

| 기능 | 내용 |
|---|---|
| 엑셀·CSV 업로드 | 한글·영문 컬럼명 모두 인식, 형식이 잘못된 행은 제외 |
| 재고 집계 | 품목별 총입고, 총출고, 현재고, 출고율 계산 |
| 이상 징후 탐지 | 마이너스 재고, 과다 출고, 급감을 규칙으로 찾고 심각도 표시 |
| AI 요약 | 탐지 결과를 GPT-4o-mini가 문장으로 정리 |
| 재고 질의 | 에이전트가 필요한 도구를 골라 호출한 뒤 답변 |
| 엑셀 다운로드 | 재고 현황과 이상 징후를 시트로 나눠 저장 |

## 처리 흐름

```mermaid
flowchart LR
    A[엑셀 · CSV] --> B[ExcelService<br/>컬럼 통일 · 행 검증]
    B --> C[InventoryService<br/>품목별 집계]
    C --> D[이상 징후 탐지<br/>규칙 기반]
    D --> E[GPTService<br/>자연어 요약]
    E --> F[리포트 화면]
    F --> G[엑셀 다운로드]
    F <--> H[InventoryAgent<br/>질의응답]
```

## 에이전트 동작

질문을 받으면 아래 도구 중 필요한 것을 골라 호출합니다. 호출은 최대 6번으로 제한해 무한 반복을 막습니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant A as InventoryAgent
    participant L as GPT-4o-mini
    participant T as 도구
    U->>A: 재고가 위험한 품목이 있어?
    loop 최대 6번
        A->>L: 질문 + 도구 목록 + 지금까지의 결과
        L-->>A: 호출할 도구
        A->>T: 실행
        T-->>A: JSON 결과
    end
    L-->>A: 최종 답변
    A-->>U: 한국어 답변
```

| 도구 | 역할 |
|---|---|
| `get_stock_summary` | 품목별 현재고 요약 |
| `get_anomaly_alerts` | 탐지된 이상 징후 목록 |
| `get_item_detail` | 특정 품목의 입출고 이력 |
| `generate_report` | 전체 재고 분석 결과 |

`OPENAI_API_KEY`가 없으면 mock 응답으로 바뀌어, 키 없이도 전체 화면을 확인할 수 있습니다.

## 실행 방법

```bash
git clone https://github.com/SoyunJu/flowtrack.git
cd flowtrack
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdir -p app/static          # 정적 파일 폴더, 없으면 서버가 시작되지 않음
export OPENAI_API_KEY=...    # 선택, 없으면 mock 모드
uvicorn app.main:app --reload
```

`http://localhost:8000`에서 **샘플 엑셀 다운로드**를 누르면 바로 시험해 볼 파일을 받을 수 있습니다.

![업로드 화면](docs/images/upload.png)

### 엑셀 형식

| 날짜 | 품목코드 | 품목명 | 구분 | 수량 | 단위 (선택) |
|---|---|---|---|---|---|
| 2024-01-02 | A001 | 노트북 | 입고 | 100 | EA |
| 2024-01-05 | A001 | 노트북 | 출고 | 40 | EA |

## 테스트

```bash
pip install pytest
python -m pytest
```

엑셀 파싱, 재고 집계, 이상 징후 규칙을 검증하는 단위 테스트 9개가 있습니다.

## 구조

```
app/
├── controllers/   업로드 · 리포트 · 에이전트 API
├── services/      엑셀 파싱 · 재고 집계 · GPT 요약
├── agents/        도구 호출 에이전트
├── models/        Pydantic 모델
└── views/         Jinja2 화면
tests/             단위 테스트
```

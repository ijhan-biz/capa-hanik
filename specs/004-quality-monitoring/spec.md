# 기능 명세: 생산 품질 조회

**Feature Branch**: `feat/capa-dashboard` | **Created**: 2026-12-11

Prerequisites: none
Touches: app/src/app/page.tsx, app/src/app/_components/**, app/src/app/__tests__/**, app/src/app/dashboard/**, app/src/app/connection/**, app/src/features/quality-monitoring/**, app/src/lib/api-client.ts, app/src/lib/react-query.ts, app/src/types/api.ts, app/src/config/paths.ts, app/src/app/provider.tsx, app/src/app/layout.tsx, app/mock-server.ts, app/src/testing/mocks/handlers/**, app/src/testing/mocks/batches.ts, app/src/testing/mocks/db.ts, app/src/testing/test-utils.tsx, app/eslint.config.mjs, app/package.json, yarn.lock, app/e2e/tests/**, scripts/screen-acceptance.test.mjs, docs/ARCHITECTURE.md, docs/DOMAIN.md, docs/GLOSSARY.md, docs/FEATURE_MAP.md
Feature map: QUAL-01
Human gates: **/eslint.config.*, **/package.json, **/yarn.lock

## 사용자 시나리오와 인수 조건

품질 담당자는 첫 화면에서 전체 요약과 배치를 보고, 위험 배치만 골라 점검할 대상을 찾는다. 시정조치 없이도 조회를 끝까지 이용할 수 있다.

- **AC-1** Given 소유자가 품질 화면을 열 수 있고 3,240행의 원본이 있을 때, When 첫 화면에서 `GET /api/batches`로 배치 목록을 읽으면, Then 원본 데이터 행 순서로 `BATCH-0001`부터 `BATCH-3240`까지 중복 없이 연결되고, 처음에는 필터를 끈 전체 목록을 배치 번호 순서로 페이지를 넘겨 볼 수 있다.
- **AC-2** Given 품질 담당자가 상단 요약을 볼 때, When `GET /api/summary`의 결과를 확인하거나 위험 배치 필터를 바꾸면, Then 목록 필터와 관계없이 전체 배치 수·평균 불량률·위험 배치 수·평균 다운타임을 표시한다. 평균은 `DefectRate`와 `DowntimePercentage`의 배치별 단순 평균이며 각각 소수 둘째 자리까지 `%`로 표시한다.
- **AC-3** Given 불량률이 기준과 같거나 기준을 넘었지만 반올림하면 기준과 같아 보이는 배치가 목록에 있을 때, When 목록을 보거나 위험 배치만 필터를 켜면, Then 원래 값이 기준을 엄격히 초과한 배치만 빨간색과 위험 문구로 강조하고 필터를 켜면 그 배치만 남는다. 표시값만으로 기준과의 차이가 안 보이는 배치는 차이가 보이는 자릿수까지 표시하며, 반올림값이나 `DefectStatus`로 위험을 판정하지 않는다.
- **AC-4** Given 위험 배치 필터 결과가 비어 있을 때, When 담당자가 결과를 보면, Then 해당 배치가 없다는 안내를 보고 전체 목록으로 전환할 수 있다.
- **AC-5** Given 원본 또는 시험용 응답을 읽을 수 없거나 형식이 맞지 않을 때, When 사용자가 품질 화면을 열면, Then 가짜 0건이나 계산값 대신 불러올 수 없다는 안내와 다시 시도할 방법을 보고 내부 오류는 보지 않는다.
- **AC-6** Given 소유자가 아닌 사람이 비공개 화면을 열려고 할 때, When 요약이나 배치 목록을 요청하면, Then 기존 비공개 접근 경계가 화면과 데이터 접근을 막고 시험용 서버 자체는 전달되지 않는다.
- **AC-7** Given 아직 경고 기준을 저장하지 않은 브라우저에서 기본값 4.5%를 사용할 때, When 담당자가 기준을 바꾸고 새로고침하면, Then 그 브라우저에 변경값을 유지하며 목록의 강조·위험 필터와 상단의 위험 배치 수를 같은 기준으로 다시 계산한다.

## 요구사항

- 원본은 읽기 전용이다. 배치 번호 부여·표시·필터가 CSV를 바꾸거나 원본 행을 재배열하지 않는다.
- `main` 원본과 기본 기준으로 전체 3,240개, 위험 376개, 평균 불량률 2.75%, 평균 다운타임 2.50%가 나온다. 예를 들어 `BATCH-0291`은 불량률이 4.503809006523755%라 4.5%를 넘는다.
- 브라우저에 저장한 같은 경고 기준을 목록·요약·다음 슬라이스의 신규 조치 판정에서 공유한다. 첫 슬라이스는 공통 데이터 및 요청 계약과 배치 모델을 소유하고 이후 슬라이스는 조회를 대신 구현하지 않는다.
- 회사 계정 로그인, 이메일 발송, 엑셀 다운로드는 포함하지 않는다.

## Clarifications

- 2026-12-11 요청: “레포 main의 data/manufacturing_defect_dataset.csv(3,240행)를 연습용 Mock API (GET /api/batches, GET /api/summary)로 제공하고, 각 행에 행 순서대로 BATCH-0001~3240 번호를 붙여 줘.”
- 2026-12-11 요청: “상단 KPI 요약: 전체 배치 수, 평균 불량률, 위험 배치 수, 평균 다운타임”
- 2026-12-11 요청: “배치 목록 & 필터: 불량률 4.5 초과 배치를 빨간색으로 강조하고, 위험 배치만 모아보기 필터 제공”
- 2026-12-11 [Q-005](../../docs/OPEN_QUESTIONS.md#대시보드-인터뷰): “threshold=1a, precision=2a, summary=3a, entry=4a, afterSave=5a”. 선택지의 뜻은 [브리프](brief.md#choices), 기존 결정의 출처는 [업무 지도](../../docs/DOMAIN.md) 참조.

# 기능 명세: 배치 시정조치

**Feature Branch**: `feat/capa-dashboard` | **Created**: 2026-12-11

Prerequisites: 004-quality-monitoring
Touches: app/src/app/_components/**, app/src/app/__tests__/**, app/src/app/dashboard/**, app/src/features/corrective-actions/**, app/src/types/api.ts, app/src/testing/mocks/db.ts, app/src/testing/mocks/handlers/**, app/mock-server.ts, app/eslint.config.mjs, .gitignore, app/e2e/tests/**, docs/ARCHITECTURE.md, docs/DOMAIN.md, docs/GLOSSARY.md, docs/FEATURE_MAP.md
Feature map: CAPA-01
Human gates: **/eslint.config.*

## 사용자 시나리오와 인수 조건

품질 담당자는 조회 화면에서 위험 배치를 선택해 조치 한 건을 남기고, 다시 열어 내용을 보거나 변경한다. 저장한 뒤 성공 안내와 함께 목록의 같은 위치로 돌아간다.

- **AC-1** Given 조치가 없는 위험 배치가 목록에 있을 때, When 담당자가 배치를 열고 가짜 담당자와 조치 내용을 입력해 저장하면, Then `열림` 상태로 그 배치에 연결된 시정조치 한 건이 `action_items`에 저장되고 성공 안내와 함께 목록의 같은 위치로 돌아간다.
- **AC-2** Given 기존 조치가 있는 배치에서 담당자가 검토를 시작했을 때, When 담당자·내용을 수정하거나 상태를 `열림 → 진행 → 완료` 순서로 바꿔 저장하면, Then 성공 안내와 함께 목록의 같은 위치로 돌아가고 재조회할 때 같은 한 건에 반영되며 배치가 더 이상 위험하지 않아도 전체 목록에서 그 조치를 열고 수정할 수 있다.
- **AC-3** Given 필수 입력이 비어 있거나 상태를 건너뛰거나 되돌리려 할 때, When 저장하면, Then 기존 저장값은 변하지 않고 잘못된 입력이나 상태를 알려 주며, 입력한 내용이 남아 있어 고쳐서 다시 시도할 수 있다.
- **AC-4** Given 배치가 없거나 목록에서 쓰는 현재 경고 기준으로 새 조치를 만들 수 있는 위험 배치가 아닐 때, When 조치를 열거나 신규 등록을 요청하면, Then 찾을 수 없거나 등록할 수 없는 이유를 안내하고 목록으로 돌아갈 수 있으며 저장하지 않는다.
- **AC-5** Given 담당자가 입력을 마친 뒤 시험용 저장 공간에 장애가 날 때, When 저장을 누르면, Then 성공으로 표시하지 않고 입력한 내용을 남겨 다시 시도할 수 있게 안내한다. 저장이 성공한 조치는 같은 Codespace에서 시험용 서버를 재시작한 후에도 다시 열 수 있다.
- **AC-6** Given 두 탭에서 같은 배치의 조치를 동시에 등록하거나 수정할 때, When 앞선 변경 뒤 오래된 화면에서도 저장하면, Then 중복과 의도치 않은 덮어쓰기를 막고 최신 내용을 확인할 수 있게 안내한다.
- **AC-7** Given 소유자가 아닌 사람이 접근할 때, When 조치 조회나 저장을 시도하면, Then 기존 비공개 접근 경계가 거부하고 조치가 노출되거나 바뀌지 않는다.

## 요구사항

- 기록은 배치당 한 건이다. 배치가 위험하지 않으면 신규 조치를 만들 수 없다. 기존 조치의 수정은 현재 위험 여부와 무관하다.
- 담당자와 조치 내용은 실제 사내 데이터나 실명을 넣지 않는 연습용 입력이다. 저장 값이나 내부 주소를 저장소, 테스트 로그, 증거에 포함하지 않는다.
- Codespace 삭제 이후 복구 및 외부 서비스로의 전달은 제외한다.

## Clarifications

- 2026-12-11 요청: “사용자가 등록한 시정조치 내역은 Mock DB (action_items)에 저장해 줘.”
- 2026-12-11 요청: “위험 배치를 클릭해 담당자, 조치 내용, 상태(열림/진행/완료)를 저장·변경”
- 2026-12-11 요청: “실제 사내 로그인 연동, 이메일 자동 발송, 엑셀 다운로드”는 제외한다.
- 2026-12-11 [Q-005](../../docs/OPEN_QUESTIONS.md#대시보드-인터뷰): “threshold=1a, precision=2a, summary=3a, entry=4a, afterSave=5a”. 선택지의 뜻은 [브리프](../004-quality-monitoring/brief.md#choices), 기존 결정의 출처는 [업무 지도](../../docs/DOMAIN.md) 참조.

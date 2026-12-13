# 10. API

서버는 `http://127.0.0.1:8765`(포트는 실행 시 바뀔 수 있음)에서만 열립니다. 화면도 이 API를 그대로 씁니다. 질문과 문서 등록은 오래 걸리므로 **작업을 만들고(`202`) 결과를 따로 조회**하는 방식입니다.

## 엔드포인트

| 메서드 | 경로 | 용도 |
|---|---|---|
| GET | `/api/health` | 서버 상태 |
| GET | `/api/models` | 사용할 수 있는 모델 목록 |
| GET | `/api/model/connections` | 모델 연결 상태 |
| POST | `/api/model` | 사용할 모델 선택 (`provider`: `local` / `cloud`, `model`) |
| POST | `/api/model/cloud-key` | 클라우드 API 키 저장 (OS 키체인) |
| GET | `/api/documents` | 자료함 문서 목록 |
| POST | `/api/documents/upload` | PDF 등록 (`202`, 작업 ID 반환) |
| PATCH | `/api/documents/{document_id}` | 문서 제목·사용 여부(`title`, `active`) 변경 |
| GET | `/api/documents/{document_id}` | 문서 정보 |
| GET | `/api/documents/{document_id}/page-layouts` | 쪽 레이아웃 |
| GET | `/api/documents/{document_id}/pages/{page}` | 쪽 이미지 |
| GET | `/api/documents/{document_id}/pages/{page}/region` | 쪽의 일부 영역 이미지 |
| GET | `/api/documents/{document_id}/pages/{page}/text` | 쪽 텍스트 |
| GET | `/api/documents/{document_id}/chunks/{chunk_id}` | 청크와 원문 위치 |
| GET | `/api/documents/{document_id}/pages/{page}/text-layer` | 쪽의 글자 레이어 (원문에서 글자 선택·검색용) |
| POST | `/api/queries` | 질문 (`202`, 작업 ID 반환) |
| GET | `/api/jobs/{job_id}` | 질문·등록 작업의 진행 상태와 결과 |
| GET | `/api/sessions` | 대화 세션 목록 |
| POST | `/api/sessions` | 대화 세션 만들기 (`201`) |
| GET | `/api/sessions/{session_id}` | 세션 내용 (`include_checkpoints`로 압축 기록 포함) |
| GET | `/api/sessions/{session_id}/checkpoints` | 세션 압축 기록 |
| PATCH | `/api/sessions/{session_id}` | 세션 정보 변경 |
| DELETE | `/api/sessions/{session_id}` | 세션 삭제 |
| POST | `/api/sessions/{session_id}/compact` | 긴 대화를 요약해 압축 |
| GET | `/api/plugins/chunk-graph/status` | 청크 관계 지도 플러그인 상태 |
| GET | `/api/plugins/chunk-graph` | 청크 관계 지도 데이터 (`doc_ids`, `session_id`) |

## 질문 보내기 (`POST /api/queries`)

| 필드 | 형식 | 설명 |
|---|---|---|
| `question` | 문자열, 1~4,000자 | 질문 |
| `document_ids` | 목록, 최대 20개 | 대상 문서. 질의 모드는 0개도 허용 |
| `mode` | `qa` (기본) / `search` | `search`는 검색 결과만 반환하며 문서 1개 이상 필요 |
| `top_k` | 정수, 기본 5 | 검색 후보 수 |
| `conversation_history` | 목록, 최대 50턴 | 앞 대화 (`question`, `answer`, `route`) |
| `previous_job_id` | 32자리 16진수 | 앞 질문의 작업 ID |
| `previous_turn_job_id` | 32자리 16진수 | 형식 변경·범위 정정·되묻기 수락 같은 후속 질문의 기준이 되는 바로 앞 턴 |
| `session_id` | `s_` + 24자리 16진수 | 대화를 저장할 세션 |
| `comparison_context` | 객체 | 화면이 보관한 정량 비교 이력 |

```bash
curl -s -X POST http://127.0.0.1:8765/api/queries -H 'Content-Type: application/json' -d '{"question":"2025년 경상운영비는 얼마인가요?","document_ids":["<문서 ID>"]}'
```

```bash
curl -s http://127.0.0.1:8765/api/jobs/<job_id>
```

## 결과의 주요 필드

| 필드 | 의미 |
|---|---|
| `status_label` | 답변 완료 / 일부 확인 / 확인 필요 |
| `summary_text` | 답변 문장 |
| `verified_claims[]` | 주장별 `claim_text`, `verdict`(supported / contradicted / insufficient), `evidence_refs` |
| `sources[]` | `document_title`, `pages`, `excerpt`, `highlight_block_ids` |
| `unconfirmed_items` | 확정하지 않은 내용과 이유 |
| `route` | 선택된 업무 (T-01~T-05) |
| `model` | 사용한 모델 |

## 오류 응답 예

| 상황 | 응답 |
|---|---|
| 검색 모드에서 검색어가 비어 있음 | `400` 검색어를 입력해 주세요. |
| 검색 모드에서 문서를 고르지 않음 | `400` 검색할 문서를 선택해 주세요. |
| 등록되지 않은 문서 ID | `400` 등록되지 않은 문서가 포함되어 있습니다. |
| 비활성 문서 포함 | `400` 비활성 문서가 포함되어 있습니다. |
| 없는 작업 ID | `404` 작업을 찾을 수 없습니다. |

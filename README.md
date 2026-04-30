# resume-tailor

> JD(채용공고)를 채점 기준표로 변환하고, 이력서의 각 경험을 PHER 구조로 재구성하는 Claude Code 스킬

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blueviolet)](https://claude.ai/code)

---

## JD는 채용 요구사항이 아니라 채점 기준표다

토스, 카카오 같은 회사의 JD를 자세히 보면 "이런 분을 찾습니다" 옆에 이런 문장이 있다:

> *"문제 정의 → 가설 수립 → 실행 및 검증 → 결과 형식으로 작성해 주세요"*

이건 이력서 작성 팁이 아니다. **채점 기준표다.**

resume-tailor는 JD에 숨어있는 평가 기준을 꺼내서, 이력서의 각 경험을 그 기준에 맞게 재구성한다.

---

## 변환 예시

**Before** — 전형적인 업무 나열형

```
결제 시스템 개발 및 고도화를 담당하였습니다.
다양한 PG사 연동 및 결제 플로우를 구현하였습니다.
```

**After** — PHER 구조로 재구성

```
[P] 기존 결제 응답 시간이 3초를 초과하여 결제 단계 이탈률이 15%에 달했습니다.
    PG사 동기 호출이 병목임을 APM 데이터로 확인했습니다.

[H] 동기 HTTP 호출을 비동기 큐 기반으로 전환하면 응답 시간을 1초 이내로 낮출 수
    있다고 가설을 세웠습니다. Redis Streams 대신 Kafka를 선택한 이유는
    재처리와 감사 로그 요구사항 때문이었습니다.

[E] 백엔드 3명과 함께 Kafka 기반 비동기 결제 파이프라인을 2개월간 설계·구현했습니다.
    장애 시 재시도 로직과 idempotency key 전략을 직접 설계하고 코드 리뷰를 주도했습니다.

[R] 응답 시간 3초 → 0.8초, 결제 이탈률 15% → 4%로 개선.
    분산 시스템의 장애 전파 방지 설계(Bulkhead, Circuit Breaker)를 실전으로 익혔습니다.
```

---

## 설치

Claude Code 터미널에서:

```bash
/plugin install https://github.com/SeokRae/resume-tailor
```

---

## 사용법

스킬 실행 후 JD 파일과 이력서 파일 경로를 입력한다.

```
이력서 분석해줘
```
```
JD 기반으로 이력서 고쳐줘 @jd.md @resume.md
```

실행 후 `_workspace/resume-tailor/YYYY-MM-DD-NNN/`에 저장:

| 파일 | 내용 |
|------|------|
| `03_gap_report.md` | 갭 분석 리포트 (🔴/🟡/🟢 분류) |
| `04_interview_notes.md` | 딥 인터뷰 기록 |
| `05_resume_revised.md` | **개선된 이력서** |
| `05_change_log.md` | Before/After 전체 비교 |

---

## 5-Phase 프로세스

각 Phase 완료 후 사용자 확인을 받고 다음으로 넘어간다.

```
Phase 1  JD 분석
         JD에서 평가 기준표 추출 — 명시 기준, 숨은 기준, 키워드 맵
         이력서 작성 가이드 발견 시 최우선 채점 기준으로 활용
         ↓
Phase 2  이력서 감사
         각 경험의 PHER 완성도 측정
         JD 기준 ↔ 경험 매핑 매트릭스
         ↓
Phase 3  갭 분석
         🔴 Critical (미커버) / 🟡 Weak (증거 부족)
         🟢 Strong (충족) / ⚪ Irrelevant (JD와 무관)
         리라이트 우선순위 결정
         ↓
Phase 4  딥 인터뷰
         갭 유형별 맞춤 질문으로 이력서에 못 담은 디테일 발굴
         AI가 만들어 내는 게 아니라 사용자에게서 꺼내는 사실
         ↓
Phase 5  리라이트
         PHER 구조로 경험 재구성 + Before/After 비교
         6단계 검증 (사실 보존 · JD 커버리지 · PHER · 키워드 · 분량 · 자연스러움)
```

---

## PHER 프레임워크

| 요소 | 핵심 질문 |
|------|----------|
| **P** Problem | 왜 이 일을 했나? 어떤 문제가 있었나? |
| **H** Hypothesis | 왜 이 방법을? 다른 선택지는 왜 안 됐나? |
| **E** Execution | 누구와, 어떤 역할로, 어떤 의사결정에 참여했나? |
| **R** Result | 수치로 말할 수 있는 결과는? 그래서 뭘 배웠나? |

---

## 철칙

| 철칙 | 내용 |
|------|------|
| **사실 보존** | 원본 이력서와 딥 인터뷰에 없는 수치·경험은 AI가 생성하지 않는다 |
| **JD 기준 우선** | 일반적인 "좋은 이력서" 기준이 아닌 해당 JD의 기준에 최적화한다 |
| **단계 확인** | Phase 간 자동 진행 없음 — 사용자가 각 단계 결과를 확인 후 승인한다 |

---

## 기여

PHER 예시, 인터뷰 질문, JD 분석 패턴 추가를 환영합니다.
[CONTRIBUTING.md](CONTRIBUTING.md)를 먼저 읽어주세요.

Issue 종류:
- 🐛 [버그 리포트](https://github.com/SeokRae/resume-tailor/issues/new?template=bug_report.md)
- ✨ [기능 제안](https://github.com/SeokRae/resume-tailor/issues/new?template=feature_request.md)
- 📝 [PHER 예시 추가](https://github.com/SeokRae/resume-tailor/issues/new?template=pher_example.md)

---

## 라이선스

MIT

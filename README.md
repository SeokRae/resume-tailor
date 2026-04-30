# resume-tailor

> JD(채용공고)를 채점 기준표로 변환하고, 이력서의 각 경험을 PHER 구조로 재구성하는 Claude Code 스킬 플러그인

## 핵심 인사이트

채용 JD는 "이런 사람을 원한다"가 아니라 **"이렇게 써오면 통과시켜줄게"** 에 가깝다.
JD 안에는 평가 기준이 구조화되어 숨어 있다. 이 스킬은 그것을 꺼내서 이력서에 반영한다.

## 사용법

### 설치

```bash
# Claude Code에서 실행
/install seokrae/resume-tailor
```

### 실행

```
# 파일 경로로 실행
/resume-tailor @path/to/jd.md @path/to/resume.md

# 또는 그냥 명령 후 경로 입력
/resume-tailor
```

### 출력 파일

실행 후 `_workspace/resume-tailor/YYYY-MM-DD-NNN/` 에 저장:

| 파일 | 내용 |
|------|------|
| `01_jd.md` | JD 원문 |
| `02_resume_original.md` | 이력서 원문 |
| `03_gap_report.md` | 갭 분석 리포트 |
| `04_interview_notes.md` | 딥 인터뷰 기록 |
| `05_resume_revised.md` | **개선된 이력서** |
| `05_change_log.md` | Before/After 비교 |

## 5-Phase 프로세스

```
Phase 1: JD 분석
  └─ JD에서 평가 기준·키워드·숨은 요구사항 추출
  └─ 이력서 작성 가이드 발견 시 최우선 채점 기준으로 활용

Phase 2: 이력서 감사
  └─ 각 경험의 PHER 완성도 측정
  └─ JD 기준 ↔ 경험 매핑 매트릭스

Phase 3: 갭 분석
  └─ 🔴 Critical / 🟡 Weak / 🟢 Strong / ⚪ Irrelevant 분류
  └─ 리라이트 우선순위 결정

Phase 4: 딥 인터뷰
  └─ 갭 유형별 맞춤 질문으로 미작성 디테일 발굴
  └─ AI가 만들어내는 게 아닌 사용자에게서 꺼내는 사실

Phase 5: 리라이트
  └─ PHER 구조로 경험 재구성
  └─ Before/After 비교 + 6단계 검증
```

## PHER 프레임워크

| 요소 | 의미 |
|------|------|
| **P** — Problem | 어떤 문제를 해결했는가 |
| **H** — Hypothesis | 왜 이 방법을 선택했는가 |
| **E** — Execution | 누구와, 어떤 역할로 실행했는가 |
| **R** — Result | 수치로 표현 가능한 결과 + 배운 점 |

## 철칙

- **사실 보존**: AI가 수치나 경험을 만들어 내지 않는다
- **JD 기준 우선**: 일반적 이력서 팁이 아닌 해당 JD 기준에 최적화
- **Phase 간 사용자 확인**: 자동으로 넘어가지 않는다

## 라이센스

MIT

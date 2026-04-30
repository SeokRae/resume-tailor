# 기여 가이드

resume-tailor에 기여해 주셔서 감사합니다.

## 기여할 수 있는 것들

- **버그 리포트**: 스킬이 의도와 다르게 동작하는 경우
- **PHER 예시 추가**: `references/pher-template.md`에 더 좋은 변환 예시
- **인터뷰 질문 개선**: `references/interview-questions.md`에 더 효과적인 질문
- **JD 유형 추가**: `references/jd-analysis-framework.md`에 새로운 JD 패턴
- **번역**: 영어권 사용자를 위한 English 버전 스킬

## 시작하기

```bash
git clone https://github.com/SeokRae/resume-tailor
cd resume-tailor
```

Claude Code에서 로컬 스킬 테스트:
```bash
# Claude Code 실행 후 스킬 직접 참조
claude --skill ./skills/resume-tailor/SKILL.md
```

## 브랜치 전략

```
main          # 배포 브랜치 (직접 커밋 금지)
feature/xxx   # 새 기능
fix/xxx       # 버그 수정
docs/xxx      # 문서 개선
```

항상 `main`에서 분기:
```bash
git checkout main && git pull origin main
git checkout -b feature/your-feature
```

## 커밋 메시지

[Conventional Commits](https://www.conventionalcommits.org/) 형식:

```
feat: 새 JD 유형 분석 패턴 추가
fix: Phase 4 인터뷰 종료 조건 수정
docs: PHER 예시 — 데이터 분석 케이스 추가
refactor: rewrite-checklist 항목 순서 재정렬
```

## PR 체크리스트

- [ ] `main`에서 분기했는가
- [ ] 변경 목적이 명확한가 (PR 설명 작성)
- [ ] 스킬을 직접 실행해서 테스트했는가
- [ ] 관련 reference 파일도 함께 수정했는가

## reference 파일 수정 기준

| 파일 | 수정 기준 |
|------|----------|
| `pher-template.md` | 예시가 실제 경험 기반이고, 변환 전후가 뚜렷할 때 |
| `jd-analysis-framework.md` | 실제 JD에서 발견된 새로운 패턴일 때 |
| `interview-questions.md` | 실제 인터뷰에서 효과를 검증한 질문일 때 |
| `rewrite-checklist.md` | 기존 체크리스트로 놓친 문제가 발견됐을 때 |

## SKILL.md 수정 시

SKILL.md는 스킬의 핵심 동작을 정의합니다. 수정 시:
- 5대 원칙과 4대 철칙은 변경하지 않는다
- Phase 흐름 변경은 반드시 Issue로 논의 후 진행
- 사실 보존 철칙을 약화시키는 변경은 허용하지 않음

## 질문

Issue를 열거나 Discussion을 활용해 주세요.

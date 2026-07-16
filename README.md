# .github

`pollux-o4-labs` org 공용 **community health files** 저장소.

- 여기의 파일들은 org 내 **자체 템플릿이 없는 레포**에 default(fallback)로 적용됩니다.
- 개별 레포에 같은 파일이 있으면 그 레포의 것이 우선(override)합니다.
- default 는 **default 브랜치**에 머지돼야 적용됩니다.

## 수록 항목

| 파일 | 용도 |
|---|---|
| `.github/ISSUE_TEMPLATE/config.yml` | 이슈 선택 화면 설정 |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | 버그 리포트 폼 |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | 기능 요청 폼 |
| `.github/pull_request_template.md` | PR 기본 템플릿 |
| `.github/DISCUSSION_TEMPLATE/q-a.yml` | Q&A 토론 폼 |
| `.github/DISCUSSION_TEMPLATE/ideas.yml` | Ideas 토론 폼 |

> discussion 폼은 **파일명 = 카테고리 슬러그**로 바인딩됩니다(`q-a` → Q&A, `ideas` → Ideas).
> 소스 레포의 카테고리 슬러그가 다르면 파일명을 맞춰야 적용됩니다.

## 적용 확인

머지 후 org 내 아무 레포에서 **New issue** / **New pull request** 를 눌러 폼이 뜨는지 확인하세요.

## MR Rules
### MR Check
**Gitlab CI에서 MR 생성할 때 검사 자동화**
> 아래 항목을 만족하지 못하면 `merge` 비활성화
1. Coding 컨벤션
2. 테스트 실행 결과(Success or Fail)
3. 테스트 커버리지

> 코드 리뷰를 충분히 진행하고 문제가 없다면 `merge approved`
- `feat branch` ➡ `dev branch`
  - 팀원 모두의 `merge approved`가 남겨진다면 `merge`
- `dev branch` ➡ `main branch`
  - 멘토님들의 `merge approved`가 남겨진다면 `merge`

## Merge Request
### 제목
`[브랜치 이름] 해당 이슈 제목`

### 본문
```
## 📋 구현 내용

> 작업 내용에 대한 개요

- 상세 내용 1
- 상세 내용 2

## 🔍 테스트 케이스
- 해당 MR에서 수행한 테스트 내용 1
- 해당 MR에서 수행한 테스트 내용 2

## 📢 코멘트
- 추가로 공유 또는 논의할 내용

@팀원 태그
```

## 참고사항
[테스트 커버리지](https://github.com/G-GCELL/.github/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80)
## 📋 Git Convention

### Format

`branch-type/#issue-id`

### Rule

- 적절한 브랜치 생성
- 작업 후 해당 브랜치를 생성했던 브랜치로 PR
- 작업 완료된 브랜치는 삭제

### Branch Type

- `main` : 기준이 되는 브랜치로 제품을 배포하는 브랜치
- `develop` : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 Merge
- `feature` : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 Merge
- `hotfix` : master 브랜치로 배포를 했는데 버그가 생겼을 때 긴급 수정하는 브랜치
- `refactor` : dev에서 분기해서 사용하되, 기존 코드를 수정하는 경우에만 사용하는 브랜치

### Reference

[Git 브랜치 전략 (feat. Git Flow, Github Flow)](https://hudi.blog/git-branch-strategy/)

[[GitHub] Git 브랜치의 종류 및 사용법 (5가지)](https://blog.dnd.ac/types-of-git-branch/)



## Commit Message 규칙

## format

```bash
$ <type>: <subject> (#issue-id) -- 헤더
  <BLANK LINE>                  -- 빈 줄
  <body>                        -- 본문
  <BLANK LINE>                  -- 빈 줄
  <footer>                      -- 바닥 글
```

- 제목과 본문을 빈 행으로 구분한다
- **type은 소문자로 작성한다 (ex. feat, fix)**
- 제목을 50글자 내로 제한
- 제목 첫 글자는 대문자로 작성
- 제목 끝에 마침표 넣지 않기
- 제목은 명령문으로 사용하며 과거형을 사용하지 않는다
- 본문의 각 행은 72글자 내로 제한
- 어떻게 보다는 무엇과 왜를 설명한다

### Commit Type

- `feat` - 새로운 기능 추가
- `fix` - 버그 수정
- `build` - 빌드 관련 파일 수정
- `ci` - CI관련 설정 수정
- `docs` - 문서(문서 추가, 수정, 삭제)
- `style` - 스타일(코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없는 경우)
- `refactor` - 코드 리팩토링
- `test` - 테스트(테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없는 경우)
- `chore` - 기타 변경사항(빌드 스크립트 수정 등)

### Footer

**꼬리말 규칙**

- 꼬리말은 optional이고 이슈 트래커 ID를 작성한다.
- 꼬리말은 "유형: #이슈 번호" 형식으로 사용한다.
- 여러 개의 이슈 번호를 적을 때는 쉼표로 구분합니다.

> **ex) Closed #44**
> 

**이슈 트래커 유형**

- `Fixes`: 이슈 수정 중 (아직 해결되지 않은 경우)
- `Closed`: 이슈를 해결했을 때 사용
- `Ref`: 참고할 이슈가 있을 때 사용
- `Related to`: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
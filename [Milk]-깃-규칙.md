## Branch 규칙
### 네이밍
master: 마일스톤에 배포할 브랜치
develop:  다음 마일스톤을 준비하는 브랜치
feature: 기능 개발 브랜치
feature/back-기능명
feature/front-기능명
## Issue 규칙
### 목적
- 제목으로 목적 알림
  - [분야/기능] ex) [BE/store]
- 코드적으로 공유가 필요할 때
- 팀 이슈 (내 코드가 아닌 팀원의 코드에서 발생한 문제가 나에게 영향이 있을 때)
- 개인 이슈 
- 라벨
  - enhancement : 기능의 추가
  - refactoring : 코드 구조, 리팩토링
  - bug : 버그 
  - question : 도와주세요! 모르겠어요.
- 내용 
  - 해결 방법
## Commit 규칙
- 한국어로 쓰기
- 명사 형태로 제목 쓰기 
- 내용은 알아서
- prefix
  - feat : 새로운 기능에 대한 커밋
  - fix : 버그 수정에 대한 커밋
  - build : 빌드 관련 파일 수정에 대한 커밋
  - chore : 그 외 자잘한 수정에 대한 커밋(변수명, 자잘한 수정)
  - docs : 문서 수정에 대한 커밋
  - refactor : 코드 리팩토링에 대한 커밋
  - test : 테스트 코드 수정에 대한 커밋
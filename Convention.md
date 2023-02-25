## 브랜치 컨벤션
- **Feature Branch** 전략을 따라 main, develop, feature 브랜치를 갖는다.
- develop 브랜치를 default branch로 설정하고 개발한다.
- develop 브랜치에서 기능 단위의 feature 브랜치를 생성한다.

### 브랜치 네이밍
- feature 브랜치 명은 `feature/이슈 번호`와 같이 작성한다.
- ex) feature/1, feature/2 ...

***

## 커밋 컨벤션
[#이슈번호] type: 커밋 메시지

### type
```
#   [커밋 타입]  리스트
#   feat      : 기능 (새로운 기능)
#   fix       : 버그 (버그 수정)
#   design    : CSS 등 사용자 UI 디자인 변경
#   refactor  : 리팩토링
#   style     : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   docs      : 문서 (문서 추가, 수정, 삭제)
#   test      : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore     : 기타 변경사항 (빌드 스크립트 수정 등)
#   rename    : 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우
#   remove    : 파일을 삭제하는 작업만 수행한 경우
```
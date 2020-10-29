## 이번주 목표
- 스키마 설계
- GitHub workflow 적응하기
- ncloud 생성
  - mysql 서버 생성
  - nodejs 서버 생성
- Sequelize modeling
- express app 환경설정
  - dotenv
  - JWT 활용하여 stateless한 서버 어플리케이션 지향
- React.js
  - 웹서버를 따로 두거나?
  - express static에 접근하게 하거나?
- 로그인
  - 로컬 로그인 제외하고 github oAuth 로그인 구현
  - 프론트 페이지 react로 만들어보기
  - JWT 활용
- 이슈 목록 화면
  - 필요한 값들은 db에 hard insert하는식으로
    (label, milestone 등등)
  - 기능은 완성못하더라도 조작하기전에 보이는 화면 구성해보기

## 기능 목록
// 작성중
- 로그인
  - 사용자는 github로 로그인 버튼을 클릭한다.
  - github oAuth 페이지로 리다이렉트되면 사용자는 github에 로그인한다.
  - 사용자는 당 app의 회원정보 권한 요청을 승인한다.
  - 이슈 목록 화면으로 리다이렉트한다.

## 설계

### DB 스키마

![image](https://user-images.githubusercontent.com/34783156/97530131-c99a9d80-19f4-11eb-8faf-a39448cef950.png)

- User
    - id
    - username
    - pw (저는필요없다고봅니다.)
    - salt
    - 프로필사진주소??
- Issue
    - FK
        - Author (1:N)
            - deletedAt: 
            - updatedAt: 
        - Milestone (1:N)
            - deletedAt: 
            - updatedAt: 
        - Assignee (1:N)
            - deletedAt: 
            - updatedAt: 
    - title
    - content
      issue의 첫 comment는 그냥 issue에 포함된것처럼.
    - isOpened: open/close
    - authorId: `User`
    - createDate: `date`
    - milestoneId
- IssueLabel (pivot table)
    - issueId
    - labelId
- IssueAssignee (pivot table)
    - issueId
    - assigneeId (userID로하는게맞나???)
- Label
    - name
    - description(null)
    - color(not null)
- Milestone
    - title(not null)
    - dueDate(DATETIME, null)
    - isOpened(boolean): opened/closed
    - description(null)
- Comment
    - issueId
    - authorId: `User`
    - content
    - createDate

### 백엔드 API
- 로그인
- 이슈 목록 화면 GET

### 프론트엔드 컴포넌트 나누기?
// todo

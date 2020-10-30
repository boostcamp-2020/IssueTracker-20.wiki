# THE ISSUE CRACKER
> 네이버 부스트캠프 5기, 팀프로젝트
> 이슈 트래커 웹 애플리케이션

### 배포주소 : http://issue20.kro.kr


<a href="https://imgur.com/Fxwql7D"><img src="https://i.imgur.com/Fxwql7D.png" title="source: imgur.com"  width="300px" /></a>


### CRACKERs :cookie:
* 🚑 ‍J060 김해람 [@ramram1048](https://github.com/ramram1048)
* 👨‍ J075 박상신 [@pkiop](https://github.com/pkiop)
* 👩‍ J089 박지홍 [@hongzzi](https://github.com/hongzzi)
* ‍🎉 J160 이지우 [@leejiwoo2002](https://github.com/leejiwoo2002)

  
 <br>

## 팀 그라운드

### 목표
기능완성보다 함께 성장하는 과정에 중점!  
지식편차가 있으니 짝프로그래밍으로 학습과 개발을 동시에 진행해보기로 합니다.

### 전체적인 task 관리

![](https://i.imgur.com/YGyI0An.jpg)
1. 가장 최소 단위의 작업(task)을 하나의 issue로 등록
   - 언제든 할 일거리가 떠오르면 issue를 등록합니다.
3. 등록된 issue는 project의 `To Do` column에 자동으로 등록됨
![](https://i.imgur.com/6Bk8M3D.jpg)
4. 매일 scrum에서 `To Do` column을 보고 각자 작업할 내용 교차확인
   - 자신이 작업하기로 할 내용은 `In Progress` column으로 이동
   - Assignee에 자기 자신을 지정
5. develop branch를 fetch하고 새 feature branch를 만들어 checkout
6. 개발🛠
7. issue를 완수하면 commit에 해당 issue 번호를 첨부
   예: `resolve #43`
7. 작업한 branch를 GitHub에 push
8. GitHub에서 작업한 branch를 develop branch에 pull request. 
   - 그룹 멤버들을 reviewer로 등록
   - commit 이력을 참고하면서 Linked Issue에 issue 번호 첨부
10. 모두의 approve를 받으면 PR을 올린 사람이 merge
    merge한 뒤 남은 branch는 delete한다.
    - 완료된 issue는 `Done` column으로 자동으로 이동됨
13. 다음 작업을 찾아갑시다~🏃‍♂️

### branch 관리

![](https://i.imgur.com/JiROhuu.png)

- master: 배포가 진행되는 branch. develop에서 master로 merge되면
  GitHub Actions를 통해 자동으로 서버에 배포된다.
- develop: 작업한 내역을 중간 취합하는 branch.
  모든 작업 branch들은 develop에 merge하는 것을 원칙으로 한다.
  `package.json`, `package-lock.json`은 예외적으로 develop에 직접 push한다.
- 그 외: 각 Task를 실제로 개발한 branch.
  `feat-login-fe`, `fix-css` 등 자유롭게 이름을 지어 만들고 develop에 PR보낸다.
  merge되면 삭제한다.

### project 관리

일단은 단일 project를 사용하기로 했습니다.

1. 생성된 issue들은 자동으로 project의 `To Do` column에 배치된다.
2. 작업을 시작하기로 하면 담당자가 해당 issue를 `In Progress` column에 수동으로 옮기고 자기 자신을 assignee에 지정
3. 작업이 완성되면 담당자가 PR을 생성한다. 
   모든 멤버들이 리뷰하고 Approve하면 담당자가 merge한다.
   merge가 완료되면 연결된 issue가 자동으로 close되면서 `Done` column으로 옮겨진다.
* Week1 활동
![](https://i.imgur.com/p1L2Eoj.png)

## 우리들의 일지

### 월
> 만나서 반갑습니다! 서로에 대해 알아가는 시간 :sunflower: 
- 아이스 브레이킹
- 팀 그라운드 룰 지정
- backlog 작성
- 기획서 분석
- ERD 작성

### 화
- DevOps
    - ncloud, mysql 세팅 및 도메인 설정
    - 프로젝트 기본 설정 - 웹팩 바벨
    - Master Branch 자동 배포 적용
- BE
    - 시퀄라이즈 모델 작성

### 수
- 멋진 팀 이름과 로고가 순식간에 만들어졌다...😲
- FE
    - 로그인 프론트 페이지 구현
    - React Router 적용 _ 짝프로그래밍
    - Private Route 작성 (custom router component)
- BE
    - GitHub 로그인 API 구현


### 목
> 수원 망포에서 모같코 ! :coffee: 

<a href="https://imgur.com/kmOxJ7b"><img src="https://i.imgur.com/kmOxJ7b.jpg" title="source: imgur.com" width="300px"/></a>

- DevOps
    - Develop Branch 빌드 테스트 설정
    - 배포 및 코드 프리징
- FE
    - 로그인 프론트 페이지 개선
    - Prop-types 적용
    - Styled-component 글로벌, ThemeProvider 세팅
    - Common Components 작성 (Button) _ 짝프로그래밍
    - JWT Cookie 분석 후 Auth 체크 로직 완성
    - Issue 페이지 개발 시작
- BE

## 주요 개발 리소스

- VSCode
  - Eslint extension
  - markdownlint extension
  - Live Share extension
- GitHub Actions
  - 자동 배포
  - PR 및 develop branch의 빌드 가능성 확인
- Zoom + 그림판

# 1102 스프린트 회의록

TL;DR: 이번주는 이슈 관련된 부분들 모두 해소를 목적으로 합니다!

## 페이지 목록
### 로그인
![](https://i.imgur.com/jzgdArM.png)

### 이슈 목록
![](https://i.imgur.com/FQNJcyG.png)

### 이슈 작성
![](https://i.imgur.com/6rrmvof.png)

- MD서식을 다 적용하지는 않고 이미지만

### 이슈 상세
![](https://i.imgur.com/r6Zw6Ww.png)

- MD는 이미지만

### 레이블 목록
![](https://i.imgur.com/hirutTN.png)

### 마일스톤 목록
![](https://i.imgur.com/nZHr4YU.png)

### 마일스톤 작성
![](https://i.imgur.com/GZHPYUF.png)

## 페이지별 작업량 예측
|구분|이지우|박지홍|김해람|박상신|평균|
|---|---|---|---|---|---|
|로그인|완료|완료|완료|완료|-|
|이슈 목록|2|2|1.5 + 3|F2.0 B1.5|3|
|이슈 작성|1|2|0.5 + 2|F1.0 B1.0|1.8|
|이슈 상세|2.5|3|1 + 3|F1.5 B1.0|3|
|레이블 목록|2|1.5|0.5 + 2|F1.0 B0.5|1.8|
|마일스톤 목록|1.5|1.3|0.5 + 1|F0.4 B0.1|1.2|
|마일스톤 작성|0.8|0.2|1|F0.3 B0.2|0.6|
|합|9.8|11|16|10.5|11.8|
``단위 : md``

## 개발 목표 도출
- 이슈 목록
    - 백엔드 
        - 기본 조회: `GET /issues`
          이 주소로 접근하면 기본적으로 open issue만 보인다.
        - 쿼리 대응
          1안
          `GET /issues?is=open&author=asdf1234&labels=haha,hoho&milestone=4.1.0&assignee=qwer5678`
          2안
          `GET /issues?q=<프론트엔드 검색창에 들어가는 내용>`
        - Mark as 기능: `POST /issues/markas`
        - `GET /assignees`
        - `GET /labels`
        - `GET /milestones`
    - 클라이언트
        - Filters
            - 클릭 시 선택가능한 필터 보여주기
            - 해당 필터 선택 시 값(ex: is:open author:@me 등) 필터 검색창에 입력하기
            - Clear current search query, filters, and sorts 버튼
        - Labels, Milestones
            - 선택 가능한 필터 개수 뱃지로 보여주기
            - 클릭 시 해당 목록 페이지로 이동
        - New Issue
            - 클릭 시 이슈 작성 페이지로 이동
        - 이슈 목록 상단 영역
            - 체크박스
                - 전체 체크 여부 및 선택된 이슈 개수 표시
            - 우측 버튼들
                - 클릭 시 필터 가능 조건 팝업 띄우기
        - 이슈 목록
            - 기본 상태 : is:open, is:issue 해당 이슈 보여주기
            - 필터 값에 따라 해당되는 이슈 목록 보여주기
        - 이슈
            - Open/Closed, 제목, 작성자, 작성시간, Assignee 프로필 이미지, Comment 갯수 표시
- 이슈 작성
    - 클라이언트
        - issue form
            - form(title, contents) 등록
            - 이미지 업로드 및 마크다운 문법 추가하는 기능
            - onChange 이벤트 발생 시 2초 동안 text area내의 문자열 수 보여주기
        - 사이드바
            - 미니 모달(팝업)구현
            - 한번 요청할 때 목록값 다 받아오고 자동완성 구조로 구현
    - 백엔드
        - `POST /issue`
            - request body
                - title, contents, assignees, labels, milestone
        - `GET /assignees`
        - `GET /labels`
        - `GET /milestones`
- 이슈 상세
    - FE
        - Edit 버튼 
            - `제목 수정 Form`
            - `이슈 내용 수정 Form`
        - Close Issue 버튼
        - Issue의 정보
        - Comment 작성 Form
        - Comment 목록
            - `작성자`
            - `내용`
            - `작성시간`
        - 사이드바
            - `Assignees 목록`
            - `Labels 목록`
            - `Milestone 및 진행률`
    - BE
        - 제목 수정 API
        - ISSUE의 정보 API
            - `open / close`
            - `작성자`
            - `오픈된 시간`
            - `comment 갯수`
            - `Assignees 목록`
            - `Labels 목록`
            - `Milestone 및 진행률`


## API 명세 도출

> 예시

### 기능 이름
|Method|URL|description|
|-|-|-|
|Post|/auth/login|정보를 보내주면 로그인을 합니다|

#### Request (GET은 query string, 이외에는 request body)
```
내용
```

#### Response
```
내용
```

### API 목록

* `POST /issues` [이슈 작성](#Issue-작성)
* `GET /issues` [이슈 목록](#Issue-목록)
  * 필터 기능도 여기에 query string으로 포함되야함.
* `GET /issues/:id` [이슈 상세](#Issue-상세)
* `PATCH /issues/:id` [이슈 수정](#Issue-수정)
* `POST /issues/status` [이슈 열기/닫기](#이슈-열기/닫기)
* `GET /assignees` [assignee 지정가능한 유저 목록](#assignee-지정가능한-유저-목록)
* `POST /comments` [코멘트 추가](#Comment-추가)
* `GET /issues/:id/comments` [코멘트 목록](#Comment-목록)
* `PATCH /comments/:id` [코멘트 수정](#Comment-수정)
* `POST /images` [이미지 첨부](#Image-첨부)
* -- 
* `GET /labels` [레이블 목록](#Labels-목록)
* `POST /labels` [레이블 추가](#Labels-추가)
* `PATCH /labels/:id` [레이블 수정](#Labels-수정)
* `DELETE /labels/:id` [레이블 삭제](#Labels-삭제)
* -- 
* `GET /milestones` [마일스톤 목록](#Milestone-목록)
* `POST /milestones` [마일스톤 추가](#Milestone-추가)
* `PATCH /milestones/:id` [마일스톤 수정](#Milestone-수정)
* `DELETE /milestones/:id` [마일스톤 삭제](#Milestone-삭제)


### Issue 작성
|Method|URL|description|
|-|-|-|
|POST|/issues|작성한 이슈를 등록합니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    title: '이슈 제목',
    contents: '이슈 내용',
    assignees: [],
    labelsId: [],
    milstoneId: 1
}
```

#### Response
200: 
```
{
    id: 1, // 생성된 이슈 아이디 반환해주기
    message: 'success',
}
```
500: 
```
{
    message: 'database error'
}
```
### Issue 목록
|Method|URL|description|
|-|-|-|
|GET|/issues|이슈 목록을 불러옵니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    // 필터 조건 넣기
}
```

#### Response
```
{
    issues: Array<Issue>
    [
        {
            issueId: 1,
            isOpened: true,
            title: 'string',
            createDate: '1999-10-10',
            author: User{
                id: 2,
                nickname: 'hongzzi',
            },
            lables: Array<Lable>[],
            milestone: Milstone{ },
            assignees: Array<User>[]
            commentCount: number
        }
    ]
}
```

### Issue 수정
|Method|URL|description|
|-|-|-|
|PATCH|/issues/:id|이슈를 수정한다.|

#### Request (GET은 query string, 이외에는 request body)
```json
{
    isOpened: "boolean" || null,
    title: "string" || null,
    assigneeIds: Array<number> || null
    labelIds: Array<number> || null
    milestoneId: number || null
}
```

#### Response
성공: ```200```
```json
{
    message: "success"
}
```

### Issue 상세
|Method|URL|description|
|-|-|-|
|GET|/issues/:id|이슈 상세 화면에 필요한 정보를 받아온다.|

#### Request (GET은 query string, 이외에는 request body)
```json
{}
```

#### Response
성공: 200
```json=
{
  title: String,
  isOpened: Boolean,
  createDate: Date,
  author: User {
    id: Number,
    username: String,
    profilePictureURL: String // "https://~~~~~~.png"
  },
  contents: Comment {
    id: Number,
    content: String,
    createDate: Date,
    author: User {
      id: Number,
      username: String,
      profilePictureURL: String
    }
  },
  comments: Array<Comment> [
    {
      id: Number,
      content: String,
      createDate: Date,
      author: User {
        id: Number,
        username: String,
        profilePictureURL: String
      }
    },
    ...
  ],
  assignees: Array<User> [
    {
      id, username, profilePictureURL
    },
    ...
  ],
  labels: Array<Label> [
    {
      id: Number,
      color: String, // "#eeeeee"
      description: String
    },
    ...
  ],
  milestone: null | Milestone {
    id: Number,
    title: String,
    progress: Number, // 0, 33, ..., 100
  },
}
```

### Comment 추가
|Method|URL|description|
|-|-|-|
|POST|/comments|이슈에 댓글을 등록합니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    issueId: 1,
    contents: 'new contents',
}
```

#### Response
200: 
``` 
{
    message: 'success'
}
```
### Comment 목록
|Method|URL|description|
|-|-|-|
|GET|/issues/:id/comments|이슈 번호에 속한 댓글 목록을 가져옵니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    comments: Array<Comment>[
        ...
    ]
}
```

#### Response
```
{
    message: 'success'
}
```
### Comment 수정
|Method|URL|description|
|-|-|-|
|PATCH|/comments/:id|댓글을 수정합니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    contents: 'edit text',
}
```

#### Response
```
{
    message: 'success'
}
```

### Labels 목록
|Method|URL|description|
|-|-|-|
|GET|/labels|label 목록을 가져 옵니다.|

#### Request (GET은 query string, 이외에는 request body)
```json
{
    // empty
}
```

#### Response
```json
{
    labels: [
        Label {
            id: 1,
            description: 'Label 설명',
            color: '#FFFFFF',
        },
        ...
    ]
}
```

### Labels 추가
|Method|URL|description|
|-|-|-|
|POST|/labels|label을 하나 추가합니다.|

#### Request (GET은 query string, 이외에는 request body)
```json
{
    description: 'Label 설명',
    color: '#FFFFFF',
}
```

#### Response
```json
{
    message: 'success'
}
```
### Labels 수정
|Method|URL|description|
|-|-|-|
|PATCH|/labels/:id|레이블 아이디를 이용해 수정요청을 보냅니다.|

#### Request (GET은 query string, 이외에는 request body)
```json
{
    name: 'name' || null,
    description: 'description' || null,
    color: '#FFFFFF' || null
}
```

#### Response
```json
{
    message: 'success'
}
```
### Labels 삭제
|Method|URL|description|
|-|-|-|
|DELETE|/labels/:id|레이블 아이디를 이용해 삭제요청을 보냅니다.|

#### Request (GET은 query string, 이외에는 request body)
```
{
    // empty
}
```

#### Response
```
{
    message: 'success'
}
```



### 이슈 열기/닫기
|Method|URL|description|
|-|-|-|
|POST|/issues/status|1개 이상의 method를 open/close|
- 이슈 목록 / 이슈 상세에서 사용
- author, assignee가 아니더라도 누구나 모든 issue를 open/close할 수 있음 (로그인만 되있으면)

#### request body
```json
{
  issues: Array<Number> // issue ids
  isOpen: Boolean
}
```

#### Response
성공: 200
```json
{
  message: "success",
}
```

잘못된 request 형식: 400
```json
{
  message: "Invalid parameter.",
}
```

### assignee 지정가능한 유저 목록
|Method|URL|description|
|-|-|-|
|GET|/assignees| 지정가능한 assignee 목록을 가져온다. |

#### Request (GET은 query string, 이외에는 request body)
```json
{
  // empty
}
```

#### Response
status : ```200```
```json
{
  assignees: [
    User {
      id: 1,
      username: "유저네임",
      prfilePictureURL: "유저이미지"
    },
    ...
  ]
}
```


### Milestone 목록
|Method|URL|description|
|-|-|-|
|GET|/milestones|전체 milestone 목록을 받아옵니다|

#### Request (GET은 query string, 이외에는 request body)
```json
{
    //empty
}
```

#### Response
status : ```200```
```json
{
    milestones: [
        {
            id: 1,
            title: "스프린트1",
            dueDate: "2020-06-12",
            isOpened: true,
            description: "이번 배포를 위한 스프린트",
            progress: number,
            opened: number,
            closed: number
        },
        {
            id: 2,
            title: "스프린트2",
            dueDate: "2020-11-12",
            isOpened: false,
            description: "다음 배포를 위한 스프린트",
            progress: number,
            opened: number,
            closed: number
        }
    ]
}
```

### Milestone 추가
|Method|URL|description|
|-|-|-|
|POST|/milestones|새로운 milestone을 생성합니다|

#### Request body
```json
{
    title: "스프린트 프로젝트",
    dueDate: "2020-11-12",
    description: "부캠 7주차 프로젝트",
}
```

#### Response
status : ```200```
```json
{
    message: "success"
}    
```

### Milestone 수정
|Method|URL|description|
|-|-|-|
|PATCH|/milestones/:id|생성된 milestone을 수정합니다|

#### Request body
```json
{
    title: "수정할 제목",
    dueDate: "2020-11-21",
    isOpened: true,
    description: "수정할 description"
}
```

#### Response
status : ```200```
```json
{
    message: "success"
}
```

### Milestone 삭제
|Method|URL|description|
|-|-|-|
|DELETE|/milestones/:id|기존의 milestone을 삭제합니다|

#### Request body
```json
{
}
```

#### Response
status : ```200```
```json
{
    message: "sccess"
}
```

### Image 첨부
|Method|URL|description|
|-|-|-|
|POST|/photos|이슈 작성/코멘트 작성 단계에서 이미지를 첨부할 때 이용한다.|

#### Request body
```

```

#### Response
status : ```200```
```json
{
    message: "sccess"
}
```


<details>
<summary>공동작업(SR)</summary>
<ul>
<li>아이디어 선정 및 선정된 아이템에 대한 개발 컨셉 설정</li>
<li>Figma를 이용한 초기 WireFrame 작성</li>
<li>Miro를 이용한 Flow chart 작성</li>
<li>DBdiagram을 이용한 Schema 초안 작성</li>
<li>API 초안 작성</li>
</ul>
</details>

<details>
<summary>정인수(백엔드)</summary>
<b>1. 백엔드 공동작업</b>
<ul>
<li>백엔드 개발 환경 설정 (세션기반 서버 로직, Route 분기점 설계, Module 설치)</li>
<li>데이터베이스 설계, Sequelize기반 모델 작성 및 1:N 관계 설정</li>
<li>MVC패턴 기반 Model, Controller 작성</li>
</ul>

***

<b>2. 폴더 관리</b>
<ul>
<li>Sequelize 1:N 관계를 이용하여 폴더 정보 및 해당 폴더가 가지고 있는 정상 링크 및 정지된 링크 개수 조회</li>
</ul>

***

<b>3. node-schedule 모듈을 이용한 링크 상태 관리</b>
<ul>
<li>링크의 기간을 검사하여 링크 생성일 기준 7일동안 방문하지 않은 링크를 정지시키는 기능 구현 </li>
</ul>

***

<b>4. AWS 를 이용한 배포</b>
<ul>
<li>EC2 & RDS : 서버 및 데이터베이스 구성</li>
<li>S3 : 클라이언트 배포</li>
<li>Route53 : 서버 도메인 발급 및 설정</li>
<li>ELB : 트래픽 관리</li>
<li>ACM : SSL  인증서 관리</li>
</ul>
</details>

<details>
<summary>이봄결(백엔드)</summary>
<b>1. 백엔드 공동작업</b>
<ul>
<li>백엔드 개발 환경 설정 (세션기반 서버 로직, Route 분기점 설계, Module 설치)</li>
<li>데이터베이스 설계, Sequelize기반 모델 작성 및 1:N 관계 설정</li>
<li>MVC패턴 기반 Model, Controller 작성</li>
</ul>

***

<b>2. 사용자 관리</b>
<ul>
<li>구글 로그인, 사용자 정보 조회, 사용자 정보수정</li>
<li>사용자가 가지고 있는 폴더 및 링크 정보 조회</li>
</ul>

***

<b>3. 폴더 관리</b>
<ul>
<li>폴더 생성, 폴더 수정(폴더이름, 카테고리, 폴더 설명), 폴더 삭제</li>
<li>폴더 카테고리 필터링(개발, 여행, 요리)</li>
</ul>

***

<b>4. 링크 관리</b>
<ul>
<li>전체 링크 상태에 관한 필터링</li>
<li>링크가 추가된 생성일 시점 7일 기준으로 이전 링크, 이후 링크 갯수 조회</li>
</ul>
</details>

<details>
<summary>박상록(프론트엔드)</summary>

<b>1. Index페이지</b>
<ul>
<li>배경화면 애니메이션 구현</li>
</ul>

***

<b>2. 메인페이지</b>
<ul>
<li>메인페이지 UI 제작 </li>
<li>즐겨찾기 그룹 콤포넌트 제작</li>
<li>서버로부터 받아온 정보 렌더링</li>
<li>즐겨찾기 그룹("밭"으로 표현) 추가 삭제 기능 구현, 모달 제작</li>
<li>즐겨찾기 카테고리 별 필터 기능 구현</li>
<li>7일이상 방문하지  않은 즐겨찾기("썩은 감자"로 표현) 필터기능 구현</li>
<li>콤포넌트 애니메이션 구현</li>
<li>즐겨찾기 콤포넌트("감자"로 표현) 제작</li>
<li>메인페이지 UI 제작 </li>
<li>즐겨찾기 그룹 콤포넌트 제작</li>
<li>즐겨찾기 그룹 추가 삭제 기능 구현, 모달 제작 </li>
<li>즐겨찾기 카테고리 별 필터 기능 구현</li>
<li>7일이상 방문하지  않은 즐겨찾기 필터기능 구현</li>
<li>콤포넌트 애니메이션 구현</li>
<li>즐겨찾기 콤포넌트 제작</li>
</ul>

***

<b>3. 전체 적 구조 설계</b>
<ul>
<li>react-router-dom을 이용한 코드 리팩토링</li>
<li>코딩 컨벤션 도입</li>
</ul>

***

</details>

<details>
<summary>이종원(프론트엔드)</summary>

<b>1. Index페이지</b>
<ul>
<li>로그인 레이아웃 및 기능 </li>
<li>회원가입 레이아웃 및 기능 </li>
<li>유효성 검사 기능 구현</li>
<li>CSS 디테일링</li>
</ul>

***

<b>2. 메인페이지</b>
<ul>
<li>메인페이지 CSS 디테일 작업</li>
<li>링크 및 정지된 링크 갯수 렌더</li>
<li>링크 담는 폴더 생성 기능 구현</li>
<li>폴더에 유저 링크 렌더</li>
</ul>

***

<b>3. 마이페이지</b>
<ul>
<li>서버 데이터 기반 유저정보 렌더</li>
<li>회원정보 수정 기능 </li>
<li>레이아웃 및 구조 설계 </li>
<li>CSS 디테일링 작업</li>
<li>유효성 검사 기능 구현입</li>
</ul>

***

<b>4. 사용설명서</b>
<ul>
<li>모듈을 이용한 애니메이션 구현</li>
<li>레이아웃 및 구조 설계</li>
</ul>

***

</details>

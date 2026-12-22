<img src="./profile.svg" width="100%" alt="Dongyeong Jeong · Software Engineer" />

<p align="center">
  <strong>웹과 앱을 개발하는 정동영입니다.</strong>　<a href="https://www.linkedin.com/in/yeongj/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" /></a><br>
  사용자, 운영자, 개발자 등 사람들이 반복하는 일을 줄이는 데 관심이 있습니다.
</p>

## 경력 · 에듀유러닝

**프리랜서 개발자**　`2025.08–현재`

- **학원 운영 SaaS** · 학생·학부모 앱, 관리자 웹, 서버 API 개발
  - 과제·시험 결과 공개 API와 앱 연동 · 자녀별 성적·해설 조회 분리
  - 학생 검색과 과제 초안 작성을 돕는 관리자용 AI 도우미 제안·개발
  - 교육 앱 간 커뮤니티 계정 연동 설계 · 공통 웹뷰에서 게시글 작성·복원 검증
  - AWS 스테이징 CI/CD 개선 · 배포 경로 통합 및 실패 후 수동 복구 없는 재배포 지원
- **수업 운영 시스템** · 출결·성적 관리 웹과 API
  - 구글 시트로 관리하던 출결을 관리자 웹으로 이관 · QR 연속 스캔 구현
  - 출결 화면 부분 갱신 적용 · 스캔부터 결과 표시까지 중앙값 **1.71초 → 1.03초** (전후 각 100건 테스트)
  - 조교 간 OMR 검수 인계 지원 · 동시 수정 시 답안 비교 후 덮어쓰기 여부 선택
- **투자 교육 플랫폼** · Flutter 앱, 웹, Django API
  - 필터별 강의 목록 캐싱 · 응답 순서가 뒤바뀌어도 마지막으로 선택한 조건의 결과만 표시
  - 강의별 반복 조회 제거 · SQL 실행 횟수 **202회 → 2회** (2026.07 로컬 테스트, 비로그인·모의 강의 100개)
  - 다른 브라우저에서 이메일을 인증해도 원래 화면에서 회원가입을 이어가도록 개선
- **의류 쇼핑몰** · 운영자·구매자용 웹 개발
  - 상품·주문·배송 관리 화면 구현 · 교환·반품 신청 단계 표시 개선
  - 결제창을 닫으면 적립금이 묶이는 문제 재현 · 미결제 주문 취소 전 승인 상태 재확인
  - 주문 당시 금액 보존 · 적립금 복원 한도를 실제 차감액으로 제한
- **의료 컨시어지 서비스** · 고객 웹과 CMS 개발
  - 글 작성 중 모바일 화면을 확인할 수 있도록 편집기 옆 실시간 미리보기 제안·적용

**개발 인턴**　`2026.07–08` · 프리랜서와 병행

- **학원 운영 SaaS** · 신규 서비스 개발 참여
  - 학생·학부모용 앱과 강사용 수업 관리 웹 개발
- **수업 운영 시스템** · 기존 고객사 서비스 유지보수
  - Jenkins 빌드 설정 수정 · 배포 시 파일 권한 복구 절차 보완

## 기술 사용 경험

### 자주 사용하는 기술

<table>
<tr>
  <td width="112" nowrap><strong>웹&nbsp;·&nbsp;앱</strong></td>
  <td width="642">
    <img align="middle" width="113" alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
    <img align="middle" width="77" alt="React" src="https://img.shields.io/badge/React-202D3D?style=flat-square&logo=react&logoColor=61DAFB" />
    <img align="middle" width="87" alt="Next.js" src="https://img.shields.io/badge/Next.js-121820?style=flat-square&logo=nextdotjs&logoColor=white" />
    <img align="middle" width="131" alt="Flutter / Dart" src="https://img.shields.io/badge/Flutter_%2F_Dart-02569B?style=flat-square&logo=flutter&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>서버</strong></td>
  <td width="642">
    <img align="middle" width="69" alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
    <img align="middle" width="121" alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-39752A?style=flat-square&logo=springboot&logoColor=white" />
    <img align="middle" width="87" alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
    <img align="middle" width="87" alt="Django" src="https://img.shields.io/badge/Django-0C6045?style=flat-square&logo=django&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>데이터</strong></td>
  <td width="642">
    <img align="middle" width="118" alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-355F88?style=flat-square&logo=postgresql&logoColor=white" />
    <img align="middle" width="105" alt="Supabase" src="https://img.shields.io/badge/Supabase-14563F?style=flat-square&logo=supabase&logoColor=62F3AB" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>배포</strong></td>
  <td width="642">
    <img align="middle" width="46" alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
    <img align="middle" width="87" alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  </td>
</tr>
</table>

### 프로젝트에서 사용해 본 기술과 도구

<table>
<tr>
  <td width="112" nowrap><strong>웹</strong></td>
  <td width="642">
    <img align="middle" width="85" alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=20232A" />
    <img align="middle" width="49" alt="Vite" src="https://img.shields.io/badge/Vite-6244BD?style=flat-square&logo=vite&logoColor=white" />
    <img align="middle" width="117" alt="TanStack Query" src="https://img.shields.io/badge/TanStack_Query-BA2341?style=flat-square&logo=reactquery&logoColor=white" />
    <img align="middle" width="99" alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-087C99?style=flat-square&logo=tailwindcss&logoColor=white" />
    <img align="middle" width="55" alt="Emotion" src="https://img.shields.io/badge/Emotion-A53884?style=flat-square" />
    <img align="middle" width="85" alt="Storybook" src="https://img.shields.io/badge/Storybook-CF2061?style=flat-square&logo=storybook&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>모바일</strong></td>
  <td width="642">
    <img align="middle" width="59" alt="Riverpod" src="https://img.shields.io/badge/Riverpod-1267A5?style=flat-square" />
    <img align="middle" width="39" alt="BLoC" src="https://img.shields.io/badge/BLoC-23466E?style=flat-square" />
    <img align="middle" width="97" alt="React Native" src="https://img.shields.io/badge/React_Native-202D3D?style=flat-square&logo=react&logoColor=61DAFB" />
    <img align="middle" width="55" alt="Expo" src="https://img.shields.io/badge/Expo-15233D?style=flat-square&logo=expo&logoColor=white" />
    <img align="middle" width="59" alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7340D4?style=flat-square&logo=kotlin&logoColor=white" />
    <img align="middle" width="125" alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack_Compose-184A43?style=flat-square&logo=jetpackcompose&logoColor=79E3B3" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>데스크톱</strong></td>
  <td width="642">
    <img align="middle" width="73" alt="Electron" src="https://img.shields.io/badge/Electron-29374B?style=flat-square&logo=electron&logoColor=9FEAF9" />
    <img align="middle" width="57" alt="Tauri" src="https://img.shields.io/badge/Tauri-193749?style=flat-square&logo=tauri&logoColor=48C8DB" />
    <img align="middle" width="53" alt="Rust" src="https://img.shields.io/badge/Rust-27272A?style=flat-square&logo=rust&logoColor=white" />
    <img align="middle" width="173" alt="Chrome DevTools Protocol" src="https://img.shields.io/badge/Chrome_DevTools_Protocol-1967C4?style=flat-square&logo=googlechrome&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>서버</strong></td>
  <td width="642">
    <img align="middle" width="51" alt="DRF" src="https://img.shields.io/badge/DRF-92232B?style=flat-square&logo=django&logoColor=white" />
    <img align="middle" width="65" alt="Flyway" src="https://img.shields.io/badge/Flyway-C32424?style=flat-square&logo=flyway&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>데이터</strong></td>
  <td width="642">
    <img align="middle" width="65" alt="SQLite" src="https://img.shields.io/badge/SQLite-074E79?style=flat-square&logo=sqlite&logoColor=white" />
    <img align="middle" width="75" alt="Firebase" src="https://img.shields.io/badge/Firebase-A43809?style=flat-square&logo=firebase&logoColor=FFCF46" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>배포</strong></td>
  <td width="642">
    <img align="middle" width="109" alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-1763C7?style=flat-square&logo=githubactions&logoColor=white" />
    <img align="middle" width="69" alt="Jenkins" src="https://img.shields.io/badge/Jenkins-AF3433?style=flat-square&logo=jenkins&logoColor=white" />
    <img align="middle" width="83" alt="Terraform" src="https://img.shields.io/badge/Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white" />
    <img align="middle" width="63" alt="Vercel" src="https://img.shields.io/badge/Vercel-101010?style=flat-square&logo=vercel&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>테스트</strong></td>
  <td width="642">
    <img align="middle" width="67" alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
    <img align="middle" width="59" alt="Vitest" src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />
    <img align="middle" width="63" alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
  </td>
</tr>
<tr>
  <td width="112" nowrap><strong>협업·분석</strong></td>
  <td width="642">
    <img align="middle" width="43" alt="Git" src="https://img.shields.io/badge/Git-C3391D?style=flat-square&logo=git&logoColor=white" />
    <img align="middle" width="61" alt="Figma" src="https://img.shields.io/badge/Figma-26242C?style=flat-square&logo=figma&logoColor=white" />
    <img align="middle" width="65" alt="Amplitude" src="https://img.shields.io/badge/Amplitude-185BC6?style=flat-square" />
  </td>
</tr>
</table>

## 학력

- **서울과학기술대학교** · 산업공학과 ITM전공 · 2020.03 입학, 2027.02 졸업 예정
- **Northumbria University** · Information Technology Management 복수학위 과정

## 활동

| 기간 | 활동과 역할 |
| :--- | :--- |
| 2026.11 | **한국IT서비스학회 추계학술대회** · AI 기반 웹 사용성 평가 도구 [PersonaWalk 발표 ↗](https://www.itservice.or.kr/conference02_view03.html?code=205&page=1) |
| 2026.06–10 | **학생 창업유망팀 300+ 성장트랙** · 에듀유러닝 팀 · ACARO 개발자 |
| 2026.04–09 | **AI스쿨업** · 고등학생 대상 AI 창업 프로젝트 강사 |
| 2026.04부터 | **삼성꿈장학재단 연계 코딩 교육** · Python 보조강사 |
| 2025.09–2026.06 | **GDG on Campus in SeoulTech** · App 코어 멤버 및 운영진 |
| 2025.06–11 | **SW마에스트로 16기 수료** · macOS 파일 정리 앱 [Filient](https://github.com/BlueGreenSWM/Filient_MVP_2) 개발 |
| 2024.03–12 | **코알라** · ITM 코딩 교육 동아리 회장 |

## 수상

- U300+ 학생창업페스티벌 **장려상** (2026)
- 서울과기대 ITM 캡스톤디자인 발표회 **동상** (2026)
- 서울과기대 ITM 코딩경진대회 **동상** (2026)
- 서울과기대 ITM 코딩대회 **은상** (2024)
- 서울과기대 ITM 코딩대회 **금상** (2023)
- 서울과기대 ITM 동계 자바 프로그래밍 경진대회 **동상**

## 자격증 · 어학

| 구분 | 자격 및 성적 | 취득 연월 |
| :--- | :--- | ---: |
| 어학 | **OPIc IH** | 2026.09 |
| 평가 | **TOPCIT 수준 3** | 2025.11 |
| 자격 | **GTQ 그래픽기술자격 1급** | 2012.09 |
| 자격 | **정보처리기능사** | 2012.03 |

## AI 활용

요구사항과 제약을 먼저 정리하고 AI와 구현 방향을 논의합니다. 코드 작성과 리뷰에 AI를 활용하고, 주요 기능과 예외 상황은 직접 테스트합니다.

<p align="center">
  <a href="https://tokscale.ai/u/yeongJD"><img alt="정동영의 Tokscale 사용 기록" src="https://tokscale.ai/api/embed/yeongJD/svg?template=graph&color=green&rank=percent&tokens=compact&cost=compact" /></a>
</p>

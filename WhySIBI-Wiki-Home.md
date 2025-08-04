<div align="center">

![나혼자산다](https://github.com/user-attachments/assets/5ff01524-6bc6-49ca-b655-df6c285fbdb7)

## 🏡 나혼자산다 위키에 오신 것을 환영합니다!


나혼자산다는 1인가구를 위한 든든한 쇼핑 메이트가 되어주는 커뮤니티형 쇼핑 플랫폼입니다. <br/>
팀 프로젝트 진행을 위한 컨벤션 문서를 위키에 정리했습니다. <br/>
</div>

⦁ 문서 컨벤션 <br/>
⦁ 공지 및 규칙 <br/>
⦁ 프로젝트 일정 <br/>

프로젝트 기능 및 상세 정보는 `Readme`를 참고해 주시기 바랍니다. <br/>

데일리스크럼 및 자세한 컨벤션은 [![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)](https://www.notion.so/12-22973873401a808d8008f3b17ddf0ca8) 에도 정리되어 있습니다.

⦁ 문서 컨벤션 <br/>
⦁ 공지 및 규칙 <br/>
⦁ 프로젝트 일정 <br/>

<br/>

#  📑 문서 컨벤션 | Convention<br/>

## 1. Git

### 1.1 Git Commit

깃모지 + 커밋메세지 : 설명  #이슈번호

**깃모지 뒤 && : 뒤 스페이스**

ex ) `🐛 fix: 로그인 페이지 에러 수정 #233`

```Markdown
# 커밋 메시지 목록

## 프로젝트 전용 Gitmoji

### 📌 코드 개선

🎉 Begin a project  
프로젝트 시작

🎨 feat: Refactor code 
코드 구조/형식 개선, 기능 개발

💄 style:  Add or update the UI and style files  
UI 및 스타일 파일 추가/업데이트

✅ add: Add files 
파일 추가

♻️ refactor: Refactor code  
코드 리팩토링, 접근성 개선

🔀 merge: Merge branches  
브랜치 병합

---

### 🐞 버그 수정 및 테스트

🐛 fix: Fix a bug  
에러 수정, (에러가 없지만) 기능에 문제 있는 경우

🩹 modify: 
에러 없는 모든 수정 사항 

🚨 emg: Emergency fixes 
긴급 수정 사항

---

### 📚 문서/라이선스

📝 docs: Add or update documentation  
문서 추가 또는 업데이트

---

### 🧰 설정,구성 및 배포

🔧 set: Add or update configuration files
초기 설정 또는 구성 파일 변경 작업에 사용

- 글로벌 스타일이나 폰트 설정 변경
- TypeScript 설정(tsconfig.json) 수정 등

🚀 deploy: Deploy stuff  

- Netlify, Vercel, AWS 등으로의 배포
- 배포 브랜치 병합

🔒 sec: Work on code related to authorization, roles and permissions  
보안, 인증, 권한 관련 작업 시 사용

- 로그인/로그아웃 로직 개선
- 사용자 역할(role) 기반 권한 로직 추가
- 개인정보 보호 또는 마스킹 처리
- 외부 API 인증 방식 변경 대응

🚚 chore: Move or rename resources (e.g.: files, paths, routes)  
리소스 이동 또는 이름 변경

🔥 remove: 파일삭제

- 폴더 구조 리팩토링
- 라우트 이름 변경 (/main → /dashboard)
- 컴포넌트 파일명 변경
- assets 디렉터리 구조 변경
```
## 1.2 Git Branch

### **feature/이슈번호-기능/ 해당 개발자 이름**

**ex ) `feature/2-login/yujin`**

- main: 배포 가능한 안정적인 코드.
- dev: 최신 개발 상태를 유지하는 브랜치.
- feature: 새로운 기능 개발을 위한 브랜치.
- release: 배포 준비 중인 브랜치.
- hotfix: 긴급 수정이 필요한 버그를 처리하는 브랜치.

<h2>2. Code</h2>
<h3>2.1 Code 컨벤션</h3>

JS, TS | camelCase | userName, getUserInfo | ✅ 변수명, 함수명 (JS 기본 스타일)
-- | -- | -- | --



<h2>3. File</h2>
<h3>3.1 <strong>File Naming</strong></h3>
<ul>
<li>컴포넌트만 대문자 나머지 소문자</li>
<li>파일 네이밍은 <code>snake_case</code> 로 작성한다.
ex ) main_banner_xl_01.webp</li>
<li>className과 id명 또한 <code>snake_case</code>로 작성한다.</li>
</ul>
<!-- notionvc: 54f6c5c8-98fc-49cc-a0bb-25b221ff85c6 -->


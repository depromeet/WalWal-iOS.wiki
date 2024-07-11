## 1️⃣ Branch
> 브랜치 명은 `snake_case` 로 적용
<img src = "https://github.com/depromeet/WalWal-iOS/assets/69784492/63427385-1b0e-4766-b37c-53b722bfde90" width="60%"/>

- **main** : 제품으로 출시될 수 있는 브랜치
    - 배포 이 후 version 명 tag 를 반영
- **develop**(default) : 다음 출시 버전을 개발하는 브랜치
    - feature(기능)을 별도로 구현하지 않는 마이너 이슈, 환경 등의 가벼운 작업이 이루어지는 브랜치
- **feature** : 기능을 개발하는 브랜치
    - 각 스프린트에서 구현하는 기능 별 feature가 포함
- **hotfix** : 출시 버전에서 발생한 버그를 수정 하는 브랜치 
- **qa** : 프리징된 코드에서 발생한 수정사항을 관리하는 브랜치
    - QA 진행 과정에서 발생하는 이슈를 이슈 번호에 따라 브랜치로 관리


## 2️⃣ Commit
> 타입: #이슈번호 메세지  
ex) feat: #1 로그인 구현 
- **infra**: tuist & fastlane & script기능
- **feat**: 기능 개발
- **asset**: 이미지, 컬러셋
- **fix**: 오류 수정
- **refactor**: 오류가 아닌, 기능코드 개선
- **chore**: 잡다한 모든 것 (에셋 관련도 포함)

## 3️⃣ PR Template
**📌 개요**

**✍🏻 변경사항**

**📷 스크린샷**

**🛠️ Technical Concerns(기술적 고민)**


## 4️⃣ Code Review Rule
- 🔔 PR 올린 후 카톡 방에 노티 🔔
- 최대한 빠르게 리뷰 달기‼️
- 논의 필요 → 논의 제시자 **@태그** 후 **질문**
- 수정 필요 → 수정 완료 후 수정 제안자 **@태그** 후 **커밋 링크**와 함께 **수정 완료 알리기**

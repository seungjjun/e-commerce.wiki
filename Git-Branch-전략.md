# Git branch 전략

## 서버 환경 분리

`dev` : 자유롭게 기능 개발을 위한 개발 환경

`prod` : 실제 서비스가 운영되는 환경

&#43; `staging` : 실제 운영 환경과 동일한 환경에서 QA 하기 위한 테스트 환경

## 브랜치 전략

`feature`

- 기능 단위 개발 브랜치
- develop 브랜치 기준으로 생성되는 브랜치로 기능 구현을 하기 위한 브랜치
- 브랜치명 컨벤션 feat/{issue-number}/{구현 기능명} **(e.g. feat/issue-30/order)**

**feature 브랜치 > develop 브랜치에 merge 기준**

- CI 통과
- pr 코드리뷰 완료 및 approve 2인 이상

`develop`

- dev 환경에 배포되는 브랜치로, feature 브랜치에서 기능 구현이 완료된 커밋들이 합쳐지는 브랜치
- develop 브랜치에 커밋 merge 시 dev 환경의 application 배포

`release`

- 배포 대상인 develop 브랜치의 커밋들이 모여 운영 환경과 동일한 환경우로 배포하여 QA 하기 위한 브랜치
- develop 브랜치에서 개발 및 테스트가 끝나고, production에 배포 되기 전 production과 동일한 환경(staging)에서 테스트하기 위한 브랜치

**main 브랜치에 merge 기준**

- staging 환경에서 테스트 완료

`main`

- release 브랜치에서 테스트가 끝난 후 운영 환경에 배포하는 브랜치

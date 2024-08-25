# Git Branch 전략
![GitBranch전략 drawio](https://github.com/user-attachments/assets/acca4b5d-e909-46ad-a486-957d7defddae)

* API 명세서를 토대로 기능별 Issue 생성하기
* Issue Branch를 생성해서 Issue별로 Branch 관리하기
* 가게,식당,주문,... 서비스는 mono App에서 모노리틱방식으로 개발을 진행 하므로 dev-mono Branch를 생성해서 우선 merge하기
* dev-mono에서 정상 작동하면 추후에 Main Branch로 merge
* 회원 인증/인가 , gateway filter기능은 MSA방식으로 개발을 진행하므로 직접 Main Branch에 merge
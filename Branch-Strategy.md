# Git 전략 & 브랜치 컨벤션

# 브랜치 컨벤션

- **master** : 기준이 되는 브랜치로 제품을 배포하는 브랜치
- **develop** : 개발 브랜치로 각자 작업한 기능들을 합(Merge)칩니다.
- **feature** : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치로 합친다
- **release** : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치
- **hotfix** : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치

# feature 브랜치 네이밍 컨벤션

```jsx
feature/사용자이름/페이지이름
```

feature 브랜치의 네이밍은 개발자의 이름과 개발하는 페이지로 이뤄진다.

# 깃플로우 규칙
5명은 우선순위에 따라 나열된 작업 중 우선순위가 높은 작업부터 하나씩 선택하여 작업을 나눠 갖습니다.

![](https://holy-verbena-269.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F6b40eb86-7b31-4f0b-97bf-b278f689df2c%2FUntitled.png?id=fcd468c8-4631-4a8d-a57b-5a9f4537c7d0&table=block&spaceId=ff105e86-20af-421d-aae3-ae2cd7f528b0&width=1530&userId=&cache=v2)

Repository는 Upstream Remote Repository(이하 Upstream Repository), Origin Remote Repository(이하 Origin Repository), Local Repository 이렇게 3부분으로 구성됩니다. Upstream Repository는 개발자들이 공유하는 저장소로 최신 소스코드가 저장되어 있는 원격 저장소입니다. Origin Repository는 Upstream Repository를 Fork한 원격 개인 저장소입니다. Local Repository는 내 컴퓨터에 저장되어 있는 개인 저장소입니다.

Local Repository에서 작업을 완료한 한 후 작업 브랜치을 Origin Repository에 push합니다. 그리고 Github에서 Origin Repository에 push한 브랜치를 Upstream Repository로 merge하는 Pull Request를 생성하고 코드리뷰를 거친 후 merge 합니다. 다시 새로운 작업을 할 때 Local Repository에서 Upstream Repository를 pull 합니다.

1. 하나의 티켓은 되도록 하나의 커밋으로 합니다.
2. 커밋 그래프는 최대한 단순하게 가져갑니다.
3. 서로 공유하는 브랜치의 커밋 그래프는 함부로 변경하지 않습니다.
4. 리뷰어에게 꼭 리뷰를 받습니다.
5. 자신의 Pull Request는 스스로 merge 합니다.

Git-flow에는 5가지 종류의 브랜치가 존재합니다.

항상 유지되는 메인 브랜치들(master, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, release, hotfix)이 있습니다.

- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

처음에는 master와 develop 브랜치가 존재합니다. 물론 develop 브랜치는 master에서부터 시작된 브랜치입니다. develop 브랜치에서는 상시로 버그를 수정한 커밋들이 추가됩니다. 새로운 기능 추가 작업이 있는 경우 develop 브랜치에서 feature 브랜치를 생성합니다. feature 브랜치는 언제나 develop 브랜치에서부터 시작하게 됩니다. 기능 추가 작업이 완료되었다면 feature 브랜치는 develop 브랜치로 merge 됩니다.




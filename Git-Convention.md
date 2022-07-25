# *Commit Message*

[label] issue_num : commit message

```swift
[feat] #2 : 파도 애니메이션 적용
[bug] #4 : 파도 애니메이션 무한 반복 현상
[fix] #5 : 파도 애니메이션 무한 반복 현상 해결
```

 '#' number : 이슈 번호

# *Label*

`bug` : 버그 발생 시

`conflict` : Pull Reqeust 생성 후 Conflict로 Auto Merge가 진행될 수 없을 시

`documentation` : [README.md](http://readme.md/), Git Template, commit message에 사용 시, ‘docs’로 축약

`feature` : 새로운 기능 구현

`fix` : 배포되지 않은 버전에서의 구현된 feature 수정 및 해결

`hotfix` : 배포 버전에서의 긴급한 버그 수정 및 해결

`question` : 프로젝트에 대한 모든 질문

`help` : 프로젝트 진행 중 도움이 필요할 때

`reopen` : 이슈 & PR이 다시 열렸을 때 or 동일한 내용으로 새로 올렸을 때

`prepare` : Research for about feature, 작업할 내용에 대한 탐색

`refactor` : 리펙토링할 경우 사용

`undefined` : 우선순위가 정의되지 않은 기능에 대해서 작업 시

# *Issue*
하나의 Task는 하나의 Issue로 대응


# *Git branch Flow*

main : release로부터 squash merge를 받는 branch

release : develop으로부터 스프린트 단위로 merge를 받는 branch

develop : 개인 feature branch로부터 squash merge를 받는 branch

feature : feature 관련된 브랜치는 이름/feature이름으로 생성

labs: 실험실 브랜치 주요 feature가 아닌 실험이 되는 기능들을 추가해보는 branch, main branch와 동기화

# Git NickName

![스크린샷 2022-07-06 오후 9.24.27.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2ad2a3c8-39f4-469e-8e0c-d787c0432f40/스크린샷_2022-07-06_오후_9.24.27.png)

![스크린샷 2022-07-06 오후 9.24.37.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1a0e570e-b69a-4598-8b9d-ea6937e124f0/스크린샷_2022-07-06_오후_9.24.37.png)

Edit profile → Name 을 Academy에서 사용하는 NickName으로 바꿔주세요!

- 터미널 상에서 바꾸는 방법
    - git config [[user.name](http://user.name/)](http://user.name) ( 닉네임 확인 )
    - git config —global [[user.name](http://user.name/)](http://user.name) 바꿀 닉네임 ( 닉네임 변경 )
        
        ![스크린샷 2022-07-06 오후 9.42.51.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b5d1db18-194f-43f2-ba49-b065ebff5825/스크린샷_2022-07-06_오후_9.42.51.png)
1. 자신에게 할당된 Issue number를 확인합니다. ex) `#1`
2. 해당 repository를 fork한 뒤, 발급된 Issue number를 기준으로 `develop` branch에서 `feature` 브랜치를 땁니다.
```shell
git checkout -b feature#1 develop
```
3. 작업 내용을 커밋할 때도 메세지 맨 앞에 Issue number를 붙여줍니다. ex) `#1 유저 관련 API 구현`
4. 원격 저장소로 push 합니다.
```shell
git push origin feature#1
```
5. GitHub에서 Pull request를 작성합니다.
  - Pull request의 이름은 `Feature #1`과 같은 식으로 작성합니다.
  - Reviewer는 백엔드 팀원들 모두 선택합니다.
  - 내용은 크게 **개요**, **작업사항**, **사용방법**을 작성합니다.
  - 코드 리뷰를 받습니다.
  - 수정 사항이 있다면 커밋 후 다시 푸시합니다.

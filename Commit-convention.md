# commit convention

| Git Imoji                               | Tag Name         | Description                                           |
| --------------------------------------- | ---------------- | ----------------------------------------------------- |
| :sparkles: `:sparkles:`                 | Feature          | 새로운 기능 추가                                      |
| :bug: `:bug: `                          | Fix              | 버그수정                                              |
| :art: `:art:`                           | Style            | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
| :lipstick: `:lipstick:`                 | Design           | CSS 등 사용자 UI 변경 및 설계                         |
| :alien:`:alien:`                        | !BREAKING CHANGE | 커다란 API 변경의 경우                                |
| :ambulance: `:ambulance:`               | !HOTPIX          | 급하게 치명적인 버그를 고쳐야하는 경우                |
| :recycle: `:recycle:`                   | Refactor         | 코드 리팩토링                                         |
| :memo: `:memo:`                         | Docs             | 문서 수정                                             |
| :package: `:package:`                   | Chore            | 빌드 업무, 패키지 매니저, 패키지 관지라 구성 등 수정  |
| :rotating_light: `:rotating_light:`     | Lint             | eslintrc 수정 및 린트 에러 수정                       |
| :rocket: `:rocket:`                     | Deploy           | 빌드 및 배포 작업                                     |
| :white_check_mark: `:white_check_mark:` | Test             | 테스트 코드, 리팩토링 테스트 코드 추가                |
| :truck: `:truck:`                       | Rename           | 파일 혹은 몰더명 수정하거나 옮기는 작업만 한 경우     |
| :fire: `:fire:`                         | Remove           | 파일을 삭제하는 작업만 한 경우                        |
| :label: `:label:`                       | Type             | 타입을 수정한 경우                                    |
| :speech_balloon: `:speech_balloon:`     | Comment          | 필요한 주석 추가 및 변경                              |

## [태그이름] + 설명 + #이슈번호

- 수정한 코드의 내용에 따라 상단의 태그 이름을 참조하여 분류합니다.
- 간략한 설명을 덧붙입니다. (한줄 안으로 권장하나, 줄바꿈이 필요한 경우 사용합니다.)
- 마지막으로 해당 작업 내용이 속해 있는 이슈 번호를 #기호와 함께 덧붙입니다.

ex)<br/>
:sparkles:[Feat] 추가한 기능에 대한 간략한 설명 #123<br/>
:bug:[Fix] 고친 부분에 대한 간략한 설명 #456<br/>

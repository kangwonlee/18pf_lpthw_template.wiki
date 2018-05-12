이 문서의 목적은 해당 파이썬 연습 실행시 겪을 수 있는 문제 해결 방안을 제시하기 위함<br>The objective of this document is to present possible solutions to problems that one may encounter during the python exercise

* `git bash` 에서 `python` 실행시 아무것도 표시 되지 않는 경우<br>If nothing shows up when running `python` at `git-bash`<br><br>
**Git for Windows** 설치시 `mintty` 를 선택했다면 commandline 에서 `python` 실행시 아무것도 표시되지 않을 수 있음<br>
When installing **Git for Windows**, if selected `mintty`, then running `python` on the commandline may not present any result<br><br>
`python` 대신 `winpty python` 실행<br>Start `winpty python` instead of `python`
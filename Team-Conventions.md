# Team Conventions 

## OUTLINE
본 페이지는 웹서브 진행을 위해 최소한으로 룰을 지정하며, 팀 전체를 위한 최소한의 룰입니다. 이를 숙지하시고 진행해주십시오.<br>
웹서브 과제 자체가 난이도가 어렵다거나, 복잡한 개념이 필요한 것이 아닙니다. 오히려 본 과제에서 핵심은 '모듈'화를 위한 '코딩' 과정의 설계라고 생각합니다. <br>
팀원끼리의 이해, 팀원 끼리의 소통이 제대로 되지 않으면 참으로 힘든 과제이고, 이를 위해 룰과 컨벤션의 초안을 미리 준비해두었습니다 👍 <br>
꼭꼭 숙지 부탁드립니다! 

## 팀빌딩을 위한 5가지 핵심 룰
1. 10분 생각하기, 10분 초과 시 '함께' 고민하기 : 고민과 빠른 해결 사이에서 황금 벨런스 맞추기.
2. 요청 - 확인 전략 : 상대방에게 필요한 것을 요청, 이를 받은 담당자는 이해한 내용이 맞는지를 명확하게 요약해 봅시다. 소통이 200% 편해집니다.
3. 역할 존중 : 상대에게 맡긴 파트, 개선이나, 변경이 필요 시에도 '설명과 요청' 할 수 있는 것이 동료학습 입니다.
4. 로직 준수 : 본인의 생각이 맞다고 독단적으로 진행할 경우 생기는 갈등은 시간과 에너지를 뺏습니다. 결정난 것 외의 사항은 항상 선 논의 후 진행합시다. 
5. Review 중심 : 팀웍의 가속도, 실력은 상대방의 코드, 코드의 방향에 대한 온전한 이해입니다. 코드를 쓰느 것 만큼 중요한 것이 다른 파트에 대한 이해도 입니다.

## Co-Work Flow
1. 프로젝트에서 이슈 생성
2. 이슈 develop에서 분기하여 브런치 생성
3. 코드 작업
4. develop로 PR
5. code review
6. Merge
위 작업 반복.

## Code Convention
[google c++ style guide](https://google.github.io/styleguide/cppguide.html)를 따른다.

### code style
- reference와 포인터 모두 자료형에 붙혀서 작성.
> ⭕️ : int& foo;<br>
> ❌ : int & bar; or int &bar;
- return 괄호 없이 작성한다. 
- void 반환 함수 일 때, return 사용 필수! : 함수 끝남을 명시적으로 하기
- tab 간격은 4칸.
- class 제작 시 이에 대한 문서화를 위해 `doxygen (vscode extension)` 을 사용할 것
- (완성된 파트의) 주석은 함수 내부 말고 함수 선언 위에 작성할 것
- 클래스 생성 시 public, protected, private 순서로 작성. 단, typedef 를 private 영역에서만 사용할 목적으로 작성될 시 private가 명시적으로 상단에 선언이 가능함. 
- Define 이 필요한 리터럴은 되도록이면 enum 을 활용해서 작성하기
- 일반변수는 snake case ex) `var_case1`
- 멤버변수는 snake case. 하지만 끝에 언더바 붙힘. ex) `this_is_example_`
- 모든 함수는 Pascal case. (Ex. void Example_Fun)

```cpp
int num; // 일반변수 snake case

class example {

  int test_; // 멤버변수 snake case + _

  void Example_Function(); // 함수는 Pascal case

}
```

### Commit Conventions
- commit의 기준 : commit은 아래 커밋 타입에 맞게 commit들을 분리한다.
- commit은 되도록이면, 기능 단위로 세분화하여서 짧게 사용하고 pull request 머지 시킨다. 
- pull request 는 가능한 '2명' 이상의 review 후 merge 가 가능하다. 이때는 review 후 브랜치를 삭제한다. 
- 그러나 부득이 바쁜 경우, 혹은 해당 구현 사항이 당장 필요하여 부득이 origin 브랜치에 merge가 되어야 하는 경우 강제 merge 후 브랜치를 `**삭제하지 않는다.**` 이후 review 시간에 이 내용에 대해 반드시 review 후 해당 pull request 를 삭제한다. 
- commit의 타입
  - `FEAT`: 기능을 추가 또는 수정
  - `ENV`: 개발 환경을 추가 또는 수정 (eslint 변경, dockerfile 변경 등)
  - `FIX`: 버그를 해결
  - `DOCS`: 문서를 수정 ([README.md](http://readme.md/) 변경, swagger)
  - `STYLE`: 코드 스타일 변경 (prettier, npm run lint 등)
  - `REFACT`: 코드를 리팩토링, 기능은 같고 코드가 변경
  - `TEST`: 테스트 코드를 추가 또는 수정
  - `MERGE`: 풀 리퀘스트 머지할 경우
  - `CHORE`: 단순오타
  - `WIP`: working in process 아직 작업중인 내용

### commit 예시

```plain
FIX: 모델 validation 오류 수정
- Book title 제목 default 값 추가
- User intra 최소 길이 0으로 변경
```

```plain
FEAT: 로그인 기능 추가
- auth/ api 추가
```

```plain
TEST: bookController 테스트 코드 추가 
- 책 제목에 대한 유효성 테스트 추가
```

### Branch Convention
- master(main): 배포된 가장 최신 브랜치입니다.
- develop: master에 issue브랜치가 머지되기 전에 거쳐가는 브랜치로, issue 브랜치에서 작업한 결과물이 develop 브랜치로 머지됩니다.
- {issue 번호}-{issue title} : 작업이 이뤄지는 이슈의 브런치 (깃허브에서 자동생성해주는 이름 사용)
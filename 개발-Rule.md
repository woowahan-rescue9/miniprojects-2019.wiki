1. 패키지 구조는 다음과 같다.
```
| domain
  | Entity 이름 (이곳에 entity와 repository를 생성한다)
| service
  | dto
| utils(이곳에 assembler등을 생성한다.)
| exception
| controller
```

2. 코딩 규칙은 다음과 같다.
 - service의 delete를 제외한 모든 메서드는 반환값을 가져아한다.
   -> 만약 예외의 상황이 발생한다면 회의를 통해 결정한다.

 - toEntity, toDto는 모두 Assembler에서 처리해준다.

3. 커밋 메시지 예시는 다음과 같다.
```
feat: Article CRUD 구현
refactor: 피드백 반영
```

4. develop 브랜치에 본인의 PR을 Merge할 때 해당 커밋도 위의 규칙을 따른다. 본인의 PR은 본인이 Merge해야 하며, 최소 두 명 이상의 Approve를 받아야 한다. (설정 완료)
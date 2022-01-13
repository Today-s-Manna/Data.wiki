Entity Relationship Diagram

```txt

하루들의 집합

하루 {
  할일들...
}

할일 == 읽어야할것(toRead)

```

# 요구사항
### 기획팀의 요구사항과 일치하는지 소통할 때 유용하게 사용할 수 있다.
### 요구사항은 설계를 시작할 때 정의하고 다른팀에게 공유하고 피드백을 받아야한다.
### 요구사항은 개발용어 없이도 읽을 수 있어야한다.
### 요구사항 항목이 곧 테스트 코드와 연결된다.

- 성경책을 어떻게 읽을지 Plan 을 세우고 보여주는 것
- Plan 은 각 날짜(Date)마다 매일매일 무얼 읽을지(toRead) 를 알려줘야 한다.
- 무얼 읽을지는(toRead) 는 무슨 책(Book), 무슨 장(Chapter), 무슨 절(Verse) 로 알 수 있다.
- toRead 에서 읽어야할게(checkItem) 여러개 있고, 이를 체크할 수 있어야한다.



# AS-IS

```txt
Plan

Task: [
  toRead...
]	

toRead {
  toRead_id,
  Book,
  Chapter,
  Verse,
  Content
}
```

# TO-BE

- <key, value>
- 개념 := definition

```txt

Plan := <Date, toRead>[]

toRead := checkItem[]

checkItem := { Book, Chapter, Verse[], isChecked }

HolyLibrary := <Book, <Chapter, <Verse, Content>>>
```

```js
{
  Plan: {
     Date: {
        checkItems: [
          {
             isChecked: true,
             Book: "마태복음",
             Chapter: 1,
             Verses: [1,2,3,4,5]
          }
        ]
     } // as toRead
     // ...
  },
}
```

```js
{
  HolyLibrary: {
    Book: {
       Chapter: {
          Verse: "Content", 
          // ...
       }, 
       // ...
    }, 
    // ...
  }
```

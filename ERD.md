Entity Relationship Diagram

```txt

하루들의 집합

하루 {
  할일들...
}

할일 == 읽어야할것(toRead)

```

# 요구사항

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

```txt
Plan: {
  Date: toRead,
  Date: toRead,
  Date: toRead,
  ...
}

toRead: checkItem[]

checkItem : { Book, Chapter, Verse[], isChecked }

HolyLibrary: {
  Book: {
    Chapter: {
       Verse: "Content"
    }
  }
}
```

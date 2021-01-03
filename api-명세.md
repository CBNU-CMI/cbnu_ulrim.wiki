petition 리스트 조회

GET /api/petition - 파라미터 필요없음

---

petition 조회

GET /api/petition/{petitionId}

---

petition 생성(formdata 형식)

POST /api/petition

```
body: {
  title: string
  category: 'class' | 'studentCouncil' | 'dormitory' | 'rule' | 'event'
  content: string
  dueDate: Date
  images: File[]
}
```

---

petition 삭제

DELETE /api/petition/{petitionId}

---

본인의 agree 목록조회

GET /api/petition/agree

---

agree생성

POST /api/petition/

```
body: {
  petitionId: number
}
```
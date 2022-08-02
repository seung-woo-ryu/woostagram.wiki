### Response 규격
```
    suceess: Boolean,
    response: List<T>,
    error:{
        message:String,
        status:int
    }
```

### 성공 예시(Get posts)

```
    suceess: true,
    response: [{ result1}, {result2}, {result3}, ... ],
    error:null
```
### 실패 예시(Get user?id=tmddn645&pw=1234)

```
    suceess:fail,
    response: [],
    error: {
        message: 에러 메시지,
        status: 상태 코드
        }
```
### * response에는 null이 아닌 빈 리스트가 들어간다.
### * error는 null이 들어갈 수 있다.
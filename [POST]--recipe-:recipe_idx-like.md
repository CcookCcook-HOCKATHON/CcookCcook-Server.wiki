## 좋아요 기능

| 메소드 | 경로   | 
| ------ | ------ | 
| POST   |  /recipe/:recipe_idx/like | 


### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| recipe_idx|   레시피 인덱스    | Int |  NON-NULL   |

#### 성공
```json
{
    "status": 200,
    "message": "좋아요 성공"
}
```
#### 실패

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------

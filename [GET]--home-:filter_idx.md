## 홈에서 카테고리 별 전체 이미지와 제목 조회

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |   /home/:filter_idx | 



### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| recipe_img |  레시피 이미지  | String |  NON-NULL   |
| recipe_name|  레시피명| String |  NON-NULL   |
| recipe_like|  좋아요 수| INT|   NON-NULL  |


### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| filter_idx|   필터 인덱스    | Int |  NON-NULL   |

#### 성공
```json
{
    "status": 200,
    "message": "홈화면 카테고리별 조회 성공",
    "data": [
        {
           "recipe_img": "http://asdfkljasdfk..askdjfkls",
           "recipe_name ": "기가막힌 된장찌개",
           "recipe_like" : 3
         },
        {
           "recipe_img": "http://asdfkljasdfk..askdjfkls",
           "recipe_name ": "기가막힌 김치찌개",
           "recipe_like" : 6
         },
    ]
}
```
#### 복용제품등록위한정보 실패

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```
------

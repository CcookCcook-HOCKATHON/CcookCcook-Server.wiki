## 홈에서 카테고리 별 전체 이미지와 제목 조회

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |   /home/:filter_idx | 


### 요청 쿼리

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| filter_idx|   필터 인덱스    | Int |  NON-NULL   |

### 응답 바디

| key | 설명   | 타입 | 비고 |
| ------ | ------ | ------ | --------- |
| recipe_img |  레시피 이미지  | String |  NON-NULL   |
| recipe_name|  레시피명| String |  NON-NULL   |
| recipe_like|  좋아요 수| INT|   NON-NULL  |



#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "성공",
    "data": [
        {
            "recipe_title": "???? ????",
            "recipe_like": 0,
            "recipe_img": "http://kjdsnksdn"
        },
        {
            "recipe_title": "aaa",
            "recipe_like": 7,
            "recipe_img": "https://ccookccook.s3.ap-northeast-2.amazonaws.com/24c312f82313faaf1e4d5ef98761efcb1.jpg"
        },
        {
            "recipe_title": "bbb",
            "recipe_like": 8,
            "recipe_img": "https://ccookccook.s3.ap-northeast-2.amazonaws.com/24c312f82313faaf1e4d5ef98761efcb1.jpg"
        }
    ]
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

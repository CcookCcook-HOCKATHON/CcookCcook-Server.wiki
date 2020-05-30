
## 홈 뷰
- [[GET]   /home/rank](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--home-rank)
    - 홈에서 전체 이미지와 제목 조회 (좋아요 순으로)

- [[GET]   /home/recent](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--home-recent)
    - 홈에서 전체 이미지와 제목 조회 (최신순 순으로)

- [[GET]   /home/:filter_idx](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--home-:filter_idx)
    - 홈에서 카테고리 별 전체 이미지와 제목 조회


## 상세페이지

- [[GET] /recipe/:recipe_idx](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--recipe-:recipe_idx)
    - 해당 레시피의 모든 내용 조회

- [[POST] /recipe/like](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[POST]--recipe-like)
    - 좋아요 기능

## 게시물 업로드

- [[POST] /recipe](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[POST]--recipe)
    - 게시물 업로드

## 마이페이지

- [[GET] /user/like](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--user-like)
    - 좋아요 글

- [[GET] /user/like/:filter_idx](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--user-like-:filter_idx)
    - 좋아요 글 ( 필터 적용)

- [[GET] /user/recipe]([https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--user-recipe](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/%5BGET%5D--user-recipe))
    - 내가 쓴 글

- [[GET] /user/recipe/:filter_idx](https://github.com/SOPT-HACKATHON-LIGHTNING/Server/wiki/[GET]--user-recipe-:filter_idx)
    - 내가 쓴 글 ( 필터 적용)

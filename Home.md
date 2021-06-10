### API 명세서

### 1. [POST] 상품 등록

- URL

- PATH

    `/api/NewProduct`

- Request-Header

    `Content-Type: application/json`

- Request-Body

    ```json
    {
         "name": "으악",
         "image": "https://soptzigzag.s3.us-east-2.amazonaws.com/item3_1.png",
         "price": 89000,
          "shop": "호니샵",
          "review_count": 15,
          "discount": 10,
          "satisfy": 55,
          "category": "Onepiece"
                }
    ```

- Response-Body

    ```json
    {
        "_id": "60c19b4a393dd981984ef772",
        "name": "으악",
        "image": "https://soptzigzag.s3.us-east-2.amazonaws.com/item3_1.png",
        "discount": 10,
        "price": 89000,
        "shop": "호니샵",
        "review_count": 15,
        "satisfy": 55,
        "category": "Onepiece",
        "date": "2021-06-10T04:55:38.052Z",
        "__v": 0
    }
    ```

- 성공

    ```json
    {
        "_id": "60c1994d48b4403700490f16",
        "name": "으악",
        "image": "https://soptzigzag.s3.us-east-2.amazonaws.com/item3_1.png",
        "discount": 10,
        "price": 99000,
        "shop": "호니샵",
        "review_count": 15,
        "satisfy": 55,
        "category": "Onepiece",
        "date": "2021-06-10T04:47:09.100Z",
        "__v": 0
    }
    ```

- 실패

    ```json
    Server Error
    ```

### 2. [GET] 메인화면 상품 정보 불러오기

- URL

- PATH

    `/api/Product`

- Request-Header

    `Content-Type: application/json`

- Response-Body

    `_id` : String

    `name`: String, 상품 이름

    `image`: String, 상품이미지

    `discount`: Number, 할인률

    `price`: Number, 가격

    `shop`: String, 스토어 이름

    `review_count`: Number, 리뷰 개수

    `satisfy`: Number, 좋아요 개수

    `category`: String, 카테고리

    `date`: Date, 등록 일

- 성공

    ```json
    {
        "staus": 200,
        "success": true,
        "message": "상품 API 불러오기 성공",
        "data": {
            "Product": [
                {
                    "_id": "60a895da87ba622d09c1408d",
                    "name": "test",
                    "image": "test@terst.com",
                    "discount": 15,
                    "price": 500000,
                    "shop": "test",
                    "review_count": 155,
                    "satisfy": 80,
                    "category": "test",
                    "date": "2021-05-22T05:25:46.385Z",
                    "__v": 0
                },
                {
                    "_id": "60a899525c18667f4cba8628",
                    "name": "폴로 티셔츠",
                    "image": "https://soptably.s3.ap-northeast-2.amazonaws.com/%ED%8F%B4%EB%A1%9C+%ED%8B%B0%EC%85%94%EC%B8%A0.jpg",
                    "discount": 15,
                    "price": 100000,
                    "shop": "호니샵",
                    "review_count": 155,
                    "satisfy": 80,
                    "category": "test",
                    "date": "2021-05-22T05:40:34.813Z",
                    "__v": 0
                },
                {
                    ~~~~~
                },
    							.
    							.	
    							.
            ]
        }
    }
    ```

- 실패

    ```json
    {
        "status": 500,
        "success": false,
        "message": "서버 에러"
    }
    ```

---

### 3. [GET] 원피스 상품 정보 불러오기

- URL

- PATH

    `/api/Product/Onepiece`

- Request-Header

    `Content-type` : `application/json`

- Response-Body

    `_id` : String

    `name`: String, 상품 이름

    `image`: String, 상품이미지

    `discount`: Number, 할인률

    `price`: Number, 가격

    `shop`: String, 스토어 이름

- 성공

    ```json
    {
        "staus": 200,
        "success": true,
        "message": "상품 API 불러오기 성공",
        "data": {
            "Product": {
                "_id": "60c0feba258ed9840c208c21",
                "name": "인기원피스",
                "image": "https://soptzigzag.s3.us-east-2.amazonaws.com/item3_1.png",
                "discount": 10,
                "price": 50000,
                "shop": "루피샵"
            }
        }
    }
    ```

- 실패

    ```json
    {
        "status": 500,
        "success": false,
        "message": "서버 에러"
    }
    ```
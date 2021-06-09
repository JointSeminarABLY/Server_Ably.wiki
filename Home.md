### API 명세서

### 1. [GET] 메인화명 상품 정보 불러오기

- URL

    `017.00.01:5000/api/Product`

- PATH

    `/api/Product`

- 응답 바디

    `name`: String

    `image`: String

    `discount`: Number

    `price`: Number

    `shop`: String

    `review_count`: Number

    `satisfy`: Number

    `category`: String

    `date`: Date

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

### 2. [GET] 원피스 상품 정보 불러오기

- URL

    `017.00.01:5000/api/Product/Onepiece`

- PATH

    `/api/Product/Onepiece`

- 응답 바디

    `name`: String

    `image`: String

    `discount`: Number

    `price`: Number

    `shop`: String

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
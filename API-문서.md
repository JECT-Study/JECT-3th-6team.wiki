# **API 명세서**

---

## **✅ 공통 응답 포맷**

모든 API 응답은 아래의 공통 포맷을 따릅니다.

```json
{
  "message": "요청 처리 결과 메시지",
  "data": {}
}
```

| 필드 | 타입 | 설명 | 예시 |
| --- | --- | --- | --- |
| `message` | `String` | API 요청 처리 결과에 대한 설명 메시지 | `"성공적으로 조회되었습니다."` |
| `data` | `Object` | API 요청에 대한 실제 응답 데이터. 데이터가 없으면 `null`. |  |

---

## **팝업 (Popup)**

### **1. 팝업 리스트 조회 (검색 및 필터링 포함)**

---

팝업 리스트를 조회하고, 다양한 검색 조건으로 필터링할 수 있는 API입니다.

- **엔드포인트:** `GET /api/popups`
- **설명:** 팝업 목록을 페이지네이션 및 다양한 필터링 조건과 함께 제공합니다. 검색 조건은 쿼리 파라미터로 전달됩니다.
- **요청 파라미터 (Query Parameters):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `page` | `Integer` | 선택 | 요청할 페이지 번호 (기본값: `1`) | `page=1` |
| `size` | `Integer` | 선택 | 한 페이지당 팝업 개수 (기본값: `10`) | `size=20` |
| `type` | `String` | 선택 | 팝업 유형 (예: `"체험형"`, `"전시형"`) | `type=체험형` |
| `category` | `String` | 선택 | 팝업 카테고리 (복수 선택 시 콤마로 구분, 예: `"패션,예술"`) | `category=패션,예술` |
| `startDate` | `String` | 선택 | 검색 시작 기간 (YYYY-MM-DD). `endDate`와 함께 사용해야 합니다. | `startDate=2025-06-01` |
| `endDate` | `String` | 선택 | 검색 종료 기간 (YYYY-MM-DD). `startDate`와 함께 사용해야 합니다. | `endDate=2025-06-30` |
| `region1DepthName` | `String` | 선택 | 지역 대분류명 (광역 시/도명, 예: `"경기도"`, `"서울"`). 복수 선택 시 콤마로 구분합니다. | `region1DepthName=경기도,서울` |
- **응답 포맷 (Data 객체 내부):**

```json
[
  {
    "id": 1,
    "name": "달콤커피 팝업스토어",
    "location": {
      "address_name": "경기도 성남시 분당구",
      "region_1depth_name": "경기도",
      "region_2depth_name": "성남시 분당구",
      "region_3depth_name": "",
      "x": 127.423084873712,
      "y": 37.0789561558879
    },
    "rating": {
      "averageStar": 4.5,
      "reviewCount": 128
    },
    "period": {
      "startDate": "2025-06-01",
      "endDate": "2025-06-30"
    },
    "dDay": 4,
    "imageUrl": "http://aaaa.com"
  },
  // ... (다른 팝업 객체)
]

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | `Number` | 팝업의 고유 식별자 |
| `name` | `String` | 팝업 이름 |
| `location` | `Object` | 팝업 위치 정보 |
| `location.address_name` | `String` | 전체 주소명 |
| `location.region_1depth_name` | `String` | 광역 시/도명 |
| `location.region_2depth_name` | `String` | 시/군/구명 |
| `location.region_3depth_name` | `String` | 읍/면/동명 (없을 경우 빈 문자열) |
| `location.x` | `Number` | 경도 |
| `location.y` | `Number` | 위도 |
| `rating` | `Object` | 팝업 평점 정보 |
| `rating.averageStar` | `Number` | 평균 별점 (소수 첫째 자리까지, 둘째 자리에서 반올림) |
| `rating.reviewCount` | `Number` | 리뷰 개수 |
| `period` | `Object` | 팝업 운영 기간 |
| `period.startDate` | `String` | 시작일 (YYYY-MM-DD) |
| `period.endDate` | `String` | 종료일 (YYYY-MM-DD) |
| `dDay` | `Number` | 팝업 종료까지 남은 일수 |
| `imageUrl` | `String` | 팝업 대표 이미지 URL |

### **2. 팝업 상세 조회**

---

특정 팝업의 상세 정보를 조회하는 API입니다.

- **엔드포인트:** `GET /api/popups/{popupId}`
- **설명:** `popupId`에 해당하는 팝업의 모든 상세 정보를 제공합니다.
- **경로 변수 (Path Variable):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `popupId` | `Number` | 필수 | 조회할 팝업의 고유 식별자 | `1` |
- **응답 포맷 (Data 객체 내부):**

```json
{
  "id": 1,
  "thumbnails": [
    "https://example.com/images/popup1.jpg",
    "https://example.com/images/popup2.jpg",
    "https://example.com/images/popup3.jpg"
  ],
  "dDay": 4,
  "rating": {
    "averageStar": 4.5,
    "reviewCount": 128
  },
  "title": "무신사 X 나이키 팝업스토어",
  "searchTags": {
    "type": "체험형",
    "category": ["패션", "예술"]
  },
  "location": {
    "address_name": "경기도 성남시 분당구",
    "region_1depth_name": "경기도",
    "region_2depth_name": "성남시 분당구",
    "region_3depth_name": "",
    "x": 127.423084873712,
    "y": 37.0789561558879
  },
  "period": {
    "startDate": "2025-06-01",
    "endDate": "2025-06-25"
  },
  "brandStory": {
    "imageUrls": [
	    "http://brand-story-image.com",
	    "http://brand-story-image.com",
	    "http://brand-story-image.com",
	    "http://brand-story-image.com",
	    "http://brand-story-image.com"
    ],
    "sns": [
	    {
		    "icon" : "http://icon.com",
		    "url" : "http://url.com"
	    }
    ]
  },
  "popupDetail": {
    "dayOfWeeks" : [
	    {
		    "dayOfWeek" : "MON",
		    "value" : "11:00 ~ 23:00"
	    }
    ],
    "descriptions" : [
	    "설명 1",
	    "설명 2"
    ]
  }
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | `Number` | 팝업의 고유 식별자 |
| `name` | `String` | 팝업 이름 |
| `images` | `Array of String` | 팝업 상세 이미지 URL 목록 |
| `dDay` | `Number` | 팝업 종료까지 남은 일수 |
| `searchTags` | `Object` | 팝업 검색 태그 정보 |
| `searchTags.type` | `String` | 팝업 유형 |
| `searchTags.category` | `Array of String` | 팝업 카테고리 목록 |
| `location` | `Object` | 팝업 위치 정보 (팝업 리스트와 동일) |
| `location.address_name` | `String` | 전체 주소명 |
| `location.region_1depth_name` | `String` | 광역 시/도명 |
| `location.region_2depth_name` | `String` | 시/군/구명 |
| `location.region_3depth_name` | `String` | 읍/면/동명 (없을 경우 빈 문자열) |
| `location.x` | `Number` | 경도 |
| `location.y` | `Number` | 위도 |
| `rating` | `Object` | 팝업 평점 정보 (팝업 리스트와 동일) |
| `rating.averageStar` | `Number` | 평균 별점 (소수 첫째 자리까지, 둘째 자리에서 반올림) |
| `rating.reviewCount` | `Number` | 리뷰 개수 |
| `period` | `Object` | 팝업 운영 기간 (팝업 리스트와 동일) |
| `period.startDate` | `String` | 시작일 (YYYY-MM-DD) |
| `period.endDate` | `String` | 종료일 (YYYY-MM-DD) |
| `brandStory` | `Object` | 브랜드 스토리 정보 |
| `brandStory.imageUrl` | `String` | 브랜드 스토리 관련 이미지 URL |
| `brandStory.description` | `String` | 브랜드 스토리 설명 (HTML 형식으로 제공될 수 있음) |
| `popupDetail` | `Object` | 팝업 상세 설명 |
| `popupDetail.description` | `String` | 팝업 상세 내용 (HTML 형식으로 제공될 수 있음) |

---

## **리뷰 (Review)**

### **1. 팝업 리뷰 조회**

---

특정 팝업에 대한 리뷰 목록을 조회하는 API입니다.

- **엔드포인트:** `GET /api/popups/{popupId}/reviews`
- **설명:** `popupId`에 해당하는 팝업의 리뷰 목록을 페이지네이션과 함께 제공합니다.
- **경로 변수 (Path Variable):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `popupId` | `Number` | 필수 | 리뷰를 조회할 팝업의 고유 식별자 | `1` |
- **요청 파라미터 (Query Parameters):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `page` | `Integer` | 선택 | 요청할 페이지 번호 (기본값: `1`) | `page=1` |
| `size` | `Integer` | 선택 | 한 페이지당 리뷰 개수 (기본값: `10`) | `size=10` |
- **응답 포맷 (Data 객체 내부):**

```json
[
  {
    "id": 101,
    "profileImage": "<https://example.com/profiles/user123.jpg>",
    "nickname": "popup_lover88",
    "rating": 4.5,
    "date": "2025-06-14",
    "imageUrls": [
      "https://example.com/reviews/review_img1.jpg",
      "https://example.com/reviews/review_img2.jpg"
    ],
    "content": "공간 구성이 정말 인상적이었어요! 특히 포토존이 예뻐서 사진을 많이 찍었어요. 다만 사람이 많아 조금 정신 없었던 점은 아쉬웠습니다."
  },
  // ... (다른 리뷰 객체)
]

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `id` | `Number` | 리뷰의 고유 식별자 |
| `profileImage` | `String` | 리뷰 작성자 프로필 이미지 URL |
| `nickname` | `String` | 리뷰 작성자 닉네임 |
| `rating` | `Number` | 리뷰 평점 |
| `date` | `String` | 리뷰 작성일 (YYYY-MM-DD) |
| `images` | `Array of String` | 리뷰에 첨부된 이미지 URL 목록 |
| `content` | `String` | 리뷰 내용 |

### **2. 리뷰 작성**

---

특정 팝업에 대한 리뷰를 작성하는 API입니다.

- **엔드포인트:** `POST /api/popups/{popupId}/reviews`
- **설명:** `popupId`에 해당하는 팝업에 새로운 리뷰를 작성합니다.
- **인증:** **필요** (로그인된 사용자만 가능)
- **경로 변수 (Path Variable):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `popupId` | `Number` | 필수 | 리뷰를 작성할 팝업의 고유 식별자 | `1` |
- **요청 바디 (Request Body):**

```tsx
{
  "rating": 4.5,
  "imageUrls": [
    "https://example.com/reviews/review_img1.jpg",
    "https://example.com/reviews/review_img2.jpg"
  ],
  "content": "공간 구성이 정말 인상적이었어요! 특히 포토존이 예뻐서 사진을 많이 찍었어요. 다만 사람이 많아 조금 정신 없었던 점은 아쉬웠습니다."
}
```

| 필드 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `rating` | `Number` | 필수 | 리뷰 평점 (1.0 ~ 5.0) | `4.0` |
| `images` | `Array of String` | 선택 | 리뷰에 첨부할 이미지 URL 목록 (별도 이미지 업로드 API 통해 URL 획득) | `["<https://example.com/uploaded/image/review1.jpg>"]` |
| `content` | `String` | 필수 | 리뷰 내용 | `"정말 좋았어요!"` |

---

## **예약 (Reservation)**

### **1. 사전 예약 팝업 조회 (관련 기획 확인 필요)**

---

사전 예약이 가능한 팝업 목록을 조회하는 API입니다. 예약 가능 여부에 대한 정책을 프론트엔드와 논의하여 확정해야 합니다.

- **엔드포인트:** `GET /api/popups/{popupId}/reservations/available-times`
- **설명:** 현재 사전 예약이 가능한 팝업 목록을 제공합니다.
- **요청 파라미터 (Query Parameters):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `date` | `String` | 필수 | 원하는 예약일 (YYYY-MM-DD) | `date="2024-09-26"` |
| `peopleCount` | `Integer` | 필수 | 원하는 예약 인원 | `peopleCount=1` |
- **응답 포맷 (Data 객체 내부):**
    - `팝업 리스트 조회` API의 응답 포맷과 유사하며, 예약 관련 추가 정보가 포함됩니다.

```json
{
  "times": [
    {
      "time": "11:00",
      "value": true
    },
    {
      "time": "12:00",
      "value": false
    }
  ]
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `times` | `Array` | 예약 가능한 시간 목록 |

### `times` 배열 내부 객체 필드 설명

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `time` | `String` | 예약 가능한 시간 (HH:MM 형식) |
| `value` | `Boolean` | 해당 시간에 예약 가능한지 여부 (`true`: 가능, `false`: 불가능) |

### **2. 예약 신청**

---

팝업 사전 예약을 신청하는 API입니다.

- **엔드포인트:** `POST /api/popups/{popupId}/reservations`
- **설명:** 사용자가 팝업 예약을 신청합니다.
- **인증:** **필요** (로그인된 사용자만 가능)
- **경로 변수 (Path Variable):**

| 파라미터 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `popupId` | `Number` | 필수 | 사전 예약할 팝업의 고유 식별자 | `1` |
- **요청 바디 (Request Body):**

```json
{
  "reserverName": "홍길동",
  "numberOfPeople": 2,
  "email": "honggildong@example.com",
  "reservationDatetime": "2024-09-26T13:00:00"
}
```

| 필드 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `reserverName` | `String` | 필수 | 예약자 이름 | `"홍길동"` |
| `numberOfPeople` | `Number` | 필수 | 예약 인원 수 | `2` |
| `email` | `String` | 필수 | 예약자 이메일 주소 | `"honggildong@example.com"` |
| `reservationDatetime` | `String` | 필수 | 예약 희망 일시 (ISO 8601) | `"2024-09-26T13:00:00"` |

---

### **3.** 사용자 팝업 예약/방문 내역 조회

---

현재 로그인한 사용자의 팝업 예약 및 방문 내역을 조회합니다. 커서 기반 페이징을 통해 데이터를 효율적으로 가져올 수 있습니다. 각 팝업 내역에는 예약 상태, 팝업 유형, 속한 카테고리 정보가 포함됩니다.

- **엔드포인트**: `GET /api/users/popups/history`
- **인증:** **필요** (로그인된 사용자만 가능)

설명:

**요청 파라미터 (Query Parameters)**:

| **파라미터** | **타입** | **필수 여부** | **설명** | **예시** |
| --- | --- | --- | --- | --- |
| `size` | `Integer` | 선택 | 한 페이지에 조회할 항목 수 (기본값: 10) | `size=10` |
| `cursor` | `String` | 선택 | 다음 페이지를 조회하기 위한 커서 값. 이전 응답의 `nextCursor` 값을 사용. | `cursor=` |

**응답 포맷 (Data 객체 내부)**:

```json
{
  "contents": [
    {
      "reservationId": 1,
      "popupId": 1,
      "popupTitle": "String",
      "popupImageUrl": "String",
      "reservationStatus": "Enum",
      "popupType": "Enum",
      "popupCategories": [
        "String"
      ],
      "reviewWritten": "Boolean"
    }
  ],
  "nextCursor": "String",
  "hasNext": "Boolean"
}
```

**응답 필드 설명 (최상위)**:

| **필드** | **타입** | **설명** |
| --- | --- | --- |
| `contents` | `Array` | 조회된 팝업 예약/방문 내역 목록 |
| `nextCursor` | `String` | 다음 페이지를 조회할 때 사용할 커서 값. 마지막 페이지일 경우 `null`. |
| `hasNext` | `Boolean` | 다음 페이지가 존재하는지 여부. `true`이면 다음 페이지가 있음. |

**`contents` 배열 내부 객체 필드 설명**:

| **필드** | **타입** | **설명** |
| --- | --- | --- |
| `reservationId` | `Long` | 예약 ID |
| `popupId` | `Long` | 팝업 ID |
| `popupTitle` | `String` | 팝업 제목 (예: "오징어 게임: 더 익스피리언스 팝업") |
| `popupImageUrl` | `String` | 팝업 대표 이미지 URL |
| `reservationStatus` | `String` | 예약 상태 (예: `RESERVED` (예약중), `VISITED` (방문완료)) |
| `popupType` | `String` | 팝업 유형 (예: (체험형),  (사전예약)) |
| `popupCategories` | `Array` | 팝업이 속한 카테고리 목록 (예: `["엔터테인먼트", "드라마"]`) |
| `reviewWritten` | `Boolean` | 해당 내역에 대해 리뷰를 작성했는지 여부 (`true`: 작성함, `false`: 작성 안 함) |

**`reservationStatus` Enum 값**:

- `RESERVED`: 예약중
- `VISITED`: 방문완료
- *(필요에 따라 추가 예정: `CANCELLED` (예약 취소), `NO_SHOW` (노쇼) 등)*

**`popupType` Enum 값**:

- `EXPERIENTIAL`: 체험형
- `PRE_ORDER`: 사전예약
- *(필요에 따라 추가 예정)*

---

## **이미지 (Image)**

### **1. 이미지 업로드**

---

이미지를 서버에 업로드하고 URL을 반환받는 API입니다.

- **엔드포인트:** `POST /api/images/upload`
- **설명:** 클라이언트에서 이미지를 서버로 전송하면, 서버는 이미지를 저장하고 해당 이미지에 접근할 수 있는 URL을 반환합니다. 이 URL은 팝업이나 리뷰 등에서 사용될 수 있습니다.
- **인증:** **필요** (로그인된 사용자 또는 특정 권한이 있는 사용자만 가능)
- **요청 바디 (Request Body):** `multipart/form-data` 형식으로 이미지 파일 전송.

| 필드 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `file` | `File` | 필수 | 업로드할 이미지 파일 | (파일 데이터) |
- **응답 포맷 (Data 객체 내부):**

```json
{
  "imageUrl": "https://example.com/uploaded/image/path/image_name.jpg"
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `imageUrl` | `String` | 업로드된 이미지의 접근 가능한 URL |

---

## **인증 (Authentication)**

<aside>
⚠️

Oauth 2.0 방식의 플로우 학습 후 관련 사항 정합니다.

</aside>

### **인증 방식**

---

- **로그인 성공 시:** 백엔드는 **HTTP Only + Secure** 속성을 가진 **쿠키**를 통해 프론트엔드에 세션 ID 또는 인증 토큰을 전달합니다. 이를 통해 XSS 공격으로부터 토큰을 보호하고, HTTPS 연결 시에만 전송되도록 합니다.
- **인증 필요 API:** 프론트엔드는 인증이 필요한 API 요청 시, 자동으로 해당 **쿠키**를 포함하여 백엔드로 전송합니다. 백엔드는 이 쿠키를 통해 사용자를 인증합니다.

### **1. 로그인**

---

사용자 로그인을 처리하는 API입니다.

- **엔드포인트:** `POST /api/auth/login`
- **설명:** 사용자 자격 증명(아이디, 비밀번호 등)을 받아 인증하고, 성공 시 인증 쿠키를 발행합니다.
- **요청 바디 (Request Body):**

```json
{
	"email": "test@test.com",
	"password": "password"
}
```

| 필드 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `email` | `String` | 필수 | 사용자 이메일 | `"user123"` |
| `password` | `String` | 필수 | 사용자 비밀번호 | `"password123"` |
- **응답 포맷 (Data 객체 내부):**
    - 로그인 성공 시: `message`에 성공 메시지를 담고 `data`는 비어있거나 사용자 정보를 포함할 수 있습니다.

```json
{
  "message": "로그인에 성공했습니다.",
  "data": null
}

```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `message` | `String` | 로그인 성공 메시지 |
| `data` | `Object` | null |

### **2. 로그아웃**

---

사용자 로그아웃을 처리하는 API입니다.

- **엔드포인트:** `POST /api/auth/logout`
- **설명:** 현재 사용자의 세션을 무효화하고 인증 쿠키를 삭제합니다.
- **인증:** **필요**
- **요청 바디:** 없음
- **응답 포맷:** `message`에 성공 메시지를 담고 `data`는 비어있습니다.

### **3. 회원 탈퇴**

---

사용자가 계정을 탈퇴하는 API입니다.

- **엔드포인트:** `POST /api/auth/withdraw`
- **설명:** 사용자가 계정을 영구적으로 삭제합니다. 탈퇴 시 수집될 수 있는 탈퇴 사유를 포함합니다.
- **인증:** **필요**
- **요청 바디 (Request Body):**

| 필드 | 타입 | 필수 여부 | 설명 | 예시 |
| --- | --- | --- | --- | --- |
| `reason` | `String` | 필수 | 탈퇴 사유 (사전 정의된 선택지) | `"개인 정보 유출 우려"` |
| `detail` | `String` | 선택 | 상세 탈퇴 사유 (자유 입력) | `"최근 개인 정보 유출 사례가 많아 불안합니다."` |
- **응답 포맷:** `message`에 성공 메시지를 담고 `data`는 비어있습니다.
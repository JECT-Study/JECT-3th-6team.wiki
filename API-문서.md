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

| 필드        | 타입       | 설명                                     | 예시                 |
|-----------|----------|----------------------------------------|--------------------|
| `message` | `String` | API 요청 처리 결과에 대한 설명 메시지                | `"성공적으로 조회되었습니다."` |
| `data`    | `Object` | API 요청에 대한 실제 응답 데이터. 데이터가 없으면 `null`. |                    |

---

## **팝업 (Popup)**

### ✅ 1. 팝업 리스트 조회 (단건 조회 및 필터링 포함)

---

커서 기반 무한 스크롤 방식으로 팝업 목록을 조회하는 API입니다.

* **엔드포인트:** `GET /api/popups`
* **설명:** `popupId` 단건 조회 또는 필터링 조건에 따라 커서 기반으로 팝업 리스트를 조회합니다.
* **요청 파라미터 (Query Parameters):**

| 파라미터               | 타입              | 필수 여부 | 설명                                                           | 예시                        |
|--------------------|-----------------|-------|--------------------------------------------------------------|---------------------------|
| `keyword`          | `String`        | 선택    | 키워드 검색(페이징 제외 다른 조건 무시). 띄어쓰기로 구분해 팝업 스토어 제목을 기준으로 포함 여부로 검색 | `keyword=1 무신사 바보`        |
| `popupId`          | `Long`          | 선택    | 특정 팝업 단건 조회 (다른 조건 무시)                                       | `popupId=1`               |
| `size`             | `Integer`       | 선택    | 한 번에 조회할 항목 개수 (기본값: 10)                                     | `size=10`                 |
| `type`             | `Array[String]` | 선택    | 팝업 유형 리스트 (`"체험형"`, `"전시형"`, `"판매형"` 중 최대 3개)                | `type=체험형&type=전시형`       |
| `category`         | `Array[String]` | 선택    | 팝업 카테고리 리스트 (최대 3개)                                          | `category=패션&category=예술` |
| `startDate`        | `String`        | 선택    | 검색 시작일 (YYYY-MM-DD)                                          | `startDate=2025-07-01`    |
| `endDate`          | `String`        | 선택    | 검색 종료일 (YYYY-MM-DD)                                          | `endDate=2025-07-31`      |
| `region1DepthName` | `String`        | 선택    | 지역 대분류 (예: `"서울"`, `"경기도"`). `"전국"` 입력 시 필터링하지 않음            | `region1DepthName=서울`     |
| `lastPopupId`      | `Long`          | 선택    | 이전 페이지의 마지막 팝업 ID (커서 기반 페이징용)                               | `lastPopupId=17`          |

* **응답 포맷 (Data 객체 내부):**

```json
{
  "content": [
    {
      "popupId": 1,
      "popupName": "무신사 X 나이키 팝업스토어",
      "popupImageUrl": "https://example.com/images/popup1.jpg",
      "location": {
        "addressName": "경기도 성남시 분당구",
        "region1depthName": "경기도",
        "region2depthName": "성남시 분당구",
        "region3depthName": "",
        "longitude": 127.423084873712,
        "latitude": 37.0789561558879
      },
      "searchTags": {
        "type": "체험형",
        "category": [
          "패션",
          "예술"
        ]
      },
      "dDay": 5,
      "period": "2025.07.01 ~ 2025.07.15"
    }
  ],
  "lastPopupId": 1,
  "hasNext": true
}
```

응답 필드 설명

| 필드            | 타입        | 설명                                 |
|---------------|-----------|------------------------------------|
| `content`     | `Array`   | 팝업 요약 정보 리스트                       |
| `lastPopupId` | `Number`  | 현재 페이지의 마지막 팝업 ID (다음 요청 시 커서로 사용) |
| `hasNext`     | `Boolean` | 다음 페이지 존재 여부                       |

content\[] 내 팝업 객체

| 필드                          | 타입       | 설명                                   |
|-----------------------------|----------|--------------------------------------|
| `popupId`                   | `Number` | 팝업 ID                                |
| `popupName`                 | `String` | 팝업 이름                                |
| `popupImageUrl`             | `String` | 팝업 대표 이미지                            |
| `location`                  | `Object` | 팝업 위치 정보                             |
| `location.addressName`      | `String` | 전체 주소명                               |
| `location.region1depthName` | `String` | 광역 시/도                               |
| `location.region2depthName` | `String` | 시/군/구                                |
| `location.region3depthName` | `String` | 읍/면/동 (없을 경우 빈 문자열)                  |
| `location.longitude`        | `Number` | 경도                                   |
| `location.latitude`         | `Number` | 위도                                   |
| `dDay`                      | `Number` | 팝업 종료까지 남은 일수. 0이면 마지막날, 음수면 종료      |
| `period`                    | `String` | 운영 기간 (`YYYY.MM.DD ~ YYYY.MM.DD` 형식) |

### ✅ 2.**팝업 리스트 조회 (지도)**

---

지도 경계 내의 팝업 리스트를 간소화된 정보와 함께 조회하는 API입니다.

- **엔드포인트:** `GET /api/popups/map`
- **설명:** 현재 지도 화면에 보이는 영역을 지정하는 4개의 꼭지점 좌표(경위도)를 받아, 해당 영역 내에 위치한 팝업들의 식별자와 위치 정보만 반환합니다. 기존 리스트 조회와 동일한 필터 조건을 추가로 적용할
  수 있습니다. 실제 해당 팝업 정보를 조회하려면, 팝업 리스트 조회 API 에 팝업 식별자를 넘겨 확인해야 하빈다.
- **요청 파라미터 (Query Parameters):**

| 파라미터           | 타입       | 필수 여부 | 설명                                               | 예시                     |
|----------------|----------|-------|--------------------------------------------------|------------------------|
| `minLatitude`  | `Number` | 필수    | 최소 위도 (Latitude)                                 | `minLatitude=37.49`    |
| `maxLatitude`  | `Number` | 필수    | 최대 위도 (Latitude)                                 | `maxLatitude=37.51`    |
| `minLongitude` | `Number` | 필수    | 최소 경도 (Longitude)                                | `minLongitude=126.9`   |
| `maxLongitude` | `Number` | 필수    | 최대 경도 (Longitude)                                | `maxLongitude=127.1`   |
| `type`         | `String` | 선택    | 팝업 유형 (예: `"체험형"`, `"전시형"`)                      | `type=체험형`             |
| `category`     | `String` | 선택    | 팝업 카테고리 (복수 선택 시 콤마로 구분, 예: `"패션,예술"`)           | `category=패션,예술`       |
| `startDate`    | `String` | 선택    | 검색 시작 기간 (YYYY-MM-DD). `endDate`와 함께 사용해야 합니다.   | `startDate=2025-06-01` |
| `endDate`      | `String` | 선택    | 검색 종료 기간 (YYYY-MM-DD). `startDate`와 함께 사용해야 합니다. | `endDate=2025-06-30`   |

- **응답 포맷 (Data 객체 내부):**

```json
[
  {
    "id": 1,
    "latitude": 37.0789561558879,
    "longitude": 127.423084873712
  },
  {
    "id": 15,
    "latitude": 37.178,
    "longitude": 127.521
  }
  // ... (지도 영역 내 다른 팝업 객체)
]
```

| 필드          | 타입       | 설명             |
|-------------|----------|----------------|
| `id`        | `Number` | 팝업의 고유 식별자     |
| `latitude`  | `Number` | 위도 (Latitude)  |
| `longitude` | `Number` | 경도 (Longitude) |

### ✅**3. 팝업 상세 조회**

---

특정 팝업의 상세 정보를 조회하는 API입니다.

- **엔드포인트:** `GET /api/popups/{popupId}`
- **설명:** `popupId`에 해당하는 팝업의 모든 상세 정보를 제공합니다.
- **경로 변수 (Path Variable):**

| 파라미터      | 타입       | 필수 여부 | 설명             | 예시  |
|-----------|----------|-------|----------------|-----|
| `popupId` | `Number` | 필수    | 조회할 팝업의 고유 식별자 | `1` |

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
  // 0이면 마지막일, 음수면 종료.
  "title": "무신사 X 나이키 팝업스토어",
  "searchTags": {
    "type": "체험형",
    "category": [
      "패션",
      "예술"
    ]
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
        "icon": "http://icon.com",
        "url": "http://url.com"
      }
    ]
  },
  "popupDetail": {
    "dayOfWeeks": [
      {
        "dayOfWeek": "MONDAY",
        "value": "11:00 ~ 23:00"
      }
    ],
    "descriptions": [
      "설명 1",
      "설명 2"
    ]
  },
  "status": "WAITING"
}

```

| 필드                            | 타입                | 설명                                                                |
|-------------------------------|-------------------|-------------------------------------------------------------------|
| `id`                          | `Number`          | 팝업의 고유 식별자                                                        |
| `name`                        | `String`          | 팝업 이름                                                             |
| `images`                      | `Array of String` | 팝업 상세 이미지 URL 목록                                                  |
| `dDay`                        | `Number`          | 팝업 종료까지 남은 일수                                                     |
| `searchTags`                  | `Object`          | 팝업 검색 태그 정보                                                       |
| `searchTags.type`             | `String`          | 팝업 유형                                                             |
| `searchTags.category`         | `Array of String` | 팝업 카테고리 목록                                                        |
| `location`                    | `Object`          | 팝업 위치 정보 (팝업 리스트와 동일)                                             |
| `location.address_name`       | `String`          | 전체 주소명                                                            |
| `location.region_1depth_name` | `String`          | 광역 시/도명                                                           |
| `location.region_2depth_name` | `String`          | 시/군/구명                                                            |
| `location.region_3depth_name` | `String`          | 읍/면/동명 (없을 경우 빈 문자열)                                              |
| `location.x`                  | `Number`          | 경도                                                                |
| `location.y`                  | `Number`          | 위도                                                                |
| `period`                      | `Object`          | 팝업 운영 기간 (팝업 리스트와 동일)                                             |
| `period.startDate`            | `String`          | 시작일 (YYYY-MM-DD)                                                  |
| `period.endDate`              | `String`          | 종료일 (YYYY-MM-DD)                                                  |
| `brandStory`                  | `Object`          | 브랜드 스토리 정보                                                        |
| `brandStory.imageUrl`         | `String`          | 브랜드 스토리 관련 이미지 URL                                                |
| `brandStory.description`      | `String`          | 브랜드 스토리 설명 (HTML 형식으로 제공될 수 있음)                                   |
| `popupDetail`                 | `Object`          | 팝업 상세 설명                                                          |
| `popupDetail.description`     | `String`          | 팝업 상세 내용 (HTML 형식으로 제공될 수 있음)                                     |
| `status`                      | `String`          | 사용자의 예약 상태 (비로그인 포함하여 항상 포함)<br>`NONE`, `WAITING`, `VISITED` 중 하나 |

---

## **현장 대기 (On-site Waiting)**

### **✅ 1. 현장 대기 신청**

-----

특정 팝업 스토어에 현장 대기를 신청하는 API입니다.

- **엔드포인트:** `POST /api/popups/{popupId}/waitings`
- **설명:** `popupId`에 해당하는 팝업에 현장 대기를 등록합니다. 성공 시, 생성된 대기 정보와 대기 번호를 반환합니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **경로 변수 (Path Variable):**

| 파라미터      | 타입     | 필수 여부 | 설명                 | 예시  |
|:----------|:-------|:------|:-------------------|:----|
| `popupId` | `Long` | 필수    | 대기를 신청할 팝업의 고유 식별자 | `1` |

- **요청 바디 (Request Body):**

<!-- end list -->

```json
{
  "name": "이윤재",
  "peopleCount": 3,
  "contactEmail": "lk3532@naver.com"
}
```

| 필드            | 타입        | 필수 여부 | 설명         | 예시                   |
|:--------------|:----------|:------|:-----------|:---------------------|
| `name`        | `String`  | 필수    | 대기자 이름     | `"이윤재"`              |
| `peopleCount` | `Integer` | 필수    | 대기 인원수     | `3`                  |
| `contactEmail`       | `String`  | 필수    | 대기자 연락 이메일 | `"lk3532@naver.com"` |

- **응답 포맷 (Data 객체 내부):**

<!-- end list -->

```json
{
  "waitingId": 123,
  "popupName": "젠틀몬스터 팝업",
  "name": "이윤재",
  "peopleCount": 3,
  "email": "lk3532@naver.com",
  "waitingNumber": 7,
  "registeredAt": "2025-06-26T16:00:00",
  "location": {
    "addressName": "경기도 성남시 분당구",
    "region1depthName": "경기도",
    "region2depthName": "성남시 분당구",
    "region3depthName": "",
    "longitude": 127.423084873712,
    "latitude": 37.0789561558879
  },
  "popupImageUrl": "https://example.com/images/popup1.jpg"
}
```

| 필드                            | 타입       | 설명                          |
|:------------------------------|:---------|:----------------------------|
| `waitingId`                   | `Number` | 생성된 대기의 고유 식별자              |
| `popupName`                   | `String` | 대기를 신청한 팝업 스토어의 이름          |
| `name`                        | `String` | 등록된 대기자 이름                  |
| `peopleCount`                 | `Number` | 등록된 대기 인원수                  |
| `email`                       | `String` | 등록된 대기자 이메일                 |
| `waitingNumber`               | `Number` | 발급된 대기 순번                   |
| `registeredAt`                | `String` | 대기 신청이 등록된 시간 (ISO 8601 형식) |
| `location`                    | `Object` | 팝업 위치 정보 (팝업 리스트와 동일)       |
| `location.address_name`       | `String` | 전체 주소명                      |
| `location.region_1depth_name` | `String` | 광역 시/도명                     |
| `location.region_2depth_name` | `String` | 시/군/구명                      |
| `location.region_3depth_name` | `String` | 읍/면/동명 (없을 경우 빈 문자열)        |
| `location.x`                  | `Number` | 경도                          |
| `location.y`                  | `Number` | 위도                          |
| `popupImageUrl`               | `String` | 팝업 썸네일                      |

-----

### ✅ 2. 내 방문/예약 내역 조회 (무한 스크롤)

-----

로그인한 사용자의 모든 팝업 방문 및 대기 내역을 **무한 스크롤 방식**으로 조회하거나, 특정 `waitingId`를 통해 **단건 조회**할 수 있는 API입니다.

- **엔드포인트:** `GET /api/me/visits`
- **설명:**
    - 사용자의 방문/대기 내역을 커서 기반 페이지네이션으로 제공합니다. 첫 조회 이후에는 마지막으로 받은 데이터의 `waitingId`를 다음 요청에 포함시켜야 합니다.
    - `waitingId` 파라미터를 전달하면 해당 항목 1건만 반환합니다. 이 경우 다른 조건은 무시됩니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **요청 파라미터 (Query Parameters):**

| 파라미터            | 타입        | 필수 여부 | 설명                                                             | 예시                  |
|:----------------|:----------|:------|:---------------------------------------------------------------|:--------------------|
| `size`          | `Integer` | 선택    | 한 번에 조회할 항목 개수 (기본값: `10`)                                     | `size=10`           |
| `lastWaitingId` | `Long`    | 선택    | 이전 조회 결과의 마지막 `waitingId`. **첫 페이지 조회 시에는 이 파라미터를 포함하지 않습니다.** | `lastWaitingId=120` |
| `status`        | `String`  | 선택    | 조회할 상태 (`WAITING`, `VISITED`). 미지정 시 전체 내역 조회.                 | `status=WAITING`    |
| `waitingId`     | `Long`    | 선택    | 특정 대기 ID로 단건 조회 시 사용. **이 값이 존재하면 위 조건은 모두 무시됩니다.**            | `waitingId=42`      |

- **응답 포맷 (Data 객체 내부):**

<!-- end list -->

```json
{
  "content": [
    {
      "waitingId": 100,
      "waitingNumber": 1,
      "status": "WAITING",
      "name": "김테스트",
      "peopleCount": 2,
      "contactEmail": "test@test.com",
      "popup": {
        "popupId": 1,
        "popupName": "무신사 X 나이키 팝업스토어",
        "popupImageUrl": "https://example.com/images/popup1.jpg",
        "location": {
          "addressName": "경기도 성남시 분당구",
          "region1depthName": "경기도",
          "region2depthName": "성남시 분당구",
          "region3depthName": "",
          "longitude": 127.423084873712,
          "latitude": 37.0789561558879
        },
        "searchTags": {
          "type": "체험형",
          "category": [
            "패션",
            "예술"
          ]
        },
        "dDay": -29,
        "period": "2025-06-01 ~ 2025-06-25"
      },
      "registeredAt": "2025-06-28T10:00:00"
    },
    {
      "waitingId": 102,
      "waitingNumber": 3,
      "status": "VISITED",
      "name": "박테스트",
      "peopleCount": 3,
      "contactEmail": "test@test.com",
      "popup": {
        "popupId": 1,
        "popupName": "무신사 X 나이키 팝업스토어",
        "popupImageUrl": "https://example.com/images/popup1.jpg",
        "location": {
          "addressName": "경기도 성남시 분당구",
          "region1depthName": "경기도",
          "region2depthName": "성남시 분당구",
          "region3depthName": "",
          "longitude": 127.423084873712,
          "latitude": 37.0789561558879
        },
        "searchTags": {
          "type": "체험형",
          "category": [
            "패션",
            "예술"
          ]
        },
        "dDay": -29,
        "period": "2025-06-01 ~ 2025-06-25"
      },
      "registeredAt": "2025-06-28T09:00:00"
    }
  ],
  "lastWaitingId": 102,
  "hasNext": false
}
```

| 필드              | 타입        | 설명                                                         |
|:----------------|:----------|:-----------------------------------------------------------|
| `content`       | `Array`   | 방문 내역 객체(Waiting 객체) 목록                                    |
| `lastWaitingId` | `Number`  | 현재 페이지의 마지막 `waitingId`. **다음 페이지를 요청할 때 이 값을 사용합니다.**     |
| `hasNext`       | `Boolean` | `true`이면 다음에 조회할 데이터가 더 있다는 의미, `false`이면 마지막 페이지라는 의미입니다. |

#### Waiting 객체

| 필드                    | 타입         | 설명                                         |
|:----------------------|:-----------|:-------------------------------------------|
| `waitingId`           | `Number`   | 예약 내역의 고유 식별자                              |
| `waitingNumber`       | `Number`   | 대기 순서                                      |
| `status`              | `String`   | 현재 상태 (`WAITING`: 예약/대기중, `VISITED`: 방문완료) |
| `name`                | `String`   | 대기자 이름                                     |
| `peopleCount`         | `Number`   | 대기자 일행 수                                   |
| `contactEmail`        | `String`   | 알림 수신용 이메일                                 |
| `popup.popupId`       | `Number`   | 팝업의 고유 식별자                                 |
| `popup.popupName`     | `String`   | 팝업 이름                                      |
| `popup.popupImageUrl` | `String`   | 팝업 대표 이미지 URL                              |
| `popup.location`      | `Location` | 팝업 위치 정보 (팝업 리스트와 동일)                      |
| `popup.dDay`          | `Number`   | 팝업 종료까지 남은 날짜. 음수면 종료된 상태                  |
| `popup.period`        | `String`   | 팝업 운영 기간 (클라이언트 표시용 포맷)                    |
| `registeredAt`        | `String`   | 대기 신청이 등록된 시간 (ISO 8601 형식)                |

## 인증 (Authentication)

### ✅ 인증 방식 개요

* **인증 수단:** OAuth 2.0 (현재 Kakao 로그인만 지원)
* **토큰 전달:** 로그인 성공 시 백엔드는 `accessToken`을 **HttpOnly + Secure 쿠키**로 발급합니다.
* **인증 처리:** 클라이언트는 이후 API 요청 시 자동으로 해당 쿠키를 포함하고, 서버는 JWT로 사용자를 인증합니다.

---

### ✅ API 인증 흐름

* 인증이 필요한 API 요청 시, 클라이언트는 Access Token이 담긴 쿠키를 자동으로 전송합니다.
* 서버는 쿠키의 JWT를 검증하여 인증 여부를 판단합니다.
* 인증 실패 시 `401 Unauthorized` 응답이 반환됩니다.
* 인증에 성공하면, Spring Security의 `SecurityContext`에 `UserPrincipal`이 주입되어 컨트롤러에서 사용자 정보를 사용할 수 있습니다.

```java

@GetMapping("/me")
public ApiResponse<MeResponse> getMe(@AuthenticationPrincipal UserPrincipal principal) {
    // principal.getId(), principal.getEmail() 등으로 사용자 정보 접근 가능
}

```

---

### ✅ 1. OAuth 로그인

* **진입점:** 클라이언트는 아래 URL로 리디렉션해 인증을 시작합니다.

  ```
  https://kauth.kakao.com/oauth/authorize?client_id={REST_API_KEY}&redirect_uri={REDIRECT_URI}&response_type=code&state={frontend_redirect_path}
  ```

* **콜백 엔드포인트:**

    * `GET /oauth/kakao/callback`
    * 카카오 인증 서버에서 인가 코드 (`code`)를 전달받아 JWT 토큰 발급 및 로그인 처리.

* **성공 시 동작:**

    * 서버는 JWT `accessToken`을 **Secure + HttpOnly 쿠키**로 발급.
    * 클라이언트를 원래 페이지(`state` 파라미터 기반)로 리디렉션.

* **실패 시 동작:**

    * 프론트엔드 로그인 실패 페이지로 리디렉션:

      ```
      /login/fail?reason={token_exchange_failed | server_error}
      ```

### ✅ 2. 내 정보 조회

현재 로그인된 사용자의 정보를 조회하는 API입니다.

* **엔드포인트:** `GET /api/auth/me`
* **설명:** 현재 로그인된 사용자의 이메일과 닉네임 정보를 반환합니다.
* **인증:** **필요**
* **응답 포맷 (Data 객체 내부):**

```json
{
  "email": "user@example.com",
  "nickname": "사용자닉네임"
}
```

### ✅ **3. 로그아웃**

---

사용자 로그아웃을 처리하는 API입니다.

- **엔드포인트:** `POST /api/auth/logout`
- **설명:** 현재 사용자의 세션을 무효화하고 인증 쿠키를 삭제합니다.
- **인증:** **필요**
- **요청 바디:** 없음
- **응답 포맷:** `message`에 성공 메시지를 담고 `data`는 비어있습니다.

### ✅**4. 회원 탈퇴**

---

사용자가 계정을 탈퇴하는 API입니다.

- **엔드포인트:** `DELETE /api/auth/me`
- **설명:** 사용자가 계정을 영구적으로 삭제합니다.
- **인증:** **필요**
- **요청 바디 (Request Body):** 없음
- **응답 포맷:** `message`에 성공 메시지를 담고 `data`는 비어있습니다.

## **알림 (Notification)**

### **✅ 1. 알림 내역 조회**

---

로그인한 사용자의 알림 내역을 무한 스크롤 방식으로 조회하는 API입니다.

- **엔드포인트:** `GET /api/notifications`
- **설명:** 사용자의 알림 내역을 커서 기반 페이지네이션으로 제공합니다. 읽음 상태(`READ`), 읽지 않음 상태(`UNREAD`), 또는 전체(`ALL`)로 필터링할 수 있습니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **요청 파라미터 (Query Parameters):**

| 파라미터                 | 타입        | 필수 여부 | 설명                                                                                               | 예시                       |
|----------------------|-----------|-------|--------------------------------------------------------------------------------------------------|--------------------------|
| `size`               | `Integer` | 선택    | 한 번에 조회할 항목 개수 (기본값: `20`, 최대값: `100`)                                                           | `size=20`                |
| `lastNotificationId` | `Long`    | 선택    | 이전 조회 결과의 마지막 `notificationId`. **첫 페이지 조회 시에는 이 파라미터를 포함하지 않습니다.**                              | `lastNotificationId=120` |
| `readStatus`         | `String`  | 선택    | 조회할 알림 상태 (`READ`: 읽음, `UNREAD`: 읽지 않음, `ALL`: 전체). 미지정 시 `ALL`로 동작합니다.                          | `readStatus=UNREAD`      |
| `sort`               | `String`  | 선택    | 정렬 기준 (`UNREAD_FIRST`: 안읽음 우선 이후 생성 시간 내림차순, `TIME_DESC`: 생성 시간 내림차순). 미지정 시 `TIME_DESC`로 동작합니다. | `sort=UNREAD_FIRST`      |

- **응답 포맷 (Data 객체 내부):**

```json
{
  "content": [
    {
      "notificationId": 101,
      "notificationCode": "REVIEW_REQUEST",
      "message": "오늘 '무신사 X 나이키 팝업스토어' 방문은 어떠셨나요? 간단한 리뷰만 남겨주셔도 큰 힘이 됩니다 :)",
      "createdAt": "2025-06-28T15:00:00",
      "isRead": false,
      "relatedResources": [
        {
          "type": "POPUP",
          "data": {
            "id": 1,
            "storeName": "무신사 X 나이키 팝업스토어",
            "address": "경기도 성남시 분당구"
          }
        },
        {
          "type": "WAITING",
          "data": {
            "id": 123,
            "waitingNumber": 7
          }
        }
      ]
    },
    {
      "notificationId": 100,
      "notificationCode": "ENTER_NOW",
      "message": "지금 매장으로 입장 부탁드립니다. 즐거운 시간 보내세요!",
      "createdAt": "2025-06-28T13:00:00",
      "isRead": true,
      "relatedResources": [
        {
          "type": "POPUP",
          "data": {
            "id": 1,
            "storeName": "무신사 X 나이키 팝업스토어",
            "address": "경기도 성남시 분당구"
          }
        },
        {
          "type": "WAITING",
          "data": {
            "id": 123,
            "waitingNumber": 7
          }
        }
      ]
    },
    {
      "notificationId": 99,
      "notificationCode": "WAITING_CONFIRMED",
      "message": "대기 접수가 완료되었습니다. 대기 번호는 5번입니다.",
      "createdAt": "2025-06-28T12:50:00",
      "isRead": true,
      "relatedResources": [
        {
          "type": "POPUP",
          "data": {
            "id": 1,
            "storeName": "무신사 X 나이키 팝업스토어"
          }
        },
        {
          "type": "WAITING",
          "data": {
            "id": 125,
            "waitingNumber": 5,
            "registeredAt": "2025-06-28T12:50:00"
          }
        }
      ]
    }
  ],
  "lastNotificationId": 99,
  "hasNext": true
}
```

- **`content` 배열 내부 알림 객체:**

| 필드                        | 타입        | 설명                                                                                                                                                                            |
|---------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `notificationId`          | `Number`  | 알림의 고유 식별자                                                                                                                                                                    |
| `notificationCode`        | `String`  | 알림 종류를 식별하는 코드 (`WAITING_CONFIRMED`, `REVIEW_REQUEST` 등)                                                                                                                      |
| `message`                 | `String`  | 알림 메시지 내용                                                                                                                                                                     |
| `createdAt`               | `String`  | 알림 생성 시각 (ISO 8601 형식)                                                                                                                                                        |
| `isRead`                  | `Boolean` | 알림 읽음 상태 (`true`: 읽음, `false`: 안 읽음)                                                                                                                                          |
| `relatedResources`        | `Array`   | 알림과 관련된 리소스 정보 배열. 프론트엔드는 이 정보를 조합하여 이동 경로를 생성합니다.                                                                                                                            |
| `relatedResources[].type` | `String`  | 리소스의 종류 (예: `POPUP`, `WAITING`, `MY_VISIT_HISTORY`) 참고 : [알림 정책 문서](https://www.notion.so/22d62a893ac580a392f3dbe25ba876a0?source=copy_link#af7762298357422d8c44d183da91845b) |
| `relatedResources[].data` | `Object`  | 리소스의 추가 정보를 담은 객체. 리소스 종류에 따라 다른 데이터 구조를 가집니다.                                                                                                                                |

#### `relatedResources[].data` 객체 구조

**POPUP 타입:**

- `id` (Number): 팝업 ID
- `storeName` (String): 팝업 스토어명
- `address` (String, 선택): 팝업 주소 (일부 알림 타입에서만 제공)

**WAITING 타입:**

- `id` (Number): 대기 ID
- `waitingNumber` (Number): 대기 번호
- `registeredAt` (String, 선택): 대기 등록 시간 (일부 알림 타입에서만 제공)

**지원하는 알림 코드:**

- `REVIEW_REQUEST`: 리뷰 요청 (POPUP + WAITING 리소스 포함)
- `WAITING_CONFIRMED`: 대기 확정 (POPUP + WAITING 리소스 포함)
- `ENTER_3TEAMS_BEFORE`: 3팀 전 알림 (POPUP + WAITING 리소스 포함)
- `ENTER_NOW`: 입장 알림 (POPUP + WAITING 리소스 포함)
- `ENTER_TIME_OVER`: 입장 시간 초과 (POPUP + WAITING 리소스 포함)

기존 문서 양식을 참고하여 알림 읽기, 삭제 API 문서를 작성하겠습니다.

---

### ** ✅ 2. 알림 읽기**

---

특정 알림을 읽음 상태로 변경하는 API입니다.

- **엔드포인트:** `PATCH /api/notifications/{notificationId}/read`
- **설명:** 지정된 알림을 읽음 상태로 변경하고, 읽은 시간을 기록합니다. 본인의 알림만 읽기 상태로 변경할 수 있습니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **경로 파라미터 (Path Parameters):**

| 파라미터             | 타입     | 필수 여부 | 설명                | 예시    |
|------------------|--------|-------|-------------------|-------|
| `notificationId` | `Long` | 필수    | 읽기 처리할 알림의 고유 식별자 | `500` |

- **응답 포맷 (Data 객체 내부):**

```json
{
  "notificationId": 500,
  "notificationCode": "ENTER_NOW",
  "message": "지금 매장으로 입장 부탁드립니다. 즐거운 시간 보내세요!",
  "createdAt": "2025-06-28T15:30:00",
  "isRead": true,
  "relatedResources": [
    {
      "type": "WAITING",
      "data": {
        "id": 100
      }
    }
  ]
}
```

- **응답 객체 필드:**

| 필드                        | 타입        | 설명                                                  |
|---------------------------|-----------|-----------------------------------------------------|
| `notificationId`          | `Number`  | 알림의 고유 식별자                                          |
| `notificationCode`        | `String`  | 알림 종류를 식별하는 코드 (`WAITING_CONFIRMED`, `ENTER_NOW` 등) |
| `message`                 | `String`  | 알림 메시지 내용                                           |
| `createdAt`               | `String`  | 알림 생성 시각 (ISO 8601 형식)                              |
| `isRead`                  | `Boolean` | 알림 읽음 상태 (읽기 처리 후 항상 `true`)                        |
| `relatedResources`        | `Array`   | 알림과 관련된 리소스 정보 배열                                   |
| `relatedResources[].type` | `String`  | 리소스의 종류 (예: `POPUP`, `WAITING`, `MY_VISIT_HISTORY`) |
| `relatedResources[].data` | `Object`  | 리소스의 추가 정보를 담은 객체. 리소스 종류에 따라 다른 데이터 구조를 가집니다.      |

- **에러 응답:**
    - `404 Not Found`: 존재하지 않는 알림
    - `403 Forbidden`: 다른 회원의 알림에 접근 시도
    - `401 Unauthorized`: 인증되지 않은 사용자

---

### ** ✅ 3. 알림 삭제**

---

특정 알림을 삭제하는 API입니다.

- **엔드포인트:** `DELETE /api/notifications/{notificationId}`
- **설명:** 지정된 알림을 완전히 삭제합니다. 본인의 알림만 삭제할 수 있으며, 삭제된 알림은 복구할 수 없습니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **경로 파라미터 (Path Parameters):**

| 파라미터             | 타입     | 필수 여부 | 설명             | 예시    |
|------------------|--------|-------|----------------|-------|
| `notificationId` | `Long` | 필수    | 삭제할 알림의 고유 식별자 | `500` |

- **응답 포맷:**

```json
{
  "message": "알림 삭제 성공",
  "data": null
}
```

- **응답 설명:**
    - 성공적으로 삭제된 경우 `data` 필드는 `null`을 반환합니다.
    - `message` 필드에 성공 메시지가 포함됩니다.

- **에러 응답:**
    - `404 Not Found`: 존재하지 않는 알림
    - `403 Forbidden`: 다른 회원의 알림에 접근 시도
    - `401 Unauthorized`: 인증되지 않은 사용자

---

### **✅ 4. 실시간 알림 스트림 (SSE)**

---

Server-Sent Events를 통해 실시간으로 알림을 수신하는 API입니다.

- **엔드포인트:** `GET /api/notifications/stream`
- **설명:** SSE 연결을 통해 실시간으로 새로운 알림을 받을 수 있습니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **응답 타입:** `text/event-stream`
- **응답 포맷:** SSE 표준에 따른 이벤트 스트림

```
data: {"notificationId":123,"notificationCode":"ENTER_NOW","message":"지금 매장으로 입장 부탁드립니다.","createdAt":"2025-08-07T10:30:00","isRead":false,"relatedResource":{"type":"WAITING","id":456}}

data: {"notificationId":124,"notificationCode":"REVIEW_REQUEST","message":"방문은 어떠셨나요? 리뷰를 남겨주세요!","createdAt":"2025-08-07T11:00:00","isRead":false,"relatedResource":{"type":"POPUP","id":789}}
```

- **연결 관리:**
    - 클라이언트는 연결이 끊어질 경우 자동으로 재연결을 시도해야 합니다.
    - 서버는 30초마다 heartbeat를 전송하여 연결 상태를 유지합니다.
    - 인증 토큰이 만료되면 연결이 자동으로 종료됩니다.

---

### **✅ 5. SSE 연결 상태 조회**

---

현재 SSE 연결 상태를 확인하는 API입니다.

- **엔드포인트:** `GET /api/notifications/connection-status`
- **설명:** 현재 사용자의 SSE 연결이 활성화되어 있는지 확인합니다.
- **인증:** **필요** (액세스 토큰 쿠키)
- **응답 포맷 (Data 객체 내부):**

```json
true
```

| 응답 값    | 타입        | 설명                         |
|---------|-----------|----------------------------|
| `true`  | `Boolean` | SSE 연결이 활성화되어 있음           |
| `false` | `Boolean` | SSE 연결이 비활성화되어 있거나 연결되지 않음 |

---

---

## **⚠️ 에러 응답 포맷**

API 에러 발생 시 모든 엔드포인트는 통일된 에러 응답 형식을 반환합니다.

### **공통 에러 응답 구조**

```json
{
  "code": "ERROR_CODE",
  "message": "사용자 친화적 오류 메시지",
  "additionalInfo": "추가 정보 (선택적)",
  "errors": [
    {
      "parameterName": "필드명",
      "rejectedValue": "거부된 값",
      "reason": "검증 실패 사유"
    }
  ],
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/endpoint"
}
```

| 필드             | 타입       | 설명                                    | 포함 조건          |
|----------------|----------|---------------------------------------|----------------|
| `code`         | `String` | 에러 코드 (예: `MEMBER_NOT_FOUND`)         | 항상            |
| `message`      | `String` | 사용자 친화적 오류 메시지                        | 항상            |
| `additionalInfo` | `String` | 추가적인 에러 정보 (예: 실제 입력값)               | 비즈니스 예외 시에만   |
| `errors`       | `Array`  | 파라미터 검증 실패 상세 정보                     | 파라미터 검증 실패 시에만 |
| `timestamp`    | `String` | 에러 발생 시각 (ISO 8601 형식)                | 항상            |
| `path`         | `String` | 요청된 API 경로                           | 항상            |

### **에러 타입별 응답 예시**

#### **1. 비즈니스 예외 (Business Exception)**

**존재하지 않는 리소스 조회:**
```json
{
  "code": "POPUP_NOT_FOUND",
  "message": "팝업을 찾을 수 없습니다",
  "additionalInfo": "1234",
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/popups/1234"
}
```

**권한 없는 접근:**
```json
{
  "code": "ACCESS_DENIED_NOTIFICATION",
  "message": "해당 알림에 접근할 권한이 없습니다",
  "additionalInfo": "567",
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/notifications/567/read"
}
```

#### **2. 파라미터 검증 실패 (Parameter Validation Exception)**

**단일 파라미터 검증 실패:**
```json
{
  "code": "PARAMETER_VALIDATION_FAILED",
  "message": "요청 파라미터 검증에 실패했습니다",
  "errors": [
    {
      "parameterName": "size",
      "rejectedValue": -1,
      "reason": "페이지 크기는 0보다 커야 합니다"
    }
  ],
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/notifications"
}
```

**복수 파라미터 검증 실패:**
```json
{
  "code": "PARAMETER_VALIDATION_FAILED",
  "message": "요청 파라미터 검증에 실패했습니다",
  "errors": [
    {
      "parameterName": "name",
      "rejectedValue": "",
      "reason": "대기자 이름은 필수입니다"
    },
    {
      "parameterName": "peopleCount",
      "rejectedValue": 0,
      "reason": "대기 인원수는 1명 이상이어야 합니다"
    }
  ],
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/popups/1/waitings"
}
```

#### **3. 인증/인가 실패**

**인증되지 않은 사용자:**
```json
{
  "code": "AUTHENTICATION_REQUIRED",
  "message": "인증이 필요합니다",
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/notifications"
}
```

**만료된 토큰:**
```json
{
  "code": "EXPIRED_TOKEN",
  "message": "만료된 토큰입니다",
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/me/visits"
}
```

#### **4. 시스템 내부 오류**

```json
{
  "code": "INTERNAL_SERVER_ERROR",
  "message": "내부 서버 오류가 발생했습니다.",
  "timestamp": "2025-08-07T12:00:00",
  "path": "/api/popups"
}
```

### **주요 에러 코드 목록**

#### **인증/권한 관련 (4xx)**
- `AUTHENTICATION_REQUIRED` (401): 인증 필요
- `INVALID_TOKEN` (401): 유효하지 않은 토큰
- `EXPIRED_TOKEN` (401): 만료된 토큰
- `ACCESS_DENIED` (403): 접근 거부
- `ACCESS_DENIED_NOTIFICATION` (403): 알림 접근 권한 없음
- `ACCESS_DENIED_WAITING` (403): 대기 정보 접근 권한 없음

#### **리소스 미존재 관련 (404)**
- `MEMBER_NOT_FOUND`: 사용자를 찾을 수 없음
- `POPUP_NOT_FOUND`: 팝업을 찾을 수 없음
- `WAITING_NOT_FOUND`: 대기 정보를 찾을 수 없음
- `NOTIFICATION_NOT_FOUND`: 알림을 찾을 수 없음

#### **파라미터 검증 관련 (400)**
- `PARAMETER_VALIDATION_FAILED`: 요청 파라미터 검증 실패
- `INVALID_PAGE_SIZE`: 페이지 크기가 유효하지 않음
- `INVALID_READ_STATUS`: 유효하지 않은 읽음 상태
- `INVALID_SORT_OPTION`: 유효하지 않은 정렬 옵션
- `INVALID_PEOPLE_COUNT`: 대기 인원수가 유효하지 않음
- `INVALID_WAITING_PERSON_NAME`: 대기자 이름이 유효하지 않음

#### **외부 연동 관련 (502, 400)**
- `OAUTH_TOKEN_REQUEST_FAILED` (502): OAuth 토큰 요청 실패
- `OAUTH_USER_INFO_REQUEST_FAILED` (502): OAuth 사용자 정보 요청 실패
- `OAUTH_ERROR_RECEIVED` (400): OAuth 인증 과정 오류

### **🔒 공통 보안 정책**

- **본인 소유 검증**: 모든 알림 관련 API는 요청자가 해당 알림의 소유자인지 검증합니다.
- **JWT 인증**: 모든 요청에 유효한 JWT 액세스 토큰이 필요합니다.
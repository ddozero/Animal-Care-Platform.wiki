## API 명세서
- 노션 툴을 활용하여 **API 명세서와 개발일지를 작성하여 일정을 체계적으로 관리**하였습니다. 
- API 명세서에 **엔드포인트의 요청 및 응답 형식을 명확히 하여 포스트맨 툴로 백엔드 기능을 검증**할 수 있도록 하였습니다.
- 진행 상황과 이슈 및 해결 과정들을 실시간으로 공유하여 **팀원들과 프로젝트 진행 상황을 파악**할 수 있도록 하여 **협업 효율을 높였습니다**.

<br>

## 1️⃣ 사용자 기능

**🦮 봉사**

Name | Method | End Point
-- | -- | --
봉사 신청 | POST | /api/volunteers/{idx}/submit
봉사 상세 조회 | GET | /api/volunteers/{idx}
봉사 캘린더 조회 | GET | /api/volunteers/calendar
봉사 목록 조회 | GET | /api/volunteers

<details>
 <summary> 봉사 신청 </summary>

<br>

- **URL**: `/api/volunteers/{idx}/submit`
- **Method**: `POST`
- **RequestBody**: `VolunteersSubmitRequestDTO`
- **요청 조건**: 로그인 필요 (세션 기반)

**RequestBody: VolunteersSubmitRequestDTO**


필드명 | 타입 | 필수 | 설명
-- | -- | -- | --
userIdx | int | ✅ | 신청자 회원 번호 (세션에서 자동 주입)
volunteerIdx | int | ✅ | 봉사 번호
type | String | ✅ | 신청 구분 (개인/단체)
name | String | ✅ | 신청자 이름
email | String | ✅ | 이메일
tel | String | ✅ | 전화번호
birthDate | String (yyyy-MM-dd) | ✅ | 생년월일
groupName | String | ❌ | 단체명
groupTel | String | ❌ | 단체 연락처
male | int | ✅ | 남자 인원 수
female | int | ✅ | 여자 인원 수
description | String | ✅ | 신청 설명


**Response**


```
{
  "status": 200,
  "message": "봉사 신청이 완료되었습니다.",
  "data": null
}
```

**상태코드**

코드 | 의미
-- | --
200 | 신청 성공
400 | 요청 오류
401 | 로그인 필요
409 | 중복 신청 or 신청 불가 상태
500 | 서버 오류


</details>

<details>
 <summary> 봉사 상세 조회 </summary>

<br>

- **URL**: `/api/volunteers/{idx}`
- **Method**: `GET`

**Path Variable**

필드명 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 봉사 식별자

**Response**

```
{
  "status": 200,
  "message": "조회 성공",
  "data": {
    "idx": 15,
    "title": "강아지 산책 자원봉사",
    "volunteerDate": "2025-07-15",
    "time": 2,
    "location": "서울 강남구",
    "capacity": 10,
    "applicants": 4,
    "content": "보호소 강아지들과 함께 산책하는 봉사입니다.",
    "ageTarget": "성인",
    "createdAt": "2025-06-01",
    "type": "정기",
    "status": "모집중",
    "userIdx": 2,
    "shelter": "서울해바라기보호소",
    "shelterType": "지자체",
    "imagePath": "/volunteer/image/15.jpg",
    "filePaths": [
      "/volunteer/file/1.jpg",
      "/volunteer/file/2.jpg"
    ]
  }
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 조회 성공
404 | 해당 봉사 없음
500 | 서버 오류

<br>

</details>

<details>
 <summary> 봉사 캘린더 조회 </summary>

<br>

- **URL**: `/api/volunteers/calendar`
- **Method**: `GET`

**Response**

```
{
  "status": 200,
  "message": "조회 성공",
  "data": [
    {
      "idx": 15,
      "title": "강아지 산책 자원봉사",
      "volunteerDate": "2025-07-15",
      "time": 2,
      "location": "서울 강남구",
      "capacity": 10,
      "applicants": 4,
      "content": "보호소 강아지들과 함께 산책하는 봉사입니다.",
      "ageTarget": "성인",
      "createdAt": "2025-06-01",
      "type": "정기",
      "status": "모집중",
      "userIdx": 2,
      "shelter": "서울해바라기보호소",
      "shelterType": "지자체",
      "imagePath": "/volunteer/image/15.jpg",
      "filePaths": [
        "/volunteer/file/1.jpg",
        "/volunteer/file/2.jpg"
      ]
    }
  ]
}
```

**상태코드**

코드 | 의미
-- | --
200 | 조회 성공
400 | 잘못된 요청
500 | 서버 오류

</details>

<details>
 <summary> 봉사 목록 조회 </summary>

<br>

- **URL**: `/api/volunteers`
- **Method**: `GET`

**Query Parameters**

<html>

필드명 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 페이지 번호 (기본값: 0)
title | String | ❌ | 제목 검색어
content | String | ❌ | 내용 검색어
location | String | ❌ | 지역 필터
status | String | ❌ | 모집 상태 (ex: 모집중, 마감)
shelter | String | ❌ | 보호소 이름 필터
shelterType | String | ❌ | 보호소 유형
volunteerDate | String (yyyy-MM-dd) | ❌ | 봉사일자
type | String | ❌ | 봉사 유형 (ex: 정기, 특별)
time | int | ❌ | 봉사 시간 필터 (분 단위 또는 정수 시간 단위)

**응답 구조: OkPageResponseDTO<List<AllVolunteersResponseDTO>>**

```
{
  "status": 200,
  "message": "조회 성공",
  "data": [
    {
      "idx": 15,
      "title": "강아지 산책 자원봉사",
      "volunteerDate": "2025-07-15",
      "time": 2,
      "location": "서울 강남구",
      "capacity": 10,
      "applicants": 4,
      "content": "보호소 강아지들과 함께 산책하는 봉사입니다.",
      "ageTarget": "성인",
      "createdAt": "2025-06-01",
      "type": "정기",
      "status": "모집중",
      "userIdx": 2,
      "shelter": "서울해바라기보호소",
      "shelterType": "지자체",
      "imagePath": "/volunteer/image/15.jpg",
      "filePaths": ["/volunteer/file/1.jpg", "/volunteer/file/2.jpg"]
    }
  ],
 "pageInfo": {
        "totalCnt": 2000,
        "listSize": 15,
        "pageSize": 5,
        "cp": 1
  }
}
```

**상태코드**

코드 | 의미
-- | --
200 | 조회 성공
400 | 잘못된 요청
500 | 서버 오류

</details>

**🧑‍🤝‍🧑 고객지원**

Name | Method | End Point
-- | -- | --
공지사항 상세 조회 | GET | /api/support/{idx}
공지사항 전체 조회 | GET | /api/support

<details>
 <summary> 공지사항 전체 조회 </summary>

<br>

- **URL**: `/api/support`
- **Method**: `GET`

**Query Parameters**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 페이지 번호 (기본값: 0)
type | String | ❌ | 검색 기준 (title만 유효)
keyword | String | ❌ | 검색 키워드 (type=title일 경우 제목 검색)

**응답: OkPageResponseDTO<List<UserNoticeResponseDTO>>**

```
{
  "status": 200,
  "message": "게시물 상세정보 조회 성공",
  "data": {
    "idx": 1,
    "userIdx": 3,
    "boardTypeIdx": 2,
    "title": "공지사항 제목",
    "content": "공지사항 본문",
    "createdAt": "2025-06-30",
    "views": 12,
    "ref": 1,
    "lev": 0,
    "turn": 0,
    "filePaths": [
      "/resources/upload/공지사항/test.pdf"
    ]
  }
}

```

**상태코드**

코드 | 의미
-- | --
200 | 조회 성공
400 | 잘못된 요청 (파라미터 등)
500 | 서버 오류

</details>

<details>
 <summary> 공지사항 상세 조회 </summary>

<br>

- **URL**: `/api/support/{idx}`
- **Method**: `GET`

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 공지사항 식별자

**응답: OkResponseDTO<UserNoticeResponseDTO>**

```
{
  "status": 200,
  "message": "게시물 상세정보 조회 성공",
  "data": {
    "idx": 1,
    "userIdx": 3,
    "boardTypeIdx": 2,
    "title": "공지사항 제목",
    "content": "공지사항 본문",
    "createdAt": "2025-06-30",
    "views": 12,
    "ref": 1,
    "lev": 0,
    "turn": 0,
    "filePaths": [
      "/resources/upload/공지사항/test.pdf"
    ]
  }
}

```

**상태코드**

코드 | 의미
-- | --
200 | 조회 성공
404 | 게시물 없음
500 | 서버 오류

</details>

<br>


## 2️⃣ 보호시설 관리자 기능

Name | Method | End Point
-- | -- | --
보호소 게시글 목록 조회 | GET | /api/management/shelter/boards
보호소 게시글 상세 조회 | GET | /api/management/shelter/boards/{idx}
보호소 기본 정보 조회 | GET | /api/management/shelter
보호소 봉사 후기 목록 조회 | GET | /api/management/shelter/reviews/volunteer
보호소 입양 후기 목록 조회 | GET | /api/management/shelter/reviews/adoption
보호소 게시글 등록 | POST | /api/management/shelter/boards
보호소 게시글 파일 업로드 | POST | /api/management/shelter/boards/upload/{idx}
보호소 정보 파일 업로드 | POST | /api/management/shelter/upload/{idx}
봉사 후기 답글 등록 | POST | /api/management/shelter/volunteerReviews/reply
입양 후기 답글 등록 | POST | /api/management/shelter/adoptionReviews/reply
보호소 게시글 수정 | PUT | /api/management/shelter/boards/{idx}
보호소 기본 정보 수정 | PUT | /api/management/shelter
봉사 후기 답글 수정 | PUT | /api/management/shelter/volunteerReviews/reply/update/{idx}
입양 후기 답글 수정 | PUT | /api/management/shelter/adoptionReviews/reply/update/{idx}
보호소 게시글 삭제 | DELETE | /api/management/shelter/boards/{idx}
봉사 후기 답글 삭제 | DELETE | /api/management/shelter/volunteerReviews/reply/{idx}
입양 후기 답글 삭제 | DELETE | /api/management/shelter/adoptionReviews/reply/{idx}


<details>
 <summary> 보호소 게시글 목록 조회 </summary>

<br>

- **URL**: `/api/management/shelter/boards`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Parameters**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 페이지 번호 (기본값: 0)

**Response: OkPageResponseDTO<List<ShelterBoardResponseDTO>>**

```
{
  "status": 200,
  "message": "보호소 게시판 목록 조회 성공",
  "data": [
    {
      "idx": 1,
      "userIdx": 10,
      "boardTypeIdx": 3,
      "title": "7월 입소 동물 안내",
      "content": "이번 달 입소된 동물은 총 15마리입니다.",
      "createdAt": "2025-07-01",
      "views": 24,
      "ref": 1,
      "lev": 0,
      "turn": 0,
      "filesPath": "/upload/boards/1/notice.pdf",
      "imagePath": [
        "/upload/boards/1/0.jpg",
        "/upload/boards/1/1.jpg"
      ]
    }
  ],
 "pageInfo": {
        "totalCnt": 2000,
        "listSize": 15,
        "pageSize": 5,
        "cp": 1
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 조회 성공
404 | 게시글 없음
400 | 기타 오류 발생

</details>

<details>
 <summary> 게시글 상세 조회 </summary>

<br>

- **URL**: `/api/management/shelter/boards/{idx}`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 게시글 고유 번호

**Response: OkResponseDTO<ShelterBoardResponseDTO>**

```
{
  "status": 200,
  "message": "게시물 상세정보 조회 성공",
  "data": {
    "idx": 1,
    "userIdx": 10,
    "boardTypeIdx": 3,
    "title": "7월 입소 동물 안내",
    "content": "이번 달 입소된 동물은 총 15마리입니다.",
    "createdAt": "2025-07-01",
    "views": 24,
    "ref": 1,
    "lev": 0,
    "turn": 0,
    "filesPath": "/upload/boards/1/notice.pdf",
    "imagePath": [
      "/upload/boards/1/0.jpg",
      "/upload/boards/1/1.jpg"
    ]
  }
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 상세 조회 성공
404 | 게시글 없음 또는 삭제됨
400 | 기타 오류 발생

</details>

<details>
 <summary> 보호소 기본 정보 조회 </summary>

<br>

- **URL**: `/api/management/shelter`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Response: OkResponseDTO<AllManageShelterResponseDTO>**

```
{
  "status": 200,
  "message": "보호소 기본정보 조회 성공",
  "data": {
    "idx": 1,
    "type": "공공",
    "tel": "02-1234-5678",
    "shelterName": "서울 해바라기 보호소",
    "personName": "김보호",
    "zipCode": 06236,
    "address": "서울특별시 강남구 테헤란로 123",
    "addressDetail": "301호",
    "email": "shelter@example.com",
    "description": "서울 지역 공공 보호소입니다.",
    "businessNumber": "123-45-67890",
    "businessFile": "/upload/docs/business/1234567890.pdf",
    "imagePaths": [
      "/upload/shelters/1/0.jpg",
      "/upload/shelters/1/1.jpg"
    ],
    "filePaths": [
      "/upload/shelters/1/guide.pdf"
    ]
  }
}

```

**상태 코드**

코드 | 의미
-- | --
200 | 보호소 기본정보 조회 성공
404 | 보호소 정보 없음

</details>

<details>
 <summary> 보호소 봉사 리뷰 목록 조회 </summary>

<br>

- **URL**: `/api/management/shelter/reviews/volunteer`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Parameters**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 현재 페이지 (기본값: 0)

**Response: OkPageResponseDTO<List<ManageVolunteerReviewResponseDTO>>**

```
{
  "status": 200,
  "message": "리뷰 조회 성공",
  "data": [
    {
      "reviewIdx": 101,
      "userIdx": 12,
      "shelterIdx": 1,
      "volunteerIdx": 88,
      "nickName": "봉사천사",
      "shelterName": "서울 해바라기 보호소",
      "volunteerTitle": "강아지 산책 자원봉사",
      "content": "따뜻한 분위기의 봉사였어요.",
      "createdAt": "2025-07-01",
      "ref": 101,
      "lev": 0,
      "turn": 0,
      "imagePath": "/upload/reviews/101/0.jpg"
    }
  ],
 "pageInfo": {
        "totalCnt": 2000,
        "listSize": 15,
        "pageSize": 5,
        "cp": 1
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 조회 성공
404 | 작성된 리뷰 없음

</details>

<details>
 <summary> 보호소 입양 후기 목록 조회 </summary>

<br>

- **URL**: `/api/management/shelter/reviews/adoption`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Parameters**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 현재 페이지 (기본값: 0)


**Response: OkPageResponseDTO<List<ManageAdoptionReviewResponseDTO>>**

```
{
  "status": 200,
  "message": "리뷰 조회가 완료되었습니다.",
  "data": [
    {
      "reviewIdx": 33,
      "userIdx": 5,
      "shelterIdx": 1,
      "animalIdx": 90,
      "nickName": "행복한가족",
      "shelterName": "서울 해바라기 보호소",
      "animalName": "초코",
      "content": "입양 후 가족 모두가 행복해졌습니다.",
      "createdAt": "2025-07-01",
      "ref": 33,
      "lev": 0,
      "turn": 0,
      "imagePath": "/upload/reviews/adoption/33/0.jpg"
    }
  ],
 "pageInfo": {
        "totalCnt": 2000,
        "listSize": 15,
        "pageSize": 5,
        "cp": 1
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 조회 성공
404 | 작성된 리뷰 없음

</details>

<details>
 <summary> 보호소 게시글 등록 </summary>

<br>

- **URL**: `/api/management/shelter/boards`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Body: ShelterBoardRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
boardTypeIdx | int | ✅ | 게시판 유형 번호
title | String | ✅ | 게시글 제목
content | String | ✅ | 게시글 내용

```
{
  "boardTypeIdx": 2,
  "title": "봉사활동 안내",
  "content": "7월 자원봉사 관련 내용을 안내드립니다."
}
```

**Response: OkResponseDTO<Integer>**

```
{
  "status": 201,
  "message": "게시물 등록 완료",
  "data": 7
}
```

**상태 코드**

코드 | 의미
-- | --
201 | 게시글 등록 성공
403 | 보호소 담당자가 아님 (접근 권한 없음)
400 | 기타 오류 (예: 서버 오류, 등록 실패 등)

</details>

<details>
 <summary> 보호소 게시글 파일 업로드 </summary>

<br>

- **URL**: `/api/management/shelter/boards/upload/{idx}`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)
- **요청 형식**: `multipart/form-data`

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 게시글 고유 번호

**Request Part**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
files | MultipartFile[] | ✅ | 업로드할 파일 목록

**예시 (Postman 등에서)**

`Content-Type`: multipart/form-data
`files`: 여러 이미지 또는 PDF 파일 선택

**Response: OkResponseDTO<Void>**

```
{
  "status": 201,
  "message": "파일 업로드가 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
201 | 파일 업로드 성공
400 | 파일 업로드 실패 또는 서버 오류

</details>

<details>
 <summary> 보호소 정보 파일 업로드 </summary>

<br>

- **URL**: `/api/management/shelter/upload/{idx}`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 보호소 고유번호

**Request**

- `multipart/form-data` 형식
- Key: `files`
- Value: 업로드할 이미지 또는 파일 배열

**Response: OkResponseDTO<Void>**

```
{
  "status": 201,
  "message": "파일 업로드가 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
201 | 파일 업로드 성공
400 | 파일 없음
500 | 서버 내부 오류 (파일 저장 실패)

</details>

<details>
 <summary> 봉사 후기 답글 등록 </summary>

<br>

- **URL**: `/api/management/shelter/volunteerReviews/reply`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Body: ManageVolunteerReplyRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
reviewIdx | Integer | ✅ | 원본 리뷰 고유 번호
volunteerIdx | Integer | ✅ | 해당 봉사 고유 번호
content | String | ✅ | 답글 내용
ref | int | ❌ | 글 그룹 번호
lev | int | ❌ | 계층 (댓글 = 1)
turn | int | ❌ | 정렬 순서

```
{
  "reviewIdx": 101,
  "volunteerIdx": 88,
  "content": "좋은 말씀 감사합니다.",
  "ref": 101,
  "lev": 1,
  "turn": 1
}
```

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰에 답글이 작성되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 답글 등록 성공
400 | 등록 실패 또는 잘못된 요청

</details>

<details>
 <summary> 입양 후기 답글 등록 </summary>

<br>

- **URL**: `/api/management/shelter/adoptionReviews/reply`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Body: ManageAdoptionReplyRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
reviewIdx | Integer | ✅ | 원본 리뷰 고유 번호
animalIdx | Integer | ✅ | 관련 유기동물 고유 번호
content | String | ✅ | 답글 내용
ref | int | ❌ | 글 그룹 번호
lev | int | ❌ | 계층 (댓글 = 1)
turn | int | ❌ | 정렬 순서

```
{
  "reviewIdx": 33,
  "animalIdx": 90,
  "content": "입양 감사합니다. 저희도 기쁩니다!",
  "ref": 33,
  "lev": 1,
  "turn": 1
}
```

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰에 답글이 작성되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 답글 등록 성공
400 | 등록 실패 또는 잘못된 요청

</details>


<details>
 <summary> 보호소 게시글 수정 </summary>

<br>

- **URL**: `/api/management/shelter/boards/{idx}`
- **Method**: `PUT`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 수정할 게시글 번호

**Request Body: ShelterBoardRequestDTO**

```
{
  "boardTypeIdx": 2,
  "title": "게시글 제목 수정",
  "content": "수정된 게시글 내용입니다."
}
```

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "게시글 수정이 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 게시글 수정 성공
404 | 게시글이 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>


<details>
 <summary> 보호소 기본정보 수정 </summary>

<br>

- **URL**: `/api/management/shelter`
- **Method**: `PUT`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Body: ShelterInfoUpdateRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
shelterName | String | ✅ | 보호소 이름
personName | String | ✅ | 보호소 담당자 이름
tel | String | ✅ | 보호소 전화번호
zipCode | Integer | ✅ | 우편번호
address | String | ✅ | 보호소 기본 주소
addressDetail | String | ❌ | 상세 주소
email | String | ❌ | 이메일 주소
description | String | ❌ | 보호소 설명
businessNumber | String | ❌ | 사업자 등록번호
businessFile | String | ❌ | 사업자 등록증 파일 경로

```
{
  "shelterName": "서울 해바라기 보호소",
  "personName": "김보호",
  "tel": "02-1234-5678",
  "zipCode": 06236,
  "address": "서울특별시 강남구 테헤란로 123",
  "addressDetail": "301호",
  "email": "shelter@example.com",
  "description": "서울 지역 공공 보호소입니다.",
  "businessNumber": "123-45-67890",
  "businessFile": "/upload/docs/business/1234567890.pdf"
}
```

**Response: OkResponseDTO<ShelterInfoUpdateRequestDTO>**

```
{
  "status": 200,
  "message": "보호소 정보가 수정되었습니다.",
  "data": {
    "shelterName": "서울 해바라기 보호소",
    "personName": "김보호",
    "tel": "02-1234-5678",
    "zipCode": 6236,
    "address": "서울특별시 강남구 테헤란로 123",
    "addressDetail": "301호",
    "email": "shelter@example.com",
    "description": "서울 지역 공공 보호소입니다.",
    "businessNumber": "123-45-67890",
    "businessFile": "/upload/docs/business/1234567890.pdf"
  }
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 보호소 정보 수정 성공

</details>

<details>
 <summary> 봉사 후기 답글 수정 </summary>

<br>

- **URL**: `/api/management/shelter/volunteerReviews/reply/update/{idx}`
- **Method**: `PUT`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 수정할 답글의 리뷰 번호

**Request Body: ManageVolunteerReplyRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
reviewIdx | Integer | ✅ | 리뷰 원글 번호 (Path와 동일)
volunteerIdx | Integer | ✅ | 해당 봉사 고유 번호
content | String | ✅ | 답글 내용
ref | int | ❌ | 글 그룹 번호
lev | int | ❌ | 계층
turn | int | ❌ | 정렬 순서
userIdx | int | ❌ | 서버에서 세션 기준 설정됨

```
{
  "reviewIdx": 101,
  "volunteerIdx": 88,
  "content": "수정된 답글 내용입니다.",
  "ref": 101,
  "lev": 1,
  "turn": 1
}
```

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰 답글 수정이 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 답글 수정 성공
404 | 리뷰 원글이 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>

<details>
 <summary> 입양 후기 답글 수정 </summary>

<br>

- **URL**: `/api/management/shelter/adoptionReviews/reply/update/{idx}`
- **Method**: `PUT`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 수정할 입양 리뷰 답글 번호

**Request Body: ManageAdoptionReplyRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
reviewIdx | Integer | ✅ | 리뷰 원글 번호 (Path와 동일)
animalIdx | Integer | ✅ | 관련 유기동물 고유 번호
content | String | ✅ | 수정할 답글 내용
ref | int | ❌ | 글 그룹 번호
lev | int | ❌ | 계층
turn | int | ❌ | 정렬 순서
userIdx | int | ❌ | 서버에서 세션 기준 설정됨

```
{
  "reviewIdx": 45,
  "animalIdx": 12,
  "content": "답글을 수정했습니다.",
  "ref": 45,
  "lev": 1,
  "turn": 1
}
```

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰 답글 수정이 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 답글 수정 성공
404 | 리뷰가 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>

<details>
 <summary> 보호소 게시글 삭제 </summary>

<br>

- **URL**: `/api/management/shelter/boards/{idx}`
- **Method**: `DELETE`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 삭제할 게시글 번호

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "게시글 삭제가 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 게시글 삭제 성공
404 | 게시글이 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>

<details>
 <summary> 봉사 후기 답글 삭제 </summary>

<br>

- **URL**: `/api/management/shelter/volunteerReviews/reply/{idx}`
- **Method**: `DELETE`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 삭제할 답글의 리뷰 번호

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰 답글 삭제가 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 답글 삭제 성공
404 | 삭제할 리뷰가 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>

<details>
 <summary> 입양 후기 답글 삭제 </summary>

<br>

- **URL**: `/api/management/shelter/adoptionReviews/reply/{idx}`
- **Method**: `DELETE`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 삭제할 리뷰 답글 번호

**Response: OkResponseDTO<Void>**

```
{
  "status": 200,
  "message": "리뷰 답글 삭제가 완료되었습니다.",
  "data": null
}
```

**상태 코드**

코드 | 의미
-- | --
200 | 리뷰 답글 삭제 성공
404 | 리뷰가 존재하지 않음
403 | 보호소 관리자가 아님
400 | 기타 오류 발생

</details>

<br>

## 3️⃣ 지원사업 기능

Name | Method | End Point
-- | -- | --
지원사업 리스트 조회 | GET | /api/admin/donations
지원사업 키워드 검색 | GET | /api/admin/donations?keyword={keyword} 
후원자 리스트 조회 | GET | /api/admin/donations/{idx}/user
지원사업 상세정보 조회 | GET | /api/admin/donations/{idx}
지원사업 등록 | POST | /api/admin/donations
지원사업 수정 | PUT | /api/admin/donations/{idx}
지원사업 삭제 | DELETE | /api/admin/donations/{idx}
지원사업 파일업로드 | POST | /api/admin/donations/upload/{idx}

<details>
 <summary> 지원사업 리스트 조회 </summary>

<br>

- **URL**: `/api/admin/donations`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Query Parameter**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 현재 페이지 (기본값 0)
name | string | ❌ | 지원사업명 (검색용)
status | string | ❌ | 지원사업 상태 (검색용)

**응답: OkPageResponseDTO**

```
{
  "status": 200,
  "message": "지원사업 목록 조회 성공",
  "data": [
    {
      "idx": 1,
      "name": "희망 나눔 캠페인",
      "status": "진행중",
      "startDate": "2025-07-01",
      "endDate": "2025-07-31",
      "createdAt": "2025-06-30",
      "views": 120
    },
    {
      "idx": 2,
      "name": "청소년 장학 지원",
      "status": "종료",
      "startDate": "2025-06-01",
      "endDate": "2025-06-30",
      "createdAt": "2025-05-25",
      "views": 98
    }
  ],
  "page": {
    "currentPage": 1,
    "totalPage": 5,
    "totalCount": 42
  }
}
```

**상태코드**

코드 | 의미
-- | --
200 | 지원사업 목록 조회 성공
400 | 잘못된 접근
401 | 로그인 필요 (미인증 사용자)
403 | 관리자 전용 접근 제한
404 | 데이터가 존재하지 않음
500 | 서버 오류

</details>

<details>
 <summary> 지원사업 상세정보 조회 </summary>

<br>

- **URL**: `/api/admin/donations/{idx}`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 지원사업 번호

**응답: OkResponseDTO**

```
{
  "status": 200,
  "message": "지원사업 상세 정보 조회 성공",
  "data": {
    "idx": 1,
    "name": "희망 나눔 캠페인",
    "status": "진행중",
    "content": "저소득 가정을 위한 지원사업",
    "startDate": "2025-07-01",
    "endDate": "2025-07-31",
    "createdAt": "2025-06-30",
    "views": 120,
    "filePaths": [
      "/resources/upload/donations/희망나눔_캠페인.pdf"
    ]
  }
}
```

**상태코드**

코드 | 의미
-- | --
200 | 지원사업 상세 정보 조회 성공
400 | 잘못된 접근
401 | 로그인 필요 (미인증 사용자)
403 | 관리자 전용 접근 제한
404 | 데이터가 존재하지 않음
500 | 서버 오류

</details>

<details>
 <summary> 후원자 리스트 조회 </summary>

<br>

- **URL**: `/api/admin/donations/{idx}/user`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 지원사업 번호

**Query Parameter**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
cp | int | ❌ | 현재 페이지 (기본값 0)

**응답: OkPageResponseDTO**

```
{
  "status": 200,
  "message": "조회 성공",
  "data": [
    {
      "userIdx": 101,
      "userName": "홍길동",
      "donationAmount": 50000,
      "donationDate": "2025-07-10"
    },
    {
      "userIdx": 102,
      "userName": "김철수",
      "donationAmount": 30000,
      "donationDate": "2025-07-11"
    }
  ],
  "page": {
    "currentPage": 1,
    "totalPage": 3,
    "totalCount": 25
  }
}
```

**상태코드**

코드 | 의미
-- | --
200 | 후원자 목록 조회 성공
400 | 잘못된 접근
401 | 로그인 필요 (미인증 사용자)
403 | 관리자 전용 접근 제한
404 | 후원자가 존재하지 않음
500 | 서버 오류

</details>

<details>
 <summary> 지원사업 등록 </summary>

<br>

- **URL**: `/api/admin/donations`
- **Method**: `GET`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Request Body: AdminAddDonationRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
name | string | ✅ | 지원사업명
content | string | ✅ | 지원사업 내용
startDate | string | ✅ | 시작일 (YYYY-MM-DD)
endDate | string | ✅ | 종료일 (YYYY-MM-DD)
status | string | ✅ | 상태 (예: 진행중, 종료)
filePaths | string[] | ❌ | 첨부파일 경로 리스트

**응답: OkResponseDTO**

```
{
  "status": 201,
  "message": "지원사업 등록 완료",
  "data": 5 //등록된 지원사업의 고유 idx
}
```

</details>

<details>
 <summary> 지원사업 수정 </summary>

<br>

- **URL**: `/api/admin/donations/{idx}`
- **Method**: `PUT`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)


**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 수정할 지원사업 번호

**Request Body: AdminUpdateRequestDTO**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
name | string | ✅ | 지원사업명
content | string | ✅ | 지원사업 내용
startDate | string | ✅ | 시작일 (YYYY-MM-DD)
endDate | string | ✅ | 종료일 (YYYY-MM-DD)
status | string | ✅ | 상태 (예: 진행중, 종료)
filePaths | string[] | ❌ | 첨부파일 경로 리스트

**응답: OkResponseDTO**

```
{
  "status": 200,
  "message": "지원사업 수정 성공",
  "data": null
}
```

**상태코드**

코드 | 의미
-- | --
200 | 지원사업 수정 성공
400 | 지원사업 수정 실패 (잘못된 요청)
401 | 로그인 필요 (미인증 사용자)
403 | 관리자 전용 접근 제한
404 | 지원사업을 찾을 수 없음
500 | 서버 오류

</details>

<details>
 <summary> 지원사업 삭제 </summary>

<br>

- **URL**: `/api/admin/donations/{idx}`
- **Method**: `DELETE`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 삭제할 지원사업 번호

**응답: OkResponseDTO**

```
{
  "status": 200,
  "message": "지원사업 삭제 성공",
  "data": null
}
```

**상태코드**

코드 | 의미
-- | --
200 | 지원사업 삭제 성공
400 | 지원사업 삭제 실패 (잘못된 요청)
401 | 로그인 필요 (미인증 사용자)
403 | 관리자 전용 접근 제한
404 | 지원사업을 찾을 수 없음

</details>

<details>
 <summary> 지원사업 파일 업로드 </summary>

<br>

- **URL**: `/api/admin/donations/upload/{idx}`
- **Method**: `POST`
- **인증 필요**: ✅ 로그인 필요 (세션 기반)

**Path Variable**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
idx | int | ✅ | 지원사업 번호

**Request Form Data**

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
files | MultipartFile[] | ✅ | 업로드할 파일들

**응답: OkResponseDTO**

```
{
  "status": 201,
  "message": "첨부파일 업로드 성공",
  "data": null
}
```

**상태코드**

코드 | 의미
-- | --
201 | 첨부파일 업로드 성공
400 | 첨부파일 업로드 실패 (잘못된 요청)
404 | 지원사업을 찾을 수 없음
500 | 서버 오류

</details>
## API 명세서
- 노션 툴을 활용하여 **API 명세서와 개발일지를 작성하여 일정을 체계적으로 관리**하였습니다. 
- API 명세서에 **엔드포인트의 요청 및 응답 형식을 명확히 하여 포스트맨 툴로 백엔드 기능을 검증**할 수 있도록 하였습니다.
- 진행 상황과 이슈 및 해결 과정들을 실시간으로 공유하여 **팀원들과 프로젝트 진행 상황을 파악**할 수 있도록 하여 **협업 효율을 높였습니다**.


### 1️⃣ [사용자] 봉사 기능

Name | Method | End Point
-- | -- | --
봉사 신청 | POST | /api/volunteers/{idx}/submit
봉사 상세 조회 | GET | /api/volunteers/{idx}
봉사 캘린더 조회 | GET | /api/volunteers/calendar
봉사 목록 조회 | GET | /api/volunteers

<br>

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




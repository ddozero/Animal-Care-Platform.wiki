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

**<RequestBody: VolunteersSubmitRequestDTO>**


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



## API 명세서
- 노션 툴을 활용하여 **API 명세서와 개발일지를 작성하여 일정을 체계적으로 관리**하였습니다. 
- API 명세서에 **엔드포인트의 요청 및 응답 형식을 명확히 하여 포스트맨 툴로 백엔드 기능을 검증**할 수 있도록 하였습니다.
- 진행 상황과 이슈 및 해결 과정들을 실시간으로 공유하여 **팀원들과 프로젝트 진행 상황을 파악**할 수 있도록 하여 **협업 효율을 높였습니다**.




### 1️⃣ [사용자] 봉사 기능

Name | Method | End Point | 담당자
-- | -- | -- | --
봉사 신청 | POST | /api/volunteers/{idx}/submit 
봉사 상세 조회 | GET | /api/volunteers/{idx} 
봉사 캘린더 조회 | GET | /api/volunteers/calendar 
봉사 목록 조회 | GET | /api/volunteers 



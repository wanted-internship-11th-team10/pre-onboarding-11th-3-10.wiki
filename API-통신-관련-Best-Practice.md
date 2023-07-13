# 공통
- axios custom 을 위한 customAxios 제작
- EndPoints로 API response DTO type 설정(octokit/type)
- 로직 재활용을 위한 customHook 분리

# 이슈 목록 조회 API(fetchGithubIssues)
- 페이지 번호, 오너명, 저장소명을 인자로 받는 함수(owner,repo = default)
## customhook(useFetchIssues)
- 페이지 번호를 state로 관리

# 이슈 상세 조회 API(fetchIssue)
- 이슈 번호, 오너명, 저장소명을 인자로 받는 함수(owner,repo = default)
## customhook(useFetchIssue)
- cache table에서 해당 이슈 데이터를 검사 후 없을 시에만 API 통신(메모리 절약)



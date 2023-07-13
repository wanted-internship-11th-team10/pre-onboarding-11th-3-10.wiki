
# `customAxios` 제작
```js
export const client = axios.create({
  baseURL: BASE_URL,
  headers: {
    Accept: 'application/vnd.github+json',
    Authorization: `Bearer ${GITHUB_TOKEN}`,
    'X-GitHub-Api-Version': '2022-11-28',
  },
});
```
- `EndPoints`로 `API response DTO type` 설정(`octokit/type`)
- 로직 재활용을 위한 `customHook` 분리

# 이슈 목록 조회 API
- 페이지 번호, 오너명, 저장소명을 인자로 받는 함수(owner,repo = default)
- `customHook`에서 페이지 번호를 `state`로 관리

# 이슈 상세 조회 API
- 이슈 번호, 오너명, 저장소명을 인자로 받는 함수(owner,repo = default)
- `customHook`에서 `cache table`을 검사하여 해당 이슈 데이터의 여부를 판단하여 API 통신(메모리 절약을 위함)



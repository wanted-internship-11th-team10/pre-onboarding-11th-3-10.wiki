
# 공통
## customAxios 제작
- 이슈 목록 및 상세 조회 두가지 API의 공통적인 요소(header,baseURL)에 대한 customAxios를 작성하여 중복 코드를 방지하였습니다.
### 예시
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
## 서버 데이터 객체 타입 지정
- github에서 제공하는 octokit/type를 import 하여 EndPoints라는 이름으로 `API response DTO type`에 대해 정의하였습니다.


## API 종류
### 이슈 목록 조회 API
- `customHook`에서 네가지의 state를 관리합니다.
<img width="607" alt="스크린샷 2023-07-13 오후 6 00 27" src="https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/69412482/f1f0e5fb-f5f5-452a-b45a-0f4dcaa00f79">

- 인피니티옵저버를 통해 fetchNextPage 함수가 실행되면 page++하게 됩니다.
- useEffect 의존성 배열의 page 값이 변경됨에 따라 API 함수가 실행되고 page + 1을 인자로 주입하게 됩니다.

### 이슈 상세 조회 API
- `customHook`에서 `issue 상세 데이터`를 담을 `state`를 관리합니다.
- `cache table` 내 해당 이슈 데이터의 존재 여부를 검사하고 없을 경우에만 해당 API가 사용됩니다. 이는 메모리 누수를 방지하기 위함 입니다.
<img width="770" alt="스크린샷 2023-07-13 오후 6 15 36" src="https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/69412482/e78b44f8-15f5-4fab-9956-6048138b6f4c">

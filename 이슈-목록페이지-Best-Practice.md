# 역할
- 이슈 목록 페이지에서는 해당 repository 의 이슈를 API 응답에 따라 출력합니다. (per_page = 30)

# component
## issueList
- API response를 하위 컴포넌트에게 props로 전달합니다. 역할을 분리하기 위해 하위 컴포넌트에서 실질적인 이슈 목록에 대한 매핑을 수행합니다.
- Context의 Loading 값을 이용해 Loading 컴포넌트를 조건부 렌더링합니다.
- 무한스크롤 훅을 사용해 element를 감지하고 다음 페이지 데이터를 요청합니다.
 
## issues
- 상위 컴포넌트로부터 전달 받은 이슈 목록을 JSX로 매핑합니다. 
- 이슈 목록의 index가 4의 배수인 경우 광고 배너를 함께 출력합니다.
- 이슈 배너를 클릭할 경우 navigator 를 통해 해당 이슈의 상세 페이지로 이동합니다.
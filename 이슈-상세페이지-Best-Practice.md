## 이슈 상세페이지

``` js
export function Issue() {
  const issue = useFetchIssue();

  if (!issue) return;
  return (
    <div>
      {isIssueDataType(issue) && (
        <ScrollTop>
          <Container>
            <ImgWrapper>
              <img src={issue.user?.avatar_url} />
            </ImgWrapper>
            <IssueBanner
              issueNumber={issue.number}
              title={issue.title}
              author={issue.user?.login}
              created_at={issue.created_at}
              comments={issue.comments}
            />
          </Container>
          <BodyContainer>
            <ReactMarkdown className={style.reactMarkDown}>{issue.body ?? ''}</ReactMarkdown>
          </BodyContainer>
        </ScrollTop>
      )}
    </div>
  );
}
``` 

## Container
useFetchIssue를 통해 받아온 issue를 그려줍니다.

## BodyContainer 
마크다운 문법을 적용한 body를 구현하기 위해 react-markdown 라이브러리를 사용했습니다.<br/>
또한 link, table, checklist 등의 형식을 표현하기 위해 속성으로 remark-gfm 를 추가하였습니다.<br/>
<a href="https://www.npmjs.com/package/react-markdown">react-markdown</a>
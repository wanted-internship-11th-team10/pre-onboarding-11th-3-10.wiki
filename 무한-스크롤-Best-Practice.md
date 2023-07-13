## ❗️ Best Practice 선정 이유
무한 스크롤을 구현하는데는 다양한 방법이 존재합니다. 특히, scroll event를 이용하면 쉽고 빠르게 구현할 수 있지만, 이러한 방식은 reflow에 의해 좋지 않은 렌더링 성능을 보여줄 수 있고, 기대한 대로 동작하지 않을 수 있는 문제점이 있습니다. 따라서 기본적으로 브라우저의 viewport와 target으로 설정한 요소의 교차점을 관찰한 뒤, 해당 target이 viewport에 포함되는지 구별하는 기능을 제공하는 IntersectionObserver API를 사용하여 무한 스크롤을 구현하는 방식을 Best Practice로 선정하였습니다.

## ❗️ 구현 방식
### 1. useInfiniteScroll Hook 생성

IntersectionObserver를 사용하여 target과 viewport 사이의 교차 지점을 추적하는 `useInfiniteScroll Hook`을 생성합니다.

```tsx
// useInfiniteScroll.tsx

import { useCallback, useEffect, useRef } from 'react';

type IntersectHandler = () => void;

export function useInfiniteScroll(onIntersect: IntersectHandler, options?: IntersectionObserverInit) {
  const ref = useRef<HTMLDivElement>(null);

  const callback = useCallback(
    (entries: IntersectionObserverEntry[], observer: IntersectionObserver) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          observer.unobserve(entry.target);
          onIntersect();
        }
      });
    },
    [onIntersect],
  );

  useEffect(() => {
    if (!ref.current) return;
    const observer = new IntersectionObserver(callback, options);

    observer.observe(ref.current);

    return () => observer.disconnect();
  }, [ref, callback, options]);

  return ref;
}
```

### 2. issue 목록 마지막 요소에 ref 전달

무한 스크롤을 적용할 이슈 목록의 마지막 요소(`<Target />`)에 useInfiniteScroll 함수로부터 반환된 ref를 전달합니다.
또한, 마지막 요소가 observed 되었고 로딩 상태가 아니면서 다음 페이지가 존재한다면 현재 page 값을 다음 page 값으로 업데이트 하는 fetchNextPage() 함수를 수행합니다.

```tsx
export function IssueList() {
  const [issues, isLoading, hasNextPage, fetchNextPage] = useIssueContext();

  const ref = useInfiniteScroll(() => {
    if (!isLoading && hasNextPage) fetchNextPage();
  });

  return (
    <>
      <Issues issues={issues} />
      <Target ref={ref} />
      {isLoading && <Loading isFullWidth />}
    </>
  );
}
```

### 3. 실제 데이터 가져오기

fetchNextPage()를 통해 page 값이 업데이트 된다면 실제로 해당 페이지의 issue 목록을 가져오는 요청을 통해 데이터를 가져옵니다.

```tsx
export function useFetchIssues(size = PER_PAGE): InfiniteQuery {
  const [page, setPage] = useState(1);
  const [hasNextPage, setHasNextPage] = useState(true);
  const [isLoading, setIsLoading] = useState(false);
  const [data, setData] = useState<IssueData[]>([]);

  const fetchNextPage = () => setPage((prev) => prev + 1);

  useEffect(() => {
    setIsLoading(true);

    fetchGithubIssues(page).then((res) => {
      if (res.length < size) setHasNextPage(false);

      setData((prev) => [...prev, ...res]);
      setIsLoading(false);
    });
  }, [page, size]);

  return [data, isLoading, hasNextPage, fetchNextPage];
}
```

## ❗️ 적용 결과

![ezgif com-video-to-gif](https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/64947440/d5eb04eb-019f-4ebd-88f3-29003579a5fb)

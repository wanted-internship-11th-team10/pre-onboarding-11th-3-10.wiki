# Suspense
## Best Practice 선정 이유
기존 데이터 패치 방식은 데이터 관련 `state`를 선언하고 `useEffect`에서 API 요청 함수를 실행해서 `state`를 업데이트하는 것입니다. 이 과정에서 데이터 로딩 여부에 따라 분기문으로 로딩 컴포넌트와 데이터 관련 컴포넌트를 렌더링했습니다. 이러한 방식은 선언형 프로그래밍보다는 명령형 프로그래밍인 느낌이 더 강합니다.  

`Suspense`는 어떤 작업이 끝날 때까지 자식 컴포넌트의 렌더링을 잠시 중단시키고 다른 컴포넌트를 먼저 렌더링할 수 있게 해줍니다. 따라서 `Suspense`를 사용하면 로딩 관련 책임을 `Suspense`에게 넘기고 기존 컴포넌트는 UI 선언 자체에 집중할 수 있습니다.

```tsx
<Suspense fallback={<Loading />}>
  <Issue />
</Suspense>
```

`Issue` 컴포넌트는 관련 데이터가 캐시에 없으면 API 요청으로 받아와야 합니다.  
이 때 위와 같이 `Suspense`로 컴포넌트를 감싸주면 API 요청 중에 fallback UI를 보여줬다가 요청이 완료됐을 때 `Issue` 컴포넌트를 렌더링할 수 있습니다.

## 고려 사항
`Suspense`는 대략적으로 다음과 같이 동작합니다.

- 컴포넌트는 `Suspense`에게 Promise를 throw
- Promise가 Pending이면 fallback UI를 렌더링
- Promise가 Resolve되면 Suspense는 Fallback UI를 보여주는 것을 멈추고 컴포넌트 렌더링

위와 같이 로직을 처리하기 위해 Promise를 throw할 수 있는 `wrapPromise`를 작성했습니다.

```ts
// wrapPromise.ts
export function wrapPromise<T>(promise: Promise<T>) {
  let status = 'pending';
  let result: T;
  let error: Error;

  const suspend = promise
    .then((res) => {
      status = 'fulfilled';
      result = res;
    })
    .catch((err) => {
      status = 'rejected';
      error = err;
    });

  return () => {
    if (status === 'pending') throw suspend;
    else if (status === 'fulfilled') return result;
    else throw error;
  };
}

// useFetchIssues.tsx
export function useFetchIssue() {
  const [issue, setIssue] = useState<IssueData | Promise<IssueData>>();
  const { number } = useParams();

  useEffect(() => {
    if (!number) return;
    if (cache.has(number)) return;

    const promise = fetchIssue(number);
    setIssue(wrapPromise(promise));
  }, [number]);
  // ...
}
```

비동기 요청 중에 에러가 throw되면 `routes`에 선언한 `errorElement`에서 처리할 수 있습니다.

<img width="403" alt="image" src="https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/55791128/e8cd83e1-feb5-4ecf-a976-cac9cf87c533">

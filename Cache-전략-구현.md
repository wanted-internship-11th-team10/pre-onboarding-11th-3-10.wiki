## Cache 구현 배경
현재 애플리케이션에서는 이슈 목록에서 특정 이슈를 선택하면 그 이슈에 대한 새로운 데이터를 페칭해오는 방식을 사용하고 있습니다.<br/>
이 과정에서 API 호출을 하게 되는데, 중복된 API 호출을 방지하기 위해 동일한 이슈에 접근 시 이전에 불러온 데이터를 사용하도록 데이터를 캐시하는 전략을 선택하였습니다.<br />
처음 접근 시 페칭한 데이터를 캐시하고, 이후 같은 이슈에 접근 시 캐시한 데이터를 반환하도록 하였습니다.<br/>
react-query 같은 캐싱 라이브러리를 사용하지 않으므로, 메모리를 이용하여 자체적으로 캐싱을 구현하였습니다.

## Cache 구현 방식
1) 먼저 Map 자료구조를 이용하여 데이터를 보관할 Map 객체를 상태로 선언하고, 상태 조작 메소드들을 정의한 LocalCache 클래스를 생성하였습니다.
```Typescript
export class LocalCache<Key, Value> {
  private cache: Map<Key, Value>;

  constructor() {
    this.cache = new Map<Key, Value>();
  }

  public set(key: Key, value: Value): void {
    this.cache.set(key, value);
  }

  public get(key: Key): Value | undefined {
    return this.cache.get(key);
  }

  public delete(key: Key): void {
    this.cache.delete(key);
  }

  public has(key: Key): boolean {
    return this.cache.has(key);
  }
  // ..omit
}

```

2) 먼저 캐시 인스턴스를 생성하여 메모리에 저장합니다.<br />
이제 특정 이슈에 접근 시 인스턴스에 Key로 접근하여 데이터가 있으면 캐시된 데이터를 가져오고, 없으면 Api 호출 후 데이터를 캐싱합니다.
```Typescript
const cache = new LocalCache();

export function useFetchIssue() {
  const [issue, setIssue] = useState<IssueData | Promise<IssueData>>();
  const { number } = useParams();

  useEffect(() => {
    if (!number) return;
    if (cache.has(number)) return;  // Key가 존재하면 데이터를 페칭하지 않음

    const promise = fetchIssue(number);
    setIssue(wrapPromise(promise));
  }, [number]);

  // cache
  useEffect(() => {
    if (!issue) return;
    if (cache.has(number + '')) return;
    cache.set(number + '', issue as IssueData);  // Key가 존재하지 않으면 페칭한 데이터 캐싱
  }, [number, issue]);

  return number ? cache.get(number) || issue : null;
}
```

## 적용 결과
**<적용 전>**<br /><br />
![20230713_183534](https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/84958904/1539b5c3-63b0-4c2b-9336-f90b9c8395c7)

**<적용 후>**<br /><br />
![20230713_183601](https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/84958904/5201709e-366b-40a7-ad6e-ef9a1edfbeb9)

이제 같은 이슈에 접근했을 때 중복된 API 호출을 하지 않습니다.

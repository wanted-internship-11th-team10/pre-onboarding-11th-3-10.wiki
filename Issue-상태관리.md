## Hooks
<img width="221" alt="스크린샷 2023-07-13 오후 10 39 21" src="https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/117281717/91f9c1c7-3d0f-471e-9d77-80162a85bb23">

- useFetchIssue : useParams 메서드를 사용해 이슈 페이지의 번호를 받아 해당 이슈를 캐시, 리턴합니다.
- useFetchIssues : useInfiniteScroll를 통해 전달받은 page값을 사용해 이슈들과 로딩상태, 에러, 추가 데이터를 받아올 수 있는 메서드를 리턴합니다.
- useInfiniteScroll : 화면의 위치를 구독하여 target과 viewport 사이의 교차 지점을 추적하여 리턴합니다.

## Context
<img width="208" alt="스크린샷 2023-07-13 오후 10 33 24" src="https://github.com/wanted-internship-11th-team10/pre-onboarding-11th-3-10/assets/117281717/3e5d5f0b-3b13-4dd4-aa83-0d2369d2ddfd">

Issue들을 전역적으로 관리하기 위해 IssueContext를 사용했으며 역할에 따라 파일을 분리했습니다.
- IssueContext : Context API를 생성합니다.
  ``` js
    import { createContext } from 'react';
    import { InfiniteQuery } from '@/hook/useFetchIssues';

    export const IssueContext = createContext<InfiniteQuery | null>(null);
  ```
- IssueProvider : Context를 사용할 범위를 정해주기 위한 Provider를 생성합니다.
  ``` js
    import { ReactNode } from 'react';
    import { useFetchIssues } from '@/hook'; 
    import { IssueContext } from './IssueContext';

    export function IssueProvider({ children }: { children: ReactNode }) {
      const value = useFetchIssues();

      return <IssueContext.Provider value={value}>{children}</IssueContext.Provider>;
    }
  ```
- useIssueContext : Context의 value(useFetchIssue의 리턴값)를 쉽게 사용하기 위해 훅으로 만들어두었습니다.
  ``` js
    import { useContext } from 'react';
    import { IssueContext } from './IssueContext';

    export function useIssueContext() {
      const issueContext = useContext(IssueContext);

      if (!issueContext) throw Error('Context cannot be null!');

      return issueContext;
    }
  ```
# React 19.3 신기능: SSR 환경에서 localStorage 지옥을 끝내는 `browser()` API

개발하다 보면 흔히 겪는 상황이 있다. `localStorage`를 읽어오는 조그만 위젯 하나를 추가했을 뿐인데, 서버 사이드 렌더링(SSR) 페이지를 새로고침하면 서버가 화를 내기 시작한다. 서버에는 `localStorage`가 없으니까.

제가 실무에서 이른바 'SSR 하이드레이션 에러'를 잡겠다고 `typeof window !== 'undefined'` 분기 처리를 도배하던 기억이 문득 스친다. 정말 지긋지긋한 작업이었다.

React 19.3에 바로 이 문제를 깔끔하게 해결해 줄 API가 추가되었다.

## `browser()`란 정확히 무엇인가?

`browser()`는 React의 `use` API와 함께 사용하는 새로운 React DOM API다. `use(browser())` 조합을 통해, 이 UI 조각은 반드시 브라우저 환경에서 렌더링되어야 한다는 사실을 React에게 알려줄 수 있다.

서버 측에서는 가장 가까운 `<Suspense>` 경계가 fallback을 렌더링하고, 브라우저에 도달하면 컴포넌트가 정상적으로 그려진다.

[공식 문서에서 자세히 알아보기 🚀](https://react.dev/reference/react-dom/browser)

## 사용법은?

```tsx
import { use } from 'react';
import { browser } from 'react-dom';

function BrowserOnlyWidget() {
  use(browser());
  return <p>Width: {window.innerWidth}px</p>;
}
```

브라우저 전용 API에 접근하기 전, **Client Component 내부**에서 이 함수를 호출해야 한다. 그리고 해당 컴포넌트를 반드시 `<Suspense>`로 감싸주자. `browser()` 단독 호출만으로는 렌더링 방식이 바뀌지 않는다.

## 언제 써야 할까?

브라우저 스토리지 같은 기능 없이는 의미 있는 UI를 보여줄 수 없는 작은 위젯에만 쓰자. 페이지 대부분이 서버에서 잘 렌더링되는데, 단지 귀찮다는 이유로 전체 페이지를 클라이언트 렌더링으로 넘기기 위해 이 API를 남용하면 안 된다.

## 실전 예제: 마지막으로 방문한 워크스페이스 표시하기

```tsx
'use client';

import { Suspense, use } from 'react';
import { browser } from 'react-dom';

function LastWorkspace() {
  use(browser());

  const workspace = localStorage.getItem('last-workspace');

  return (
    <p>
      {workspace ? `Last workspace: ${workspace}` : 'No saved workspace yet.'}
    </p>
  );
}

export default function WorkspacePanel() {
  return (
    <section>
      <h2>Your workspaces</h2>
      <Suspense fallback={<p>Loading last workspace…</p>}>
        <LastWorkspace />
      </Suspense>
    </section>
  );
}
```

서버 렌더링 앱에서 테스트해 보려면 브라우저 콘솔을 열고 아래 코드를 실행해 보자.

```js
localStorage.setItem('last-workspace', 'Side Projects');
```

이제 페이지를 새로고침해 보자. 초기 서버 HTML은 헤딩과 fallback만 포함하고 있다. 브라우저에서 React 하이드레이션이 끝나면 위젯이 **Last workspace: Side Projects**를 렌더링한다. fallback이 너무 빨리 지나가서 안 보일 수도 있으니, 서버가 무엇을 보냈는지 확인하고 싶다면 **페이지 소스 보기**를 열어보자.

## 핵심은 이것 😅

패널 전체가 브라우저를 기다릴 필요는 없다. 오직 브라우저가 필요한 그 조그만 파트만 콕 집어서 처리하면 그만이다.

즐거운 코딩 되시길!

---
원문: [https://dev.to/taqui/browser-a-react-api-for-browser-only-ui-1gi3](https://dev.to/taqui/browser-a-react-api-for-browser-only-ui-1gi3)
수집일: 2026-12-07 04:52:17

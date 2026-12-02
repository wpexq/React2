# 202430113 안지혜

## 2026.12.02 (Week 14)

### Next.js의 스타일 적용 방식

Next.js에서는 다양한 CSS 스타일링 방식을 지원하며, 프로젝트의 구조나 개발 목적에 따라 적절한 방식을 선택할 수 있음.

#### Tailwind CSS
- Utility Class 기반의 CSS 프레임워크
- 별도의 CSS 작성 없이 `className`을 통해 스타일 적용
- 일관된 디자인 구성과 빠른 UI 개발에 유용함

#### CSS Modules
- `.module.css` 확장자를 사용하는 스타일링 방식
- 컴포넌트 단위로 CSS를 적용하여 클래스 이름 충돌 방지
- 스타일을 독립적으로 관리할 수 있어 유지보수에 용이함

#### Global CSS
- 애플리케이션 전체에 공통으로 적용되는 CSS
- 기본적으로 `globals.css` 파일을 사용
- 글꼴, 배경색, 기본 여백 등의 공통 스타일 정의
- Root Layout에서 import하여 사용 가능

#### External Stylesheets
- 외부 CSS 스타일시트를 가져와 사용하는 방식
- 외부 라이브러리에서 제공하는 CSS를 import하여 사용 가능

#### Sass
- 기존 CSS의 기능을 확장한 CSS 전처리기
- 변수, 중첩 구조, Mixin 등의 기능 제공
- `.scss`, `.sass` 확장자를 사용

#### CSS-in-JS
- JavaScript 코드 내부에서 CSS 스타일을 정의하는 방식
- 컴포넌트의 상태나 props에 따라 동적으로 스타일 변경 가능
- 대표적인 라이브러리로 Styled-components, Emotion 등이 있음

### 스타일링 방식 비교

| 스타일링 방식 | 주요 특징 |
|---|---|
| Tailwind CSS | Utility Class 기반의 스타일 적용 |
| CSS Modules | 컴포넌트별 독립적인 스타일 관리 |
| Global CSS | 전체 페이지에 공통 스타일 적용 |
| External Stylesheets | 외부 CSS 활용 |
| Sass | 변수 및 중첩 등 CSS 기능 확장 |
| CSS-in-JS | JavaScript 기반의 동적 스타일 적용 |


---

## 2026.11.25 (Week 13)
### Fetch
- fetch() 함수는 브라우저의 fetch API 로 HTTP 요청을 보낼 때 사옹된다.
- 기본적으로 GET 방식으로 요청을 수행
- 첫 번째 인자로 요청할 URL, 두 번째 인자로 요청 옵션을 전달
  - 옵션: method, header, body etc...
- Promise<Response> 객체 반환
  - 응답이 도착하면 then()을 통해 결과를 처리한다.
  - 성공적으로 응답이 도착하면 resolve() 함수 호출
  - Promise는 네트워크 요청이 완료되면 resolve(성공)
- HTTP 상태 코드가 4xx/5xxㅇ 이어도, Promise는 reject(오류)되지 않음
- 네트워크 에러가 아니라면 무조건 **resolve**
- 따라서 404, 500 등의 오류를 처리하려면 **예외처리가 별도로 필요** 

#### .then((res) => ...)
- fetch가 반환한 Promise 객체가 .then() 메서드 보유
- Promise 객체가 **resolve()되면, .then()의 callback 함수 실행**
  - res는 서버에서 반환된 Promise 객체
- Promise 객체는 status, 
- res.ok는 상태 코드가 200-299인지 Boolean으로 알려 준다.
- res.status는 숫자로 알려 준다. ex) 200, 404
- fetch와 마찬가지로 **예외처리 별도로 해야 함**

#### Promise<Response>

- `Promise`는 비동기 작업의 결과를 나타내는 JavaScript 객체
- `fetch()`는 HTTP 요청을 보내고 `Promise<Response>`를 반환
- `Response`는 서버의 HTTP 응답 정보를 담고 있는 객체
  - `status`: HTTP 상태 코드
  - `headers`: 응답 헤더
  - `body`: 응답 본문
- Promise는 세 가지 상태를 가짐
  - `pending`: 작업 진행 중
  - `fulfilled`: 작업 성공
  - `rejected`: 작업 실패
- `then()`은 Promise가 성공적으로 완료되었을 때 실행
- `catch()`는 Promise가 거부되었을 때 오류 처리

#### res.json()

- `res.json()`은 Response의 body를 읽어 JSON 데이터를 JavaScript 객체로 변환하는 비동기 메서드
- JSON 데이터를 파싱하는 과정도 비동기이므로 Promise를 반환
- 파싱이 완료되면 `resolve`, 실패하면 `reject`
- `then()`이나 `await`을 통해 변환된 데이터를 사용할 수 있음
- Response의 body는 기본적으로 한 번만 읽을 수 있음
  - `res.json()`과 `res.text()`를 동일한 응답에서 중복 호출할 수 없음
- JSON 형식이 잘못된 경우 별도의 예외 처리 필요

```js
function getPosts() {
  return fetch("https://jsonplaceholder.typicode.com/posts")
    .then((res) => {
      if (!res.ok) {
        throw new Error(`HTTP Error: ${res.status}`);
      }
      return res.json();
    })
    .then((data) => {
      console.log(data);
      return data;
    })
    .catch((error) => {
      console.error(error);
    });
}
```

- `return res.json()`을 통해 파싱 결과를 다음 `then()`으로 전달
- `return`을 생략하면 다음 단계에서 데이터를 받을 수 없음

### Suspense Component

`Suspense`는 비동기 작업으로 인해 컴포넌트의 렌더링이 지연될 때, 임시 UI를 보여주는 React 기능이다.

데이터 로딩이나 컴포넌트의 동적 import 등에 활용할 수 있음.

#### Suspense의 주요 기능

- 컴포넌트가 렌더링을 완료할 때까지 대체 UI(`fallback`) 표시
- 필요한 작업이 완료되면 실제 UI로 자동 전환
- 로딩 중에도 사용자에게 시각적인 피드백 제공
- `import { Suspense } from "react"`로 사용

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Posts />
    </Suspense>
  );
}
```

- `fallback`: 실제 컴포넌트가 준비되기 전 표시할 UI
- `<Posts />`: 로딩이 완료되면 표시할 컴포넌트
- 하나의 Suspense 내부에 여러 컴포넌트가 있으면 필요한 작업이 모두 준비될 때 함께 표시
- 여러 Suspense를 사용하면 컴포넌트별 로딩 상태를 독립적으로 관리 가능

즉, `Suspense`는 화면 전체의 로딩을 기다리지 않고 필요한 부분에 로딩 UI를 제공하여 사용자 경험을 개선하는 역할을 한다.



---

## 2026.11.18 (Week 12)

### Fetching Data
Next.js 에서 데이터를 가져오는 방식은 Server Component와 Client Component에 따라 나눌 수 있다.

#### Server Component
Server Component에서는 주로 두 가자ㅣ 방법으로 데이터를 불러옴
1. fetch API
2. ORM or Database

##### fetch API
Server Component를 async 함수로 선언 후 await fetch()를 사용하여 데이터를 가져온다

```ts
export default async function Page() {
  const data = await fetch("https://api.vercel.app/blog");
  const posts = await data.json();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```
- fetch 응답은 기본적으로 캐싱되지 않음
- Next.js는 페이지를 미리 렌더링하고 성능 향상을 위해 출력 결과를 캐싱할 수 있음
- 동적 렌더링이 필요한 경우 { cache: 'no-store' } 옵션 사용
- 개발 중에는 fetch 호출을 기록하여 디버깅에 활용 가능

##### ORM(Object-Relational Mapping)
ORM은 객체 지향 프로그래밍 언어의 객체와 RDB의 데이터를 서로 연결하고 변환해 주는 기술

#### Client Component
Client Component에서 데이터를 처리하는 방법은 크게 두 가지가 있다.
1. React의 use Hook
2. SWR, React Query 등의 통신 라이브러리

##### use Hook을 사용한 Streaming Data
React의 use Hook을 사용하면 서버에서 가져온 데이터를 Client Compoenent에서 사용 가능

```ts
Server Component
        ↓
데이터 fetch
        ↓
Promise를 prop으로 전달
        ↓
Client Component
        ↓
use(Promise)
        ↓
데이터 사용
```

- Server Component는 async 함수를 사용할 수 있기 때문에 서버에서 데이터를 가져온 뒤 그 결과를 Client Component에 전달할 수 있다.


- 반면 Client Component에서는 렌더링 과정에서 Server Component처럼 async 함수를 사용하는 방식이 제한되기 때문에, 서버에서 생성한 Promise를 prop으로 전달받아 use(Promise)를 통해 데이터를 사용할 수 있다.


- 즉, 데이터 요청은 Server Component에서 처리하고 Client Component는 전달받은 데이터를 사용하는 방식으로 구성할 수 있다.

---

## 2026.11.11 (Week 11)

### Context Provider 동작 순서

Context Provider는 상태와 상태 변경 함수를 하위 컴포넌트에 제공하고, 상태가 변경되면 이를 사용하는 컴포넌트도 함께 갱신된다.

Theme 변경 과정을 예로 들면 다음과 같다.

1. 사용자가 `ThemeStatus`의 버튼 클릭
2. `ThemeStatus`에서 Provider가 제공한 `toggleTheme()` 호출
3. Provider 내부의 `setTheme()` 실행
4. `theme` 상태가 변경되고 Provider와 하위 컴포넌트가 리렌더링
5. `useEffect`가 실행되어 `document.documentElement.dataset.theme` 값 변경
6. 변경된 theme가 전역 스타일과 UI에 반영

```text
RootLayout 렌더링
        ↓
ThemeProvider 생성
(useState로 theme 관리)
        ↓
Provider value를 하위 컴포넌트에 제공
        ↓
ThemeStatus에서 useContext로 값 사용
        ↓
사용자 버튼 클릭
        ↓
toggleTheme() 호출
        ↓
setTheme(newTheme) 실행
        ↓
Provider와 Consumer 리렌더링
        ↓
useEffect 실행
        ↓
document.documentElement.dataset.theme 변경
        ↓
새로운 Theme가 UI에 반영
```

--- 

## 2026.11.04 (Week 10)

### Interleaving
**Interleaving**은 여러 데이터 블록이나 비트를 서로 섞어서 전송하거나 처리하는 기술.

특히 데이터 통신에서는 연속적으로 오류가 발생하는 **버스트 오류(Burst Error)**의 영향을 줄이고, 오류 저정 코드를 보다 효과적으로 적용하기 위해 사용된다.

데이터를 일정한 순서로 그대로 전송하는 대신 여러 데이터의 순서를 섞어 전송하면, 특정 구간에서 연속적인 오류가 발생하더라도 원래 데이터 기준에서는 오류가 여러 위치로 분산되는 효과를 얻을 수 있다.

### Server Component와 Client Component
**Server Component**를 **Client Component**의 prop으로 전달할 수 있다.

이를 이용하면 Client Component 내부에서 서버에서 렌더링된 UI를 시각적으로 중첩하여 표현할 수 있다.

즉, Client Component가 필요한 영역 안에서도 Server Component를 함꼐 구성하여 사용할 수 있다.

### Context
Next.js에서는 React의 **Context API**를 이용하여 여러 컴포넌트 사이에서 데이터를 공유할 수 있다.

일반적으로 부모 컴포넌트의 데이터를 자식 컴포넌트에 전달할 때 props를 사용하지만, 컴포넌트 구조가 깊어지면 여러 단계를 거쳐 계속 props를 전달해야 하는 문제가 발생할 수 있다.

Context를 사용하면 이러한 과정 없이 필요한 컴포넌트에서 공유 데이터에 접근할 수 있다

#### Context의 주요 특징

##### 전역 상태 관리
Context를 이용하면 여러 컴포넌트에서 공통으로 사용하는 데이터를 한 곳에서 관리하고 공유할 수 있다.
- 예
  - 사용자 정보
  - 테마 설정

##### Props Drilling 문제 해결
- 컴포넌트 트리가 깊어질수록 자식 컴포넌트까지 데이터를 전달하기 위해 여러 단계에서 props를 계속 넘겨야 할 수 있다.
- Context를 사용하면 중간 컴포넌트를 거치지 않고 필요한 컴포넌트에서 직접 공유 데이터에 접근할 수 있다.
- 따라서 불필요한 props 전달을 줄이고 코드의 가독성과 유지보수성을 높일 수 있다.

##### React Component에서 사용
- Context는 React에서 제공하는 기능이다.
- Next.js 역시 React를 기반으로 하기 때문에 React Component에서 Context API를 이용하여 데이터를 공유하는 방식으로 사용할 수 있다.

---

## 2026.10.28 (Week 9)

### Client JavaScript Bundle 크기 줄이기

Client JavaScript 번들의 크기를 줄이기 위해서는 UI의 큰 영역 전체를 Client Component로 만드는 대신, **실제로 사용자와 상호작용이 필요한 특정 컴포넌트에만 `"use client"`를 사용하는 방식**이 좋다.

예를 들어 `<Layout>` 컴포넌트 안에 로고, 네비게이션 링크, 검색창이 함께 있다고 가정할 수 있다.

이 중 로고와 네비게이션 링크처럼 사용자 입력이나 상태 관리가 필요하지 않은 정적인 요소들은 Client Component일 필요가 없다. 따라서 `<Layout>` 전체를 Client Component로 만들 필요 없이 Server Component 상태로 유지할 수 있다.

반면 `<Search />` 컴포넌트는 사용자의 입력을 받고 이에 따라 동작하는 대화형 요소이므로 Client Component로 만들어야 한다.

즉, 다음과 같이 구성할 수 있다.

```text
Layout (Server Component)
├── Logo
├── Navigation
└── Search (Client Component)
```

이처럼 Client Component가 필요한 부분만 분리하여 `"use client"`를 적용하면, 불필요하게 많은 UI가 Client JavaScript 번들에 포함되는 것을 줄일 수 있다.

결과적으로 정적인 부분은 Server Component로 유지하고, 상호작용이 필요한 부분만 Client Component로 구성하는 방식이 효율적이다.

---

## 2026.10.14 (Week 7)
### Optimistic Update

서버 응답을 기다리지 않고 UI를 먼저 변경한 뒤 서버에 요청을 보내는 방식이다.
사용자 행동이 발생하면 요청이 성공할 것이라고 예상하고 화면을 즉시 업데이트한다.

예:
- 좋아요 버튼 클릭
- 댓글 작성
- 상태 변경

서버 요청에 실패하면 기존 상태로 되돌리는 `rollback` 처리가 필요하다.

**장점**

- 서버 응답을 기다리지 않아 빠르게 느껴짐
- 네트워크가 느린 환경에서도 즉각적인 피드백 제공
- 사용자 경험 개선

**단점**

- 서버 요청이 실패하면 잠시 잘못된 상태가 표시될 수 있음
- 실패 시 원래 상태로 복구하는 로직이 필요함

### Pessimistic Update

사용자 이벤트 발생 후 서버에 먼저 요청을 보내고, 성공 응답을 받은 뒤 UI를 변경하는 방식이다.

```text
사용자 이벤트
→ 서버 요청
→ 성공 응답
→ UI 업데이트
```
**장점**
- 서버의 실제 결과를 기준으로 UI가 변경됨
- 데이터 일관성을 유지하기 쉬움
- 잘못된 정보를 화면에 표시할 가능성이 낮음

**단점**
- 서버 응답을 기다려야 함
- 네트워크가 느리면 UI 반응도 늦어짐
- 체감 속도가 Optimistic Update보다 느릴 수 있음

### Optimistic vs Pessimistic Update
| 구분 | Optimistic | Pessimistic|
|---|---|---|
| UI 변경 시점 | 서버 응답 전 | 서버 응답 후 |
| 체감 속도 | 빠름 | 상대적으로 느림 |
| 실패 처리	| rollback 필요 | 성공 후 변경하므로 비교적 단순 |
| 특징 | UX 중심 | 데이터 안정성 중심 |

### Falsy
JS에서 Boolean 값이 필요한 상황에서 `false`로 평가되는 값들을 `Falsy`라고 함
대표적인 Falsy 값:
- `false`
- `0`
- `""` : 빈 문자열
- `null` : 값이 없음을 의도적으로 표현
- `undefined` : 값이 할당되지 않은 상태
- `NaN` : Not-a-Number

```JS
if (0) {
  console.log("실행되지 않음");
}

if ("") {
  console.log("실행되지 않음");
}
```
`fasle` 자체뿐 아니라 위와 같은 값들도 조건문에서는 `false`처럼 처리된다

---

## 2026-10-07 (Week 6)
### async를 미리 사용하는 이유

Next.js App Router의 Server Component에서는 데이터 요청을 비동기로 처리하는 경우가 많기 때문에
'await'가 당장 없더라도 'async'를 붙여 사용 가능

- 페이지 함수 작성 방식 통일 가능
- 이후 'fetch()'나 DB 요청 추가 용이
- Server Component는 Promise를 반환하는 형태 지원

#### 2.3 느린 네트워크
네트워크가 느리면 사용자가 링크를 크릭하기 전에 Prefetch가 끝나지 않을 수 있음
이 경우 'loading.tsx'도 미리 준비되지 않아 화면 변화가 늦게 느껴질 수 있음
'useLinkStatus'를 이용하면 이동 중임을 사용자에게 표시 가능

```tsx
'use client'

import { useLinkStatus } from 'next/link'

export default function LoadingIndicator() {
  const { pending } = useLinkStatus()

  return (
    <span className={pending ? 'is-pending' : ''} />
  )
}
```
스피너나 텍스트 효과 등을 이용해 페이지 이동이 진행 중이라는 피드백을 줄 수 있다.

#### 2.4 Prefetch 비활성화
`<Link>`의 `prefetch` 값을 `false`로 설정하면 자동 Prefetch를 끌 수 있다.
```ts
<Link prefetch={false} href="/blog">
  Blog
</Link>
```
링크가 매우 많은 페이지에서는 불필요한 네트워크 요청을 줄이는 데 사용 가능

단점:
- 정적 경로도 클릭 이후에 로드됨
- 동적 경로는 이동 전에 서버 렌더링을 기다려야 할 수 있다.
Prefetch를 완전히 끄는 대신 사용자가 링크에 마우스를 올렸을 때만 실행하는 방법도 사용 가능

#### 2.5 Hydration 지연
`<Link>`를 통한 클라이언트 기능은 Hydration 이후 사용 가능하다.
초기 JS Bundle이 크면 Hydration이 늦어지고 Prefetch 시작도 지연될 수 있다

개선 방법:
- @next/bundle-analyzer로 번들 크기 확인
- 불필요하게 큰 dependency 제거
- 가능하면 Client Component의 로직을 Server Component로 이동

### Server Component & Client Component
Next.js에서는 필요한 기능에 따라 Server Component와 Client Component를 나누어 사용 가능하다

**Client Component**
브라우저에서 실행되어야 하는 기능이 필요할 때 사용한다
- State 사용
- `OnClick`, `onChange` 등의 Event Handler
- `useEffect` 등의 Lifecycle Logic
- Custom Hook
- `window`, `localStorage`, `navigator.geolocation` 등의 Browser API
Client Component로 만드려면 파일 상단에 작성한다
```ts
'use client'
```

### Server Component
Next.js App Router에서 기본적으로 사용되는 Component이다.

다음과 같은 경우에 적합하다.
- DB 또는 API에서 데이터 가져오기
- API Key, Token 등 보안 정보 보호
- Client에 전달하는 JavaScript 양 감소
- 초기 콘텐츠 표시 성능 개선
- Streaming을 이용한 점진적인 콘텐츠 전달


정리하면 **사용자 상호작용이나 브라우저 기능이 필요하면 Client Component**, 데이터 처리와 서버 작업 중심이라면 **Server Component**를 사용하는 것이 적절하다.


---

## 2026-09-30 (Week 5)
### 1. How Navigation Works

Next.js의 네비게이션은 크게 다음 네 가지 방식으로 동작한다.

- Server Rendering
- Prefetching
- Streaming
- Client-side Transition

#### 1.1 Server Rendering

Next.js의 `layout`과 `page`는 기본적으로 React Server Component로 동작한다.

서버 렌더링은 크게 두 가지 방식으로 나뉜다.

- **Static Rendering**: 빌드 또는 재검증 시점에 미리 렌더링하고 결과를 캐시
- **Dynamic Rendering**: 사용자의 요청이 들어온 시점에 렌더링

서버 렌더링은 새 경로를 보여주기 전에 서버 응답을 기다려야 할 수 있다는 단점이 있다.  
Next.js는 이를 줄이기 위해 `Prefetching`과 `Client-side Transition`을 사용한다.

##### Initial Visit

일반적인 CSR 방식의 React 앱은 초기 HTML이 거의 비어 있고, JavaScript가 실행된 후 화면이 만들어진다.

Next.js는 최초 접근 시 서버에서 HTML을 생성해 전달하기 때문에 사용자는 콘텐츠를 더 빠르게 확인할 수 있다.

이후 React의 `hydration`을 거쳐 버튼 클릭 등의 상호작용이 가능해진다.

- 초기 화면 표시 속도 개선
- UX 개선
- SEO에 유리

#### 1.2 Prefetching

Prefetching은 사용자가 실제로 이동하기 전에 다음 페이지에 필요한 데이터를 미리 받아두는 방식이다.

Next.js의 `<Link>` 컴포넌트를 사용하면 연결된 경로를 미리 가져올 수 있다.

```tsx
import Link from "next/link";

export default function Layout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <nav>
          <Link href="/blog">Blog</Link>
          <a href="/contact">Contact</a>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

- `<Link>` : Prefetching 및 Client-side Navigation 지원
- `<a> `: 일반적인 페이지 이동
경로 종류에 따라 Prefetching 범위도 달라진다.
- 정적 경로: 전체 경로 Prefetch 가능
- 동적 경로: Prefetch를 생략하거나 `loading.tsx`가 있는 경우 일부만 Prefetch
동적 경로를 모두 미리 가져오지 않는 이유는 사용자가 방문하지 않을 페이지까지 서버에서 처리하는 낭비를 줄이기 위해서이다.

#### 1.3 Streaming
Streaming은 페이지 전체 렌더링이 끝날 때까지 기다리지 않고 준비된 부분부터 클라이언트에 전달하는 방식
즉 일부 데이터가 늦게 준비되더라도 먼저 사용할 수 있는 UI부터 표시할 수 있다.
동적 경로에서는 다음과 같은 요소를 먼저 보여줄 수 있다.
- 공통 Layout
- Loading UI
- Loading Skeleton

##### loading.tsx
라우트 폴더에 loading.tsx를 추가하면 페이지가 로드되는 동안 보여줄 UI를 정의할 수 있다.
```ts
export default function Loading() {
  return <LoadingSkeleton />;
}
```
Next.js는 내부적으로 페이지 콘텐츠를 `<Suspense>` 경계로 처리하며, 실제 페이지가 준비되기 전까지 `loading.tsx`의 UI를 보여 준다

##### loading.tsx 장점
- 사용자가 이동 즉시 화면 변화를 확인 가능
- 로딩 중에도 공통 Layout 유지
- 페이지 전체가 준비될 때까지 빈 화면을 보는 문제 감소
- Streaming과 함께 사용해 동적 경로의 체감 속도 개선

#### 1.4 Client-side Transition
일반적인 페이지 이동은 전체 문서를 다시 불러오기 때문에 다음과 같은 문제가 생길 수 있다.
- 기존 state 초기화
- 스크롤 위치 초기화
- 페이지 로딩 중 상호작용 중단
Next.js의 <Link>는 전체 페이지를 새로고침하지 않고 필요한 부분만 변경한다.
따라서
- 공통 Layout 유지
- 기존 UI 유지
- Prefetch된 페이지를 빠르게 표시
- Streaming과 함께 빠른 동적 라우팅 가능
즉 서버 렌더링을 사용하면서도 사용자 입장에서는 SPA처럼 자연스러운 페이지 전환을 제공한다.

### 2. Navigation이 느려지는 경우
Next.js는 기본적으로 빠른 네비게이션을 제공하지만, 특정 상황에서는 페이지 이동이 느리게 느껴질 수 있다.

#### 2.1 동적 경로에 loading.tsx가 없는 경우
동적 경로는 서버 응답을 기다린 후 페이지가 표시될 수 있다.
이 경우 사용자는 클릭 후 아무 변화가 없어 앱이 멈춘 것처럼 느낄 수 있다.
따라서 동적 라우트에는 loading.tsx를 추가해 로딩 UI를 보여주는 것이 좋다.
```ts
export default function Loading() {
  return <LoadingSkeleton />;
}
```

#### 2.2 generateStaticParams가 없는 동적 세그먼트
`[slug]` 같은 동적 경로도 미리 경로를 알 수 있다면 빌드 시 정적으로 생성 가능
하지만 `generateStaticParams`가 없으면 필요한 페이지가 요청 시점에 동적으로 렌더링 될 수 있음
```ts
export async function generateStaticParams() {
  const posts = await fetch("https://.../posts").then((res) => res.join());

  return posts.map((post) => ({
    sluh: post.slug,
  }));
}
```
페이지에서는 전달된 `slug`값을 사용 가능
```ts
export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  // ...
}
```
`generateStaticParams`를 사용하면 미리 알 수 있는 동적 경로를 빌드 시 생성해 요청 시 렌더링 부담 줄일 수 있음

--- 

## 2026-09-23 (Week 4)
### Link Component

- 페이지 이동 시 사용하는 Next.js 컴포넌트
- `href` 속성 필수
- Root Layout은 반드시 존재하며 `html`, `body` 포함
- 하위 페이지의 Layout은 선택 사항

### 중첩 라우트

- 폴더를 중첩하면 URL 경로도 함께 중첩됨
- 예: `/blog/[slug]`
  - `/` : Root Segment
  - `blog` : Segment
  - `[slug]` : Leaf Segment
- `app/blog/page.tsx` → `/blog`
- `app/blog/[slug]/page.tsx` → `/blog/특정값`
- `[slug]`처럼 대괄호를 사용하면 동적 경로 생성 가능
- 게시글, 상품 상세 페이지 등에 활용

### 디렉터리 구조

```text
app/
└─ blog/
   ├─ page.tsx
   └─ [slug]/
      └─ page.tsx
```     

#### slug
- 특정 페이지를 식별하기 위한 URL 일부
- 예: `/blog/nextjs`에서 `nextjs`가 slug
- 데이터를 이용해 동적으로 페이지를 찾을 때 상ㅅㅇ

```ts
export const posts = [
  { slug: "nextjs", title: "Next.js 소개", content: "Next.js는 React 기반의 풀스택 프레임워크입니다." },
  { slug: "routing", title: "라우팅", content: "App Router 알아보기" },
];
```

```ts
const post = posts.find((p) => p.slug === params.slug);
```
- params : 동적 URL 값을 전달받음
- 구조 분해를 통해 params만 사용할 수 있음
- 비동기 데이터 처리 시 async, await 사용 가능

#### searchParams
URL의 검색 조건(Query String)을 읽을 때 사용
```text
/products?category=shoes&page=2
```
- category=shoes
- page=2
- 페이지네이션, 필터링 등에 활용
- App Router에서는 페이지의 props를 통해 전달받아 사용

---

## 2026-09-16 (Week 3)
### Folder and File Conventions
#### Route Group / Private Folder
- Route Group을 이용하면 URL에 영향을 주지 않고 폴더 구조 정리 가능
- `_folder` 형태는 비공개 폴더로 활용 가능
- 폴더를 생성해도 `page.js`, `page.tsx`, `route.js` 등이 없으면 해당 경로 공개 X

#### Parallel / Intercepting Routes
- 복잡한 UI, 모달 형태의 라우팅 등에 사용
- `@folder` : Named Slot
- Intercepting Route를 사용하면 현재 화면을 유지하면서 다른 경로의 내용을 표시 가능
- 목록 위에 상세 페이지를 모달로 띄우는 형태 등에 활용

| 항목 | 설명 |
|---|---|
| `@folder` | Named Slot |
| `(.)folder` | 같은 레벨 경로 가로채기 |
| `(..)folder` | 한 단계 위 경로 가로채기 |
| `(...)folder` | Root 기준 경로 가로채기 |

#### Open Graph Protocol
- 링크 공유 시 미리보기 정보를 제공하기 위한 프로토콜 
- Facebook. Instargram, X, KakaoTalk 등의 링크 미리보기에 활용

#### 프로젝트 구성
- Next.js 는 프로젝트 내부 파일 배치에 비교적 자유로움
- `app` 내부의 폴더 구조가 라우팅 구조 정의
- UI 로직과 라우팅 로직을 구분하여 관리 가능
- 관련 파일을 같은 위치에 두는 Colocation 방식 사용 가능

#### 주요 특수 파일
- `layout.js` / `layout.tsx`
- `template.js`
- `error.js`
- `loading.js`
- `not-found.js`
- `page.js` / `page.tsx`

#### Colocation
- 관련 파일과 폴더를 기능별로 가까이 배치하는 방식
- 프로젝트 구조를 이해하고 관리하기 쉬워짐
- app 안에 파일을 함께 둘 수도 있고 외부에 분리할 수도 있음

#### Layout vs Template
- layout : 페이지 이동 후에도 상태가 유지되는 형태
- template : 이동 시 새로 생성되어 상태가 초기화되는 형태

---

## 2026-09-09 (Week 2)
### pnpm
#### Performant NPM
pnpm은 npm, Yarn과 같은 Node.js 패키지 관리자

- 패키지를 전역 저장소에 한 번 저장하고 프로젝트에서는 링크로 참조
- 동일 패키지를 중복 저장하지 않아 디스크 공간 절약
- 이미 설치된 패키지를 재사용해 설치 속도가 빠름
- pnpm 사용 시 `pnpm-lock.yaml` 생성

#### Next.js에서 pnpm 사용

```bash
pnpm create next-app@latest
cd my-app
rm -rf node_modules package-lock.json
pnpm install
pnpm dev
```

#### Hard Link 
파일은 크게 다음요로소 구성
- Directory Entry: 파일 이름과 inode를 연결
- inode: 권환, 소유자, 크기, 데이터 위치 등의 메타데이터 저장
- Data Block: 실제 파일 데이터 저장

하드 링크는 원본을 복사하는 것이 아니라 **같은 inode를 참조하는 새로운 이름을 만드는 방식**
- 원본과 하드 링크는 같은 데이터를 공유
- 한쪽을 삭제해도 다른 링크가 남아 있으면 데이터 유지
- link count가 0이 되면 실제데이터 삭제

#### Hard Link vs Symbolic Link
##### Hard Link
- 원본과 동일한 inode 사용
- 동일한 Data Block 공유
- 원본 이름을 삭제해도 다른 하드 링크가 있으면 사용 가능

##### Symbolic Link
- 원본과 별도의 inode 사용
- 원본 파일의 경로를 저장
- 원본이 삭제되면 링크가 끊어질 수 있음
- Windows의 바로 가기와 비슷한 개념
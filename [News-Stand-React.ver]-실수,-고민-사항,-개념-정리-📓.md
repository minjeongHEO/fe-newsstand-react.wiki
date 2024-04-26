### ✒ postCSS 표기법

```js
import styles from './GridNews.module.scss';

<button className={styles['media__grid_type__subscribe_btn']}> </button>

<button className={styles.media__grid_type__container}> </button>

<div className={`${styles.rolling_box} ${styles.text_move_up_paused}`}></div>
```

<br>

### ✒ useEffect에서 async 함수

useEffect에서 async 함수를 직접 사용하는 것은 권장되지 않는다.  
React 공식 문서에 따르면, useEffect의 클린업 함수는 동기적으로 실행되어야 하기 때문에, async 함수를 직접 사용하면 예기치 않은 동작이 발생할 수 있다.

```js
useEffect(async () => {
    setError(undefined);
    let name = '';
    if (type === 'headline') name = 'headlineData';
    if (type === 'press') name = 'pressData';
    const filePath = `data/${name}.json`;

    try {
        const result = await fetch(filePath);
        if (!result.ok) throw new Error(`HTTP Error, status:${result.status}`);
        const newsData = result.json();
        setNewsData(newsData);
    } catch (error) {
        setError(`Fetch Error: ${error.message}`);
    }
    return console.log('clean up');
}, []);
```

🔽

```js
useEffect(() => {
    setError(undefined);
    let name = '';
    if (type === 'headline') name = 'headlineData';
    if (type === 'press') name = 'pressData';
    const filePath = `data/${name}.json`;

    fetch(filePath)
        .then((res) => {
            if (!res.ok) throw new Error(`HTTP Error, status:${res.status}`);
            return res.json();
        })
        .then((data) => setNewsData(data))
        .catch((e) => setError(`Fetch Error: ${e.message}`));
}, []);
```

하지만, useEffect 내부에서 async 함수를 호출하는 방법은 사용할 수 있다.  
비동기 로직을 포함하는 별도의 함수를 선언하고, 그 함수를 useEffect 내에서 호출하는 패턴을 사용할 수 있다.

   <br>

### ✒ 요소의 높이,너비 값 가져오기

HTML DOM API

-   [offsetWidth](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetWidth)
-   [offsetHeight](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetHeight)

     <br>

### ✒ offsetHeight와 offsetWidth 값이 변경될 경우에 재렌더링하기

upperHeight와 upperWidth를 상태로 관리할 필요가 없다.  
대신 컨테이너의 크기가 변경될 때만 계산을 수행하도록 `ResizeObserver`를 사용할 수 있다.  
브라우저에서 요소의 크기 변경을 감지하고, 해당 변경 사항에 반응하여 필요한 계산만 수행하게 한다.

WEB API

-   [ResizeObserver API](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)

ref속성을 태그에 넣고

useRef와 ref 속성

     <br>

### ✒ 해체 할당 시 alias 사용하기

객체의 속성을 해체할 때 `:` 기호를 사용하여 원하는 새로운 이름을 지정할 수 있다.

```js
const { inlineSize: width, blockSize: height } = entry.contentBoxSize[0];
```

entry.contentBoxSize[0] 객체에서 inlineSize와 blockSize 속성을 해체하고,  
각각 width와 height라는 이름의 변수로 저장할 수 있다.  
이 방식을 사용하면 inlineSize와 blockSize를 width와 height로 간단히 참조할 수 있다.

   <br>

### ✒ Expected static flag was missing 🚨Error

<img src="https://github.com/codesquad-members-2024/fe-newsstand-react/assets/96780693/1a593ba4-e5f2-45e9-8e9d-7bf11d9f25f8" height="100"/>

        react-dom_client.js?v=0d50c630:519 Warning: Internal React error: Expected static flag was missing. Please notify the React team.

해당 오류는 일반적으로 내부적인 React 버그 혹은 사용 방법의 문제 때문에 발생할 수 있다.  
문제의 원인은 HeadLineBox 컴포넌트 내에서 조건부 반환을 사용한 방식이 원인일 수 있다.

<b>조건부 반환의 위치:</b>  
HeadLineBox 컴포넌트가 실행될 때마다 `divideData.length === 0` 조건을 확인하고, 이 조건이 true일 경우 아무것도 반환하지 않고 (return;) 실행을 중단함.

이는 컴포넌트가 null이나 false를 반환하는 것과 다르게, 반환값 없이 함수가 종료되는 것을 의미한다.  
이런 방식은 React의 렌더링 기대치와 다를 수 있으며, 특히 렌더링 과정에서 예상치 못한 동작을 일으킬 수 있다.

```js
export default function HeadLine({ gridCount }) {
    (... 생략)

    return (
        <section>
            <div className={styles.container}>
                {Array.from({ length: gridCount }).map((_, idx) => (
                    <HeadLineBox key={idx} section={idx} divideData={divideData} />
                ))}
            </div>
        </section>
    );
}

export default function HeadLineBox({ section, divideData }) {
    if (divideData.length === 0) return;

    (...생략)
}
```

🔽

```js
export default function   ({ gridCount }) {
    (... 생략)

    return (
        <section>
            <div className={styles.container}>
                {divideData.length > 0
                    ? Array.from({ length: gridCount }).map((_, idx) => <HeadLineBox key={idx} section={idx} divideData={divideData} />)
                    : ''}
            </div>
        </section>
    );
}

export default function HeadLineBox({ section, divideData }) {
    // if (divideData.length === 0) return; 해당 코드 삭제

    (...생략)
}
if (divideData.length === 0) return null; // null을 반환하도록 수정해도 에러 남
```

조건부 반환 코드를 삭제하고, 상위 컴포넌트에서 데이터 조건 검사를 해줘서 에러를 해결했다.

<br/>

### ✒ find() 와 !!연산자

[Array.prototype.find](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/find)  
Array 인스턴스의 find() 메서드는 제공된 배열에서 제공된 테스트 함수를 만족하는 첫 번째 요소를 반환한다.  
테스트 함수를 만족하는 값이 없으면 undefined가 반환된다.

```js
const isSubscribed = (pressNameToCheck) => subscribes.find(({ pressName }) => pressName === pressNameToCheck);

<button className={styles['media__grid_type__subscribe_btn']} onClick={setSubscribe} subscribe={isSubscribed(press.pressName) ? 'true' : 'false'}>
    {isSubscribed(press.pressName) ? '- 해지하기' : '+ 구독하기'}
</button>;
```

🔽

pressName에 해당하는 구독 정보를 찾으면 그 구독 객체를 반환하고, 찾지 못하면 undefined를 반환.  
따라서 반환값을 바로 Boolean 값으로 사용하려면 반환 결과를 명시적으로 Boolean으로 변환해주어야 한다.

여기서 !! 연산자는 어떤 값을 Boolean 값으로 강제 변환한다.  
find() 메소드는 조건에 맞는 첫 번째 요소를 반환하거나, 없으면 undefined를 반환한다.  
따라서 !!를 사용함으로써, find()의 결과가 undefined인 경우 false로, 객체가 반환되는 경우 true로 명확하게 변환된다.

```js
const isSubscribed = (pressNameToCheck) => {
    return !!subscribes.find(({ pressName }) => pressName === pressNameToCheck);
};
```

<br/>

### ✒ useState 초기화 시 비동기 함수 넣기?

fetch 작업을 하는 비동기(async)함수를 useState초기화 시킬 때 넣으려고 했다.

```js
import { fetchNewsData } from '../../api/fetchNewsData'; //비동기 함수

export default function News() {
    const [newsData, setNewsData] = useState(fetchNewsData({ type: 'news' }));
    ...
```

하지만!  
useState를 사용하여 상태를 초기화할 때 비동기 함수를 직접 넣는 방식은 권장되지 않는다.  
useState는 동기적으로 실행되며, 비동기 함수에서 반환되는 프로미스가 상태로 저장되어 의도치 않은 동작을 일으킬 수 있다.

즉, `useState(fetchNewsData({ type: 'news' }))` 이렇게 작성하면  
<b>상태는 Promise 객체로 설정되며, 이는 데이터가 아니라 프로미스 그 자체가 된다.</b>

<br/>

### ✒ setState의 처리

```js
const [headLineData, setHeadLineData] = useState([]);
const [divideData, setDivideData] = useState([]);

useEffect(() => {
    const initializeData = async () => {
        const data = await fetchNewsData({ type: 'headline' });
        setHeadLineData(data);
        if (!headLineData.length) divideDataByGrid();
    };

    initializeData();
}, []);
```

`divideDataByGrid()`에서는 `headLineData` 값을 사용하고 있다.  
위 코드를 보면  
`setHeadLineData()`를 해준 후 `divideDataByGrid()`를 호출 하지만,  
변경된 `headLineData`값을 못불러와서 `divideDataByGrid()`에서 에러가 났다.

🔽

```js
const [headLineData, setHeadLineData] = useState([]);
const [divideData, setDivideData] = useState([]);

useEffect(() => {
    if (!headLineData.length) divideDataByGrid();
}, [headLineData]);

useEffect(() => {
    const initializeData = async () => {
        const data = await fetchNewsData({ type: 'headline' });
        setHeadLineData(data);
    };

    initializeData();
}, []);
```

React에서 상태 업데이트(setState, setHeadLineData와 같은 함수 사용)는 비동기적으로 처리된다.  
이는 setHeadLineData(data)를 호출한 직후에 상태가 즉시 업데이트되지 않는다는 것을 의미한다.

React에서 상태 업데이트가 일괄적으로 처리된다는 것은,  
React가 성능 최적화를 위해 여러 개의 setState 호출을 하나의 업데이트로 그룹화할 수 있다는 의미이다.

이 과정을 배치(batch) 처리라고 한다.

-   배치 처리의 이점
    배치 처리는 컴포넌트의 리렌더링 횟수를 줄여줌으로써, 애플리케이션의 성능을 향상시키는 중요한 역할을 한다.  
    여러 상태 업데이트가 하나의 업데이트로 합쳐질 때, 그 결과적인 리렌더링은 단 한 번만 발생.

-   상태 업데이트의 비동기성
    React의 상태 업데이트가 비동기적으로 처리된다는 것은, 상태를 설정한 직후 즉시 그 상태를 읽을 수 없다는 것을 의미한다.  
    즉, setState 함수를 호출하고 나서 바로 다음 줄에서 변경된 상태를 읽어도, 아직 그 변경사항이 적용되지 않았을 수 있다.

-   상태 업데이트 완료 시점
    React에서 상태 업데이트가 언제 끝날지 정확히 알기는 어렵다.  
    하지만, 특정 상태 업데이트 후에 무언가를 실행하고 싶다면, useEffect 훅을 사용하여 해당 상태를 의존성 배열에 넣어서 감지할 수 있다.

-   결론
    따라서, React에서 상태 업데이트가 실제로 언제 완료되는지 직접 알 수는 없지만, useEffect와 같은 훅을 통해 상태 변화를 감지하고 그에 따라 필요한 동작을 수행할 수 있다.

<br/>

### ✒ 환경변수 설정하기 (Vite, CRA)

Vite를 사용하는 경우에도 Create React App(CRA)과 비슷하게 환경변수를 설정할 수 있다.

다만 Vite에서는 환경 변수 설정 방법과 파일 이름 규칙이 약간 다르다.

### 1. 환경변수 파일 규칙

-   **Vite**: 환경변수 파일은 `.env`, `.env.local`, `.env.[mode]`, `.env.[mode].local` 등으로 구성될 수 있다.  
    여기서 `[mode]`는 개발(`development`), 배포(`production`), 테스트(`test`) 등의 환경을 지정한다.
-   **CRA**: Create React App에서는 `.env.development`, `.env.production`, `.env.test` 같은 구체적인 파일 이름을 사용합니다.

### 2. 환경변수 접근

-   **Vite**: <b style="color:red;">환경변수의 이름은 `VITE_`로 시작해야함.</b>  
    이렇게 하면 Vite가 빌드 시 해당 환경 변수를 프로젝트에서 사용할 수 있도록 해준다.
-   **CRA**: 환경변수의 이름은 `REACT_APP_`로 시작해야함.

### 3. 파일 생성 및 사용

Vite에서 `.env.local` 파일이 기본적으로 프로젝트에 포함되어 있지 않을 수 있기 때문에, 직접 만들어서 사용해야 할 수도 있다.  
이 파일은 주로 개발 환경에서만 사용하려는 비공개 설정을 위해 사용되며 Git 리포지토리에 포함되지 않도록 해야함.

예를 들어, `.env.local`에 `VITE_SERVER=data`를 설정하면 개발 중에만 해당 변수를 사용할 수 있다.  
프로덕션 환경에서는 `.env.production`에 다른 서버 설정을 넣어주는 것이 좋다.  
(환경에 맞게 여러 파일을 설정하여 관리할 수 있다.)

### 4. Vite 프로젝트에서 환경변수 사용법

```js
// 파일 상단에서 환경변수 불러오기
const SERVER = import.meta.env.VITE_SERVER;

// 사용 예
fetch(`${SERVER}/api/data`).then(...);
```

Vite는 `import.meta.env`를 통해 환경변수에 접근한다.

[CRA 참고 링크](https://create-react-app.dev/docs/adding-custom-environment-variables/)

### ✒ 커스텀 훅에서의 fetch 값이 null일 때
 


   <br>

### ✒ postCSS 대괄호 표기법

   <br>

### ✒ useEffect에서 async 함수
 
contentsHeader(뉴스 헤드라인 내용)을 기준으로 중복을 제거해줬다.

   <br>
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


useEffect에서 async 함수를 직접 사용하는 것은 권장되지 않습니다. React 공식 문서에 따르면, useEffect의 클린업 함수는 동기적으로 실행되어야 하기 때문에, async 함수를 직접 사용하면 예기치 않은 동작이 발생할 수 있습니다.

하지만, useEffect 내부에서 async 함수를 호출하는 방법은 사용할 수 있습니다. 다음과 같이 비동기 로직을 포함하는 별도의 함수를 선언하고, 그 함수를 useEffect 내에서 호출하는 패턴을 사용할 수 있습니다:
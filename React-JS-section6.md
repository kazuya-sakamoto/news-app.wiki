# api通信
## useState
function component で記載するために必要!
**サンプル**
```
import React, { useState } from 'react';

function Example() {
  const [count, setCount] = useState(0); //count stateの値  //setCount methods //(0) 初期値

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
## useEffectの使用
component が mount されたタイミングで api を呼ぶため
> https://ja.reactjs.org/docs/hooks-reference.html#useeffect
```
import React, { useState, useEffect } from "react";

export default function App() {
  const [article, setArticle] = useState([]); //初期値空っぽ
  useEffect(() => {
    const timer = setTimeOut(() => {
      setArticle(dummyArticle);
    }, 2000);
   return () => clearTimeOut(timer); //タイマーをクリーンアップする
  }, []) //空配列を渡すとmount時に発火する
  return (
    ...........
  )
};
```

## api
**expo-constants の Install apiのkeyを宣言し、apiを叩けるようにするための準備** 
> https://docs.expo.io/versions/latest/sdk/constants/

```
expo install expo-constants
```

**app.json**
```
"extra": {
  "newsApiKey": "*********************",
},
```

**axios install**

```
npm install axios
```

**api を叩く**
```
import React, { useState, useEffect } from "react";
import axios from 'axios';

const URL = `http://newsapi.org/v2/top-headlines?country=ja&apiKey=${ Constants.manifest.extra.newsApiKey }`

export default function App() {
  const [article, setArticle] = useState([]);
  useEffect(() => {
    fetchArticles
  }, []) 

  const fetchArticles = async () => { //async 非同期関数
  try {
    const response = await axios.get(URL);
    setArticle(response.data.articles); //state の article に data を格納する
  } catch (error) {
    console.log(error);
  }
}
  return (
    ......
  )
};


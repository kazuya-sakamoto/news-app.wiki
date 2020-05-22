## state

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


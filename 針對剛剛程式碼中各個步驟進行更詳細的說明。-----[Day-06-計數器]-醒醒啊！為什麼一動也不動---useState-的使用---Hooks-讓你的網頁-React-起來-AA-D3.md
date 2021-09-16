###### 取出 useState 方法來使用 - useState 這個方法是放在 React 物件裡面的一個方法，所以要使用它的時候，可以使用 React.useState，或者可以透過物件的解構賦值（object destructuring assignment）來取出 useState 這個方法：
```
/* useState 是在 React 物件中的一個方法，取用它的方法主要有兩種 */

React.useState();            // 直接透過 `.` 來取用 React 物件內的方法
const { useState } = React;  // 透過物件的解構賦值把 useState 方法取出
```
###### useState 的使用 - 為了要在我們的 JavaScript 中可以使用 useState 這個方法，需要在 JavaScript 部份的最上面先把 useState 給取用出來像是這樣：
```
 const { useState } = React;

// ...
```
###### 取出 useState 這個方法後，一旦我們呼叫了 useState 這個方法，它實際上會回傳一個陣列，這個陣列中的第一個元素會是我們「想要監控的資料」，第二個元素會是「修改該資料的方法」，像是這樣：
```
// useState() 呼叫後會回傳一個陣列
const arrayReturnFromUseState = useState(<資料預設值>);

// 陣列中的第一個元素是「想要監控的資料」
const count = arrayReturnFromUseState[0];

// 陣列中的第二個元素是「修改該資料的方法」
const setCount = arrayReturnFromUseState[1];
```

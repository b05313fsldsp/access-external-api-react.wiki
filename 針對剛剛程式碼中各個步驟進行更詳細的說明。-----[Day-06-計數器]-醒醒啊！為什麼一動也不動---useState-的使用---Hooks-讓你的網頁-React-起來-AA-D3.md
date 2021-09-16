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
######  可是每次都要用 [0] 和 [1] 這樣的寫法實在是太麻煩了，所以大家也都會直接使用陣列的解構賦值（array destructuring assignment），像這樣：
```
const [count, setCount] = useState(<資料預設值>);

- count 是透過 useState() 產生的變數，這是我們希望監控的變數
- setCount 則是 useState() 產生用來修改 count 這個資料的方法

```
###### useState() 這個方法的參數中可以帶入資料的預設值 - 透過 useState 得到的變數和方法名稱是可以自己取的，而慣例上用來改變變數的方法名稱會以 set開頭；預設值也可以不一定要是字串或數值，而是可以帶入物件。 下面這些例子都是合法的：
```
const [price, setPrice] = useState(1000);
const [description, setDescription] = useState('This is description');
const [product, setProduct] = useState({
  name: 'iPhone 11',
  price: 24900,
  os: 'iOS'
});
```
######  React 畫面的重新渲染 -上面我們有提到「透過 useState 建立了一個需要被監控的資料變數（count），並且透過 setCount 方法來改變 count 的數值時，React 會幫我們重新渲染畫面」，這句話需要很仔細的來看。實際上 React 畫面之所以會更新並不是因為 count 的值改變了，而是因為：
```
- setCount 被呼叫到
- count 的值確實有改變

- 這兩個條件缺一不可。釐清這點相當重要，才不會覺得為什麼明明有呼叫 setCount 但畫面沒變，或 count 的值有變但畫面卻沒重新渲染。

- 畫面不會更新的情況 - 

  a. 沒有使用 setCount 改變變數
  
  b. 使用了 setCount 但是 count 的值沒有改變

  c. React 只會更新畫面中有變化的部分


```

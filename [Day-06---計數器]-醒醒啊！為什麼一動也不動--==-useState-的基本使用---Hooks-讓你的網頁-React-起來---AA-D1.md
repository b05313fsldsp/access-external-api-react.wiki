###### [Day 06 計數器] 醒醒啊！為什麼一動也不動 - useState 的使用
###### Hooks Hooks 讓你的網頁 React 起來 AA D1
###### 已經把計數器的 HTML 放到 JavaScript 中，並且用 JSX 的方式來呈現，但是目前只有畫面還沒有實際的功能。
#### $ 讓計數器動起來吧！
```
- 在 JSX 中綁定事件監聽器
- 使用 useState 來定義和改變資料狀態
- React 只會重新渲染畫面中有變更的部分
```
###### 在 React 組件中使用變數 -做法其實是一樣的，因為 React Component 就是一個會回傳 JSX 的 JavaScript 函式。現在，我們先把昨天完成的 <Counter /> 內的數字部分改成用變數來呈現，你可以 Fork 一份昨天在 CodePen的範例（Day 5 - Counter with React Component）來開始今天的練習。在 => 沒有寫 return 的情況下就填入要回傳的內容，像是這樣：
```
const Counter = () => (
  <div className="container">
    <div className="chevron chevron-up" />
    <div className="number">256</div>
    <div className="chevron chevron-down" />
  </div>
);

ReactDOM.render(<Counter />, document.getElementById("root"));
```
###### 但現在因為我們要在函式內加入變數，所以要改回最一般箭頭函式的寫法，也就是 () => {}，這時候就可以在這個函式中加入計數器的變數，像是這樣：
```
const Counter = () => {
  const count = 256;

  return (
    <div className="container">
      <div className="chevron chevron-up" />
      <div className="number">{count}</div>
      <div className="chevron chevron-down" />
    </div>
  );
};

ReactDOM.render(<Counter />, document.getElementById("root"));
```

###### 在 React 組件中綁定事件監聽器 - 為了讓計數器能夠運作，現在我們需要一個方法來改變 count 這個變數。先前使用原生的 JavaScript 時，我們是使用 addEventListener('click', ...) 的方法，在 React 組件中則是會透過 onClick 直接把事件綁定在 JSX 上面。例如現在想要在「向上箭頭」的按鈕綁定點擊事件時，可以在 JSX 中這樣寫：
```
<div className="chevron chevron-up" onClick={/* ... */} />

```
###### onClick={...} 中 {...} 內要放的就是點擊後要做什麼處理， 一般稱作事件處理器（event handlers），它會是一個函式。我們來試試看，當使用者點擊向上箭頭的時候，在 console 中顯示訊息，像是這樣：
```
// JavaScript

ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);

```
###### 什麼是 JSX - 許多人~~（其實是我）~~一開始聽到學 React 之前要先學 JSX 就望之卻步，默默想說那還是以後再來看好了...。但現在回頭來看什麼是 JSX，以上面的例子來說，這個部分就是 JSX：

```
const Counter = () => {
  const count = 256;

  return (
    <div className="container">
      {/* 監聽 onClick 事件，並放入事件處理函式 */}
      <div
        className="chevron chevron-up"
        onClick={() => {
          console.log(`current Count is ${count}`);
        }}
      />
      <div className="number">{count * 2}</div>
      <div className="chevron chevron-down" />
    </div>
  );
};

ReactDOM.render(<Counter />, document.getElementById("root"));

```
###### 在 JSX 這裡面放入 JavaScript 的變數、執行 if...else 判斷式、進行迴圈等等。你可以把 JSX 看成是一個增強版的 HTML，讓我們可以用更簡便的方法對 HTML 進行的修改和操作。 簡單的說，在 JSX 的加持之下，讓開發者可以把 JavaScript 內的用法與程式邏輯，直接套用到 HTML 的元素上，就是一個「強化版 HTML 」的概念！

###### 記得載入 React 和 ReactDOM 套件 - 這裡你可能會好奇，為什麼可以直接在 JavaScript 中使用 ReactDOM.render 這個方法，而且可以直接在裡面就開始撰寫 JSX 呢？這是因為，在剛剛 React 提供的這個 HelloWorld 樣板 中，已經幫我們在 Codepen 中載入所需的套件了，你可以點選 JavaScript 側邊欄中的齒輪 ... 會看到有使用了名為 Babel 的 JavaScript 前處理器（Preprocessor），因為 JavaScript 這幾年更新的非常快速，有些最新的語法部分瀏覽器可能尚未支援，而 Babel 就是用來讓 JavaScript 可以正常運作在不同版本的瀏覽器上。

###### 也可以看到這個 HelloWorld 樣板中，已經預先載入兩個 JavaScript 套件，分別是 React 和 ReactDOM 這兩個套件。其中 React 這個套件就可去解讀 JSX 的內容，而 ReactDOM 則可以讓所撰寫的內容，放置到特定 HTML DOM 中的元素上。

```
// React

https://unpkg.com/react/umd/react.development.js

import React from 'react';

---

// ReactDOM

https://unpkg.com/react-dom/umd/react-dom.development.js

import ReactDOM from 'react-dom';

```
###### 在 JSX 中帶入表達式 - 現在既然我們已經可以把 HTML 的內容寫在 JavaScript 中，自然就可以把 JavaScript 的變數直接帶入 JSX 中，在 JSX 中帶入 JavaScript 變數。要把 JavaScript 變數帶入 JSX 只需使用 { } 大括號即可。 以下面的例子來說， word 被 {} 包起來，所以這裡的 word 就是 JavaScript 的變數：
```
<h1>Hello, {word}</h1>
```
###### 如果在原本的 Hello World Template 想要帶入 JavaScript 變數的話，就可以這樣做：
```
const word = 'React';

ReactDOM.render(
  <h1>Hello, {word}!</h1>,
  document.getElementById('root')
);

```
###### 就可以把 word 這個變數帶入 HTML 內了











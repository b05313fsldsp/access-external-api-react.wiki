###### [Day 04 - 計數器] 把 HTML 寫在 JavaScript 中！？ - JSX 的使用
###### Hooks 讓你的網頁 React 起來 D1
###### 在特定的 HTML 元素上使用 addEventListener 去監聽事件，再透過 textContent 去修改元素內的文字內容就可以了。透過 JSX 等於我們可以直接把 HTML 放到 JavaScript 中去操作，不再需要先用 querySelector 去選到該元素後才能換掉，而是可以在 HTML 中直接帶入 JavaScript 的變數。 如果現在希望某個使用者的「最佳解答」超過一定數目就在個人資料中額外出現一個獎勵標章時，透過 JSX 這種把 HTML 寫在 JavaScript 中的方式，就可以直接使用 if 判斷式。

###### 用 JSX 寫 Hello World
```
<!-- HTML -->

<div id="root"></div>

```

###### 在 JavaScript 的地方則是使用了 ReactDOM.render 這個語法，在 ReactDOM.render() 的第一個參數放的就是 JSX 的內容，這裡看起來其實就和直接放入 HTML 一樣；第二個參數則是說明這個 JSX 的內容要被放到原本 HTML 中的哪個位置內，這裡就是放到 #root 這個元素上：

```
// JavaScript

ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);

```
###### 什麼是 JSX - 許多人~~（其實是我）~~一開始聽到學 React 之前要先學 JSX 就望之卻步，默默想說那還是以後再來看好了...。但現在回頭來看什麼是 JSX，以上面的例子來說，這個部分就是 JSX：

```
  <h1>Hello, world!</h1>,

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











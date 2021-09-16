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

###### 修改的部份如下：
```

        onClick={() => {
          console.log(`current Count is ${count}`);
        }}
    
```


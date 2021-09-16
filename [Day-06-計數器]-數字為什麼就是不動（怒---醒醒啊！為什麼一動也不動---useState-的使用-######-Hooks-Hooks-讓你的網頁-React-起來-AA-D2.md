###### 數字為什麼就是不動（怒 - [Day 06 計數器] 醒醒啊！為什麼一動也不動 - useState 的使用 - Hooks 讓你的網頁 React 起來 AA D2
###### 雖然 count 的數字更新了，但 React 並不知道數字有更新，所以它不會去重新渲染瀏覽器的畫面，這個感覺有點類似先前在 Day 03 中使用原生 JavaScript 撰寫計數器時，雖然在使用者點擊按鍵後有把 count + 1 ，但最後沒有使用 numberElement.textContent 把更新後的值重新給回網頁的情況。 當然，我們不能只是說說而已，要確定是不是真的因為 React 組件的畫面沒有更新（重新渲染）才使得畫面上的數字沒有改變的話，我們可以在 JSX 中使用 {console.log('render')} 來看看，像是這樣：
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


###### 數字為什麼就是不動（怒 - [Day 06 計數器] 醒醒啊！為什麼一動也不動 - useState 的使用 - Hooks 讓你的網頁 React 起來 AA D2
###### 雖然 count 的數字更新了，但 React 並不知道數字有更新，所以它不會去重新渲染瀏覽器的畫面，這個感覺有點類似先前在 Day 03 中使用原生 JavaScript 撰寫計數器時，雖然在使用者點擊按鍵後有把 count + 1 ，但最後沒有使用 numberElement.textContent 把更新後的值重新給回網頁的情況。 當然，我們不能只是說說而已，要確定是不是真的因為 React 組件的畫面沒有更新（重新渲染）才使得畫面上的數字沒有改變的話，我們可以在 JSX 中使用 {console.log('render')} 來看看，像是這樣：
```
- 在 JSX 中綁定事件監聽器
- 使用 useState 來定義和改變資料狀態
- React 只會重新渲染畫面中有變更的部分
```
###### 在 React 組件中使用變數 -做法其實是一樣的，因為 React Component 就是一個會回傳 JSX 的 JavaScript 函式。現在，我們先把昨天完成的 <Counter /> 內的數字部分改成用變數來呈現，你可以 Fork 一份昨天在 CodePen的範例（Day 5 - Counter with React Component）來開始今天的練習。在 => 沒有寫 return 的情況下就填入要回傳的內容，像是這樣：
```
  return (
    <div className="App"> 
      <div className="Container" style={shadow}>
      {console.log('render')}  
        <h1>hello, {word}</h1>
```
###### 由於 一個 JSX 元素只能有一個根節點 ，也就是說最外層一定只會一個 HTML 標籤或 React 組件把大家都包住，因此 {console.log('render')} 這段記得要寫在 <div className="container"> 內。 畫面只有被渲染了一次，即使之後 count 變數更新了，畫面也沒有跟著更新（重新渲染）： 重點就是要讓 React 知道，我們的數字改變了，並請它幫我們更新畫面。

### 透過 useState 讓 React 知道有東西變了
好在 React 提供了方法可以來監控並改變這些資料，一旦使用 React 中提供的方法來修改資料時，React 一發現到資料內容有變動時，就會自動更新畫面，而這個方法就是這裡要提到的第一個 React Hooks - useState。

這個方法之所以叫做 useState 是因為在 React 組件中，這些會連動導致畫面改變的「資料（data）」習慣上被稱作「狀態（state）」。以紅綠燈來說，假設有一個資料可以用來表示紅綠燈的顏色，0 是紅燈、1 是綠燈，當這個資料是 0 的時候，燈號就會變成紅燈的「狀態」；當資料變成 1 時，燈號就會變成「綠燈」的狀態。

因此當你以後聽到開發者在討論某個組件的「狀態」時，通常不是指組件有沒有生病或依然健在的那個狀態，而是在說現在的「資料」是長什麼樣子。

在 React 中講到「狀態（state）」時，一般你可以直接把它成「資料（data）」來理解。

至於 useState 的方法前面之所以會多了個 use ，是因為這是在 React Hooks 中的慣例，只要開頭為 use 的函式，就表示它是個 "Hook"。先讓我們來看一下怎麼使用 useState 這個 React Hooks，之後再來對 Hooks 做更多的說明。

### 先實作在解釋
我們先來直接實作，過程中可能會有一些你不太了解的程式碼沒關係，先做出效果來，後面會再做說明。過程主要包含四個步驟：
```
-STEP 1：從 React 物件中取出 useState 方法

-STEP 2：呼叫 useState 方法後可以取得一個「變數（count）」和「改變該變數的方法（setCount）」

-STEP 3：在使用者點擊向上箭頭時，透過 setCount 方法將變數 count 加 1

-STEP 4：在使用者點擊向下箭頭時，透過 setCount 方法將變數 count 減 1

---

// STEP 1: 從 React 物件中取出 `useState` 方法
const { useState } = React;

const Counter = () => {
  // STEP 2:
  // 透過 useState 建立 `count` 這個變數，預設值設為 256
  // 並取得修改變數的 `setCount` 方法
  const [count, setCount] = useState(256);

  return (
    <div className="container">
      {console.log("render", count)}
      <div
        className="chevron chevron-up"
        onClick={() => {
          // STEP 3: 使用 setCount 方法來改變 count 的值
          setCount(count + 1);
        }}
      />
      <div className="number">{count}</div>
      <div
        className="chevron chevron-down"
        onClick={() => {
          // STEP 4: 使用 setCount 方法來改變 count 的值
          setCount(count - 1);
        }}
      />
    </div>
  );
};

ReactDOM.render(<Counter />, document.getElementById("root"));

// 沒有問題的話，這時候程式應該可以正常運作，點擊箭頭時，數字可以正確更新：
```
### 同時打開瀏覽器的 console 視窗時，你會發現一旦透過 setCount 方法來改變 count 的數字時，JSX 中的 console.log('render') 就會再被呼叫一次，表示畫面是有重新進行渲染的 - 簡單的說，透過 useState 我們建立了一個需要被監控的資料變數（count），而且透過它提供的 setCount 來改變 count 的數值時，React 會幫我們重新渲染畫面，如此便解決了最上面提到的畫面不會重新渲染的問題。






###### Component   2 - 父子 Component 間資訊的傳遞 props 是 React 父子元件間溝通的橋樑。靜態（唯讀）。父元件用屬性賦值的方式傳給子元件，子元件用 this.props 讀取。但不應於子元件內變動 （唯讀）。父元件傳入的 props 改變將造成子元件重繪。
###### EX：
###### 父元件內
```
...
<Fuck fuck="?"/>
...
```

###### 子元件Fuck內
```
...
<a>{this.props.fuck}</a>
...
```
###### 因為父元件傳入?，所以這裡會顯示?

----------

###### 父元件傳入的 props 改變將造成子元件重繪。

```
// Demo.jsx
import React from 'react'
import CustomButton from './CustomButton.jsx'
export default class Demo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <CustomButton text='C8763'/>;
  }
}

---

// CustomButton.jsx
import React from 'react'
export default class CustomButton extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <button> {this.props.text} </button>;
  }
}

---------------------------------------------------------------------
// Demo.jsx
import React from 'react'
import CustomButton from './CustomButton.jsx'
export default class Demo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
	  <CustomButton>
	    <button> {...} </button>
      </CustomButton>
	);
  }
}
// CustomButton.jsx
import React from 'react'
export default class CustomButton extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return {this.props.children};
  }
}
```
按下 Button 觸發 callback function
觸發父 Component setState
父 Component 重繪
改變 Item props
Item 重繪

###### props 傳遞技巧 - 資料只能在父子間傳遞，而且一般來說是父傳子，所以如果有兩個子元件想要溝通，資料通常會在父元件取得，再往下傳，由一個子元件的 callback function 觸發父元件重繪，改變另一個子元件的 props。比如說想設計一個 Button，按下後會新增一個 Item，那我們可能會這樣設計：
```
按下 Button 觸發 callback function
觸發父 Component setState
父 Component 重繪
改變 Item props
Item 重繪
```
###### props 傳遞地獄
```
當 Component 愈疊愈多層，想要把資料從最頂層的元件傳到最底層的元件就會愈麻煩，就是所謂的 props 傳遞地獄。
解決方法是使用後端框架 (EX: Redux) 將 state 集中起來，以便管理。
Redux 在第四篇會介紹。





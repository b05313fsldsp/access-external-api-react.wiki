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
}```



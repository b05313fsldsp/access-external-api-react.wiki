###### JSX + ES6 - 設計 Component
```
// Demo.jsx
import React from 'react'
export default class Demo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return null;
  }
}
```

###### 使用 Component
```
// main.jsx
import ReactDOM from 'react-dom'
import Demo from './Demo.jsx'
ReactDOM.render(<Demo/>, document.getElementById('root'));
```
<!doctype html>
<html>
  <head>
    <title>C8763</title>
  </head>
  <body>
    <div id="root"></div>
    <script src="compiled.js"></script>
  </body>
</html>
```

###### CustomButton.jsx - Component 疊疊樂 - 引入後直接將其當 tag 使用即可。
```
// CustomButton.jsx
import React from 'react'
export default class CustomButton extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <button> C8763 </button>;
  }
}

---

// Demo.jsx
import React from 'react'
import CustomButton from './CustomButton.jsx'
export default class Demo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <CustomButton />;
  }
}













 
###### Webpack : https://j6qup3.github.io/2016/08/15/%E7%8C%B4%E5%AD%90%E4%B9%9F%E8%83%BD%E7%9C%8B%E6%87%82%E7%9A%84-React-%E6%95%99%E5%AD%B8-3/
```
目錄
安裝 Webpack
為什麼要用 Webpack？
環境配置
webpack.config.js
entry
output
resolve
module
devtool
plugins
推薦配置
loaders
plugins
兼容 IE
webpack.config.js 配置範例
Webpack + Express
什麼是 Express？
什麼是 webpack-dev-middleware & webpack-dev-server？
安裝 Express & webpack-dev-middleware
使用配置
Hot Module Replacement
這是神馬？
安裝
配置
牛刀小試
index.html
main.jsx
webpack 建置
總結
環境配置懶人包
```
###### 安裝 Webpack
###### 存於單一專案：
```
npm install --save-dev webpack
```

###### 全域，存於本機：
```
npm install -g webpack
```
###### 為什麼要用 Webpack？
```
兼容 CommonJS & AMD & ES6 模組規範
Bundle 效率高
JS 擴充語法的編譯自動化 (JSX, Coffee Script, TypeScript…)
編譯 sass, less
將資源 (css, img, font…) 包入 JS 內
JS 程式碼分散封裝
可用的擴充 plugin 很多
```
### 環境配置

###### webpack.config.js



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
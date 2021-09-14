###### JSX 怎麼寫？ HTML 大部份的寫法在 JSX 都可以通用，除了以下幾點限制：
```
` HTML 的 class 屬性在 JSX 須寫為 className (class 為 JSX 保留字)
` HTML 的 for 屬性在 JSX 須寫為 htmlFor (for 為 JSX 保留字)
` 所有 tag 都須被閉合 (XML 的特性)
EX：HTML <br> => JSX <br />
同 JS，註解可以用 /* */ 或 //，在 tag 中使用的話則須用大括號 {} 包住
- 事件觸發是採用駝峰式命名法而不是全部小寫。
EX：

<button onClick={this.c8763}></button>
- style 屬性要以 JS 物件的格式設定 (JSON)，採用駝峰式命名法而非-，數值的單位是 px，其他單位要用單引號包住 (EX: ‘50%’)。別忘記外面要再加上一層大括號。
EX：

<a style={{ fontSize: '16px', color: '#FF0' }}>87</a>
JSX 除了 HTML 外還可以用其他的寫法，例：

因為 JSX 只是 JS 的擴充語法，JS 語法仍可使用，在 tag 中使用的話則須用大括號 {} 包住
可以用 class 自定義 Component 來使用，第一個字母必須是大寫 (XML 的特性 + JS 的類別)
另外，JSX 是將 tag 轉換成函數，因此一個頂端 tag 對應一個函數。在 retuen 時只能回傳一個頂端 tag，可以在最外層套一個 div 或 Component 解決這個問題。

以上講的很簡略，如果想知道更多資訊，可以看一下這裡。- 一看就懂的 JSX 簡明入門教學指南 : 
https://blog.techbridge.cc/2016/04/21/react-jsx-introduction/#%E4%BA%8C%E3%80%81JSX-%E7%94%A8%E6%B3%95%E6%91%98%E8%A6%81
```
###### 怎麼編譯 JSX？ JSX 可以像上面的例子一樣被包在 HTML 的 <script type="text/babel"></script> 中，引入 JSX 編譯器 babel，直接在 Client 端解析，但我們一般會將 JSX 分成獨立檔案以便維護以及增加載入效率，然後用 babel 編譯成 JS （現在幾乎都會使用 CommonJS bundler）。
EX：<script type="text/jsx" src="main.jsx"></script>

###### Babel 安裝 & 配置
```
npm install --save-dev babel-cli
安裝完就可以用指令 babel 來編譯檔案了。
EX：babel uncompile.js -o compiled.js
意思就是說將 uncompile.js 編譯成 compiled.js。
但要是你真的輸入這個指令，你會發現 compiled.js 的內容一模一樣，顯然沒有進行編譯。
沒編譯是因為你尚未和 Babel 說你到底要編譯什麼。
那麼，要怎麼告訴它呢？

首先，在 NPM 專案的根目錄建立一個名叫 .babelrc 的檔案，並輸入以下內容：

{
  "presets": []
}
ECMAScript 是所有瀏覽器實作 JS 所參考的標準模型，其第六版簡稱為 ES6 / ES2015，因為篇幅有限，在下一篇才會講解 ES6 和 ES5 的寫法差異。
總之，使用 ES6 對於開發上會比較方便，但不是所有瀏覽器都支援 ES6 語法，因此我們要把 ES6 轉成 ES5 。

npm install --save-dev babel-preset-es2015

然後 .babelrc 改一下設定：

{
  "presets": [
    "es2015"
  ]
}
這樣 Babel 就可以編譯 ES6 了！但還是不能編譯 JSX。

如果我們想編譯 JSX 的話：
npm install --save-dev babel-preset-react

然後 .babelrc 改一下設定：

{
  "presets": [
    "es2015",
    "react"
  ]
}
這樣就可以編譯使用 ES6 語法的 JSX 了。

但每次 debug 都要按 F12 看 console，對於我這種懶人來說太麻煩了，於是我就找到了 babel-preset-react-hmre。
每當 babel 編譯出錯時都會跑出很狂、很潮、很炫炮的紅底白字喔 ~
npm install --save-dev babel-preset-react-hmre

同樣的 .babelrc 改一下設定：

{
  "presets": [
    "es2015",
    "react"
  ],
  "env": {
   "development": {
     "presets": ["react-hmre"]
   }
}

PS. env.development.presets 是代表說開發的時候才會用到的，正式放到 server 上時不會使用。

如果對 Babel 還有興趣可看這裡。

https://github.com/jamiebuilds/babel-handbook/blob/master/translations/zh-Hans/user-handbook.md#toc-setting-up-babel

但是這樣的話要手動一個一個編譯，像我這種懶人只好用一些 bundle 工具了。
於是我找到了 Webpack。

PS. 關於 Webpack 我會在第三篇詳細介紹。


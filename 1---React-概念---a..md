###### 1 - React 概念 - https://j6qup3.github.io/2016/08/06/%E7%8C%B4%E5%AD%90%E4%B9%9F%E8%83%BD%E7%9C%8B%E6%87%82%E7%9A%84-React-%E6%95%99%E5%AD%B8-1/
```
for (var i = 0; i < 10; i++)
{
  var a = document.createElement("a");
  a.innerHTML = arr[i];
  div.appendChild(a);
}
```
###### 每次 appendChild 時就會重繪一次，總共重繪了 10 次。
```
var frag = document.createDocumentFragment();
for (var i = 0; i < 10; i++)
{
  var a = document.createElement("a");
  a.innerHTML = arr[i];
  frag.appendChild(a);
}
div.appendChild(frag);
```
###### 但是這是手動的方式，何況若改變的元件不在同個父元件底下的話還是得重繪多次。但 Virtual DOM 是全自動，而且沒有以上的限制！所以 JSX 描述的那些元件都不是實際的 DOM，React 會先在 Virtual DOM 上模擬後再改動實際的 DOM，也就是說，你不可能，也不應該直接操作實體 DOM。

###### JSX，它是 JS / ECMAScript 對 XML 的擴充語法，以 XML-like 的語法表達 JS 產生元件的函數，簡單來說就是語法糖 (Syntatic Sugar)。使用的話有助於精簡程式碼，而且對於大多數前端工程師來說 XML 的格式比較直觀，易於閱讀。
```
JSX
<a href="https://facebook.github.io/react/">Hello!</a>

等同於

JS
React.createElement('a', {href: 'https://facebook.github.io/react/'}, 'Hello!')
```
###### 上面的範例中可以發現 JSX 的程式碼明顯精簡易讀。




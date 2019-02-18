React 筆記

- https://reactjs.org/docs/getting-started.html
- https://reactjs.org/tutorial/tutorial.html

```shell
npm install -g create-react-app
create-react-app react-practice
cd react-practice
npm start
```

http://localhost:3000/

* 隱藏 view 可以 return `null`，component lifecycle 不受影響
* 通常只會有一個 root DOM

## [JSX](https://react.docschina.org/docs/introducing-jsx.html)

* 用來產生 React Element
* 使用 camelCase 命名 HTML 屬性，`className` JSX 會轉換 `<div className="App">` => `<div class="App">`
* componet class 要大寫
* HTML tag 要小寫
* 具備 XSS 防護

[Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)

## 目錄結構

* public/index.html 為頁面模版，組件透過 `ReactDOM.render` 畫到 `root`
* src 裡放 css, js
  * index.js 為 entry point

## Component

* Javascript Functions
* ES6 class
* `props`: read only,  parent to child
* [Extracting Components](https://reactjs.org/docs/components-and-props.html#extracting-components) 把 component 篩分成小單位，可以重用

可接收 `props`，利用 `render` 回傳 view(React element) [轉換 smaple](https://babeljs.io/repl/#?presets=react&code_lz=DwEwlgbgBAxgNgQwM5IHIILYFMC8AiJACwHsAHUsAOwHMBaOMJAFzwD4AoKKYQgRlYDKJclWpQAMoyZQAZsQBOUAN6l5ZJADpKmLAF9gAej4cuwAK5wTXbg1YBJSswTV5mQ7c7XgtgOqEETEgAguTuYFamtgDyMBZmSGFWhhYchuAQrADc7EA)



## State and Lifecycle

state 與 props 相似，但為 `private`，由 component 操作，在 class constructor 可給與預設值

### state 注意事項

* 必須使用 `this.setState` 而非 `this.state.comment`，`this.state` 只能在 constructor 使用
* 用非同步方式 `setState`
* state 可個別更新，React 會合並 Object

### Lifecycle

* componentWillMount: render 到 DOM 前
* componentDidMount: render 到 DOM 後
* componentWillUnmount: 移除後
* componentWillUpdate: 更新前
* componentDidUpdate: 更新後
* shouldComponentUpdate: return true 時, DOM 才會更新

## 事件

* React 使用 camelCase 命名方式
* JSX 傳 function 作為 event handler 而非字串
* 阻止預設行為必須呼叫 `preventDefault`，不能 `return false`
* render 時提供 listener，不用在使用 `addEventListener`

## Lists and Keys

建議給每個 item 獨特的 id，使用 index 是最後手段(不建議使用，因會影響效能及搞亂 component state)

## Form - controlled component

透過 `setState()` 更新，uncontrolled component 不適用(ex: file)

## Tools

* https://babeljs.io
* https://babeljs.io/repl/#?presets=react&code_lz=DwEwlgbgBAxgNgQwM5IHIILYFMC8AiJACwHsAHUsAOwHMBaOMJAFzwD4AoKKYQgRlYDKJclWpQAMoyZQAZsQBOUAN6l5ZJADpKmLAF9gAej4cuwAK5wTXbg1YBJSswTV5mQ7c7XgtgOqEETEgAguTuYFamtgDyMBZmSGFWhhYchuAQrADc7EA
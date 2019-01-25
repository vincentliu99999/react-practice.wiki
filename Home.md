```shell
npm install -g create-react-app
create-react-app react-practice
cd react-practice
npm start
```

http://localhost:3000/

## [JSX](https://react.docschina.org/docs/introducing-jsx.html)

* css class 要用 `className` JSX 會轉換 `<div className="App">` => `<div class="App">`
* componet class 要大寫
* HTML tag 要小寫

[Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)

## 目錄結構

* public/index.html 為頁面模版，組件透過 `ReactDOM.render` 畫到 `root`
* src 裡放 css, js
  * index.js 為 entry point

## Tools

https://babeljs.io
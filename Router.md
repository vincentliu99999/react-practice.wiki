[React Router_ Declarative Routing for React.js](https://reacttraining.com/react-router/web/api/Route)

https://www.npmjs.com/package/react-router-dom

```shell
npm install react-router-dom
```

Link state object `this.props.location.state`

```javascript
ReactDOM.render(
    <Router>
      <div>
        <ul>
          <li><Link to="/">App</Link></li>
          <li><Link to="/repos">Repos</Link></li>
          <li><Link to="/about">About</Link></li>
          <li>
            <Link to={{
              pathname: '/hello',
              state: { id: '1', message: 'hello, component' }
            }}>Welcome</Link>
          </li>
        </ul>
        <hr/>
        <Route exact path="/" component={App}/>
        <Route path="/repos" component={Repos}/>
        <Route path="/about" component={About}/>
        <Route path="/hello" render={props =><HelloTo name="joe" gender="MR." {...props} />} />
      </div>
    </Router>,
    document.getElementById('root'));
```
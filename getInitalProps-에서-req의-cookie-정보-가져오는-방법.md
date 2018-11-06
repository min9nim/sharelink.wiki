### server.js
```javascript
//const { createServer } = require('http')
const { parse } = require('url')
const next = require('next')

const dev = process.env.NODE_ENV !== 'production'
const app = next({ dev })
const handle = app.getRequestHandler()
const PORT = process.env.PORT

var express = require('express')
var cookieParser = require('cookie-parser')

app.prepare().then(() => {
  const server = express();
  server.use(cookieParser());
  
  //createServer((req, res) => {
  server.use((req, res) => {
    // Be sure to pass `true` as the second argument to `url.parse`.
    // This tells it to parse the query portion of the URL.
    const parsedUrl = parse(req.url, true)
    const { pathname, query } = parsedUrl

    if (pathname === '/my' ) {
      app.render(req, res, '/', query)
    } else if (pathname === '/like') {
      app.render(req, res, '/', query)
    } else if (pathname === '/read') {
      app.render(req, res, '/', query)
    } else if (pathname === '/toread') {
      app.render(req, res, '/', query)
    } else {
      handle(req, res, parsedUrl)
    }
  }).listen(PORT, err => {
    if (err) throw err
    //console.log('> Ready on http://localhost:3000')
    console.log(`Next server is running on PORT ${PORT}`)
  })
})
```

<br>

### getInitialProps
```javascript
  static async getInitialProps ({req, asPath}) {
    console.log("@@ getInitialProps ");
    if(req){
      console.log("req.cookies.token = " + req.cookies.token)
      console.log("asPath = " + asPath);  
      app.user.token = req.cookies.token;
    }
    let menuIdx = app.state.menu.findIndex(m => m.path === asPath);
    console.log("menuIdx = " + menuIdx);

    let fetchRes = await app.api.fetchList(menuIdx);
    
    return {
        fetchRes
    }
  }

```
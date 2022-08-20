Welcome to the syuck-syuck-frontend wiki!


## .env파일로 환경변수 관리하기

.env파일은 .gitignore파일에 등록해두고 github에 올라가지 않도록 한다.

### CRA
- CRA 프로젝트 파일은 dotenv이 내장되어 있음
- .env파일을 root directory에 만들어주기
- `REACT_APP_` 접두어를 붙어야 리액트에서 사용 가능. 없으면 무시
  - ex) REACT_APP_URL=localhost:3000

### Webpack
`dotevn-webpack`으로 간단하게 해결할 수 있다.

```
// webpack.js 파일

const Dotenv = require('dotenv-webpack');

// 생략

module.export = {
  ...
  plugins: [
      new Dotenv(),
  ]
}
```

root directory에 (src 파일경로) `.env`파일 생성하기
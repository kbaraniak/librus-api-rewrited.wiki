## How to use library
```js
const { LibrusAPI } = require("librus-api-rewrited");
const librusApi = new LibrusAPI();
```

## Example File
```js
const { LibrusAPI } = require('../api');

async function main() {
  try {
    const librusApi = new LibrusAPI();
    const tokenCreated = await librusApi.mkToken('synergia_login', 'synergia_password');
    console.log('Token Created:', tokenCreated);
    if(tokenCreated){
      librusApi.getLessons()
      librusApi.getAPI("SystemData")
    }
  } catch (error) {
    console.error('Error:', error);
  }
}

main();
```

## [All Endpoints (click here)](https://github.com/kbaraniak/librus-api-rewrited/wiki/API-Endpoints)
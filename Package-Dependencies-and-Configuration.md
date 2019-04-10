

### Jest configuration 
```json
"jest": {
    "moduleFileExtensions": [
      "js",
      "json",
      "vue",
      "css"
    ],
    "transform": {
      "^.+\\.js$": "babel-jest",
      "^.+\\.vue$": "vue-jest"
    },
    "globals": {
      "MY_GLOBAL_VARIABLE": "http://test.com"
    }
```

### Package dependencies

[babel-jest](https://www.npmjs.com/package/babel-jest) 

[vue-jest](https://www.npmjs.com/package/vue-jest)

[jest](https://www.npmjs.com/package/jest)

[@vue/test-utils](https://www.npmjs.com/package/@vue/test-utils)

### Npm Command 
```json
"scripts": {    
    "test:unit": "jest --no-cache"
  }
```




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
      "^.+\\.vue$": "vue-jest",
      ".+\\.(css|styl|less|sass|scss|svg|png|jpg|ttf|woff|woff2)$": "jest-transform-stub"
    },
    "globals": {
      "API_BASE_URL": "http://test.com"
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

